# AI 简历筛选系统 — 产品需求文档（PRD）

**版本**: v2.0  
**日期**: 2026-04-07  
**状态**: 已落地，持续迭代  
**项目路径**: `~/20260331_MangaTL_ClaudeQ/AI_Resume_v2_20260407/`

---

## 一、产品背景

HR 团队每天收到大量应聘简历（邮件 + 上传），人工初筛耗时费力，且缺乏一致的评分标准。本系统通过 AI 自动完成简历解析、结构化信息提取、技能匹配评分，帮助 HR 快速定位优质候选人。

---

## 二、用户角色

| 角色 | 描述 |
|------|------|
| HR 专员 | 日常使用者：上传简历、查看评分、管理候选人状态 |
| HR 管理员 | 创建/管理职位，配置评分权重 |
| 系统管理员 | 维护数据库、管理院校种子数据、切换环境配置 |

---

## 三、核心功能需求

### F1 — 职位管理

| ID | 需求 | 优先级 |
|----|------|--------|
| F1-1 | 创建职位，必填：标题；可选：部门、描述、技能配置、状态、locale | P0 |
| F1-2 | 获取所有职位列表，按创建时间升序 | P0 |
| F1-3 | 获取单个职位详情，不存在返回 404 | P0 |
| F1-4 | 部分更新职位（PATCH），不存在返回 404 | P0 |
| F1-5 | 删除职位（硬删除），不存在返回 404 | P0 |
| F1-6 | 职位支持技能配置：must（必备）/ nice（加分）/ reject（排除） | P0 |
| F1-7 | 职位支持自定义评分权重：must/nice/education/reject 四个系数 | P1 |
| F1-8 | 职位支持 locale（zh/ja），控制 AI 评分输出语言 | P1 |

### F2 — 简历上传与 AI 评分

| ID | 需求 | 优先级 |
|----|------|--------|
| F2-1 | 接受 PDF / DOCX 上传，其他格式返回 400 | P0 |
| F2-2 | 必须提供 positionId，不提供返回 400 | P0 |
| F2-3 | positionId 不存在返回 404 | P0 |
| F2-4 | 本地解析简历文本（pdf-parse / mammoth），无 API 调用 | P0 |
| F2-5 | 正则提取院校名称，DB 查层级 S/A/B/C/D | P0 |
| F2-6 | 正则提取 JLPT 等级（N1~N5），取最高级 | P0 |
| F2-7 | LLM 结构化提取 10 个字段（姓名/电话/年龄/性别/学历/专业/院校/JLPT/工作年限/赴日意向） | P1 |
| F2-8 | AI 评分（DeepSeek Chat），返回 totalScore/mustScore/niceScore/rejectPenalty/educationScore/grade/matchedSkills/missingSkills/explanation | P0 |
| F2-9 | 并发调用 LLM 结构化提取 + AI 评分（Promise.all），不增加延迟 | P1 |
| F2-10 | 正则结果优先于 LLM（院校/JLPT）；用户姓名优先于 LLM（除非填了"Unknown"） | P1 |
| F2-11 | DB 事务写入：候选人 + 简历 + 评分，失败回滚 | P0 |
| F2-12 | 成功返回 201，含 candidate / score / structuredInfo / resumeText 前 500 字 | P0 |
| F2-13 | 简历文件保存至本地存储（可替换为远端存储） | P1 |
| F2-14 | educationScore 由院校层级预先计算（S=95/A=85/B=70/C=55/D=30），注入 AI 提示词 | P0 |
| F2-15 | 所有分数保留两位小数 | P0 |

### F3 — 候选人管理

| ID | 需求 | 优先级 |
|----|------|--------|
| F3-1 | 获取候选人列表，支持 positionId/status/grade/universityTier/jlptLevel 筛选，按 totalScore 降序 | P0 |
| F3-2 | 获取候选人详情（含历史评分），不存在返回 404 | P0 |
| F3-3 | 搜索候选人（`GET /search?q=`），按姓名或邮箱模糊匹配，支持 limit 参数（默认20，最大100） | P0 |
| F3-4 | 聚合统计（`GET /stats`）：总数、按评级/状态/院校层级/JLPT 分组 | P1 |
| F3-5 | 导出 CSV（`GET /export`），UTF-8 BOM，与列表筛选参数一致，Excel 可直接打开 | P1 |
| F3-6 | 部分更新候选人（PATCH）：status/notes/phone/email，不存在返回 404 | P0 |
| F3-7 | 候选人状态流转：new→screening→shortlisted→interviewed→hired/rejected | P0 |
| F3-8 | 候选人携带扩展字段：age/gender/educationLevel/major/workYears/relocationWilling | P1 |

### F4 — 邮件自动收取

| ID | 需求 | 优先级 |
|----|------|--------|
| F4-1 | `POST /api/email/poll` 触发 IMAP 收件，必须提供 positionId | P0 |
| F4-2 | 按 Message-ID 去重（幂等），已处理邮件不重复入库 | P0 |
| F4-3 | LLM 预分类邮件（是否含简历），支持白名单域名规则 | P1 |
| F4-4 | Phase 1 串行：IMAP 扫描 → 解析 → 候选人入库；Phase 2 10路并发 AI 评分 | P1 |
| F4-5 | 返回本次新增的候选人 ID 列表及数量 | P0 |
| F4-6 | `GET /api/email/stats` 返回邮件处理统计（分类/状态分布、候选人/简历计数） | P1 |

### F5 — 院校层级

| ID | 需求 | 优先级 |
|----|------|--------|
| F5-1 | 国内 985→S / 211→A / 省重点→B / 普通一本→C / 普通本科→D | P0 |
| F5-2 | 国际 QS 排名映射：≤50→S / ≤100→A / ≤300→B / ≤500→C / 其余→D | P0 |
| F5-3 | `GET /api/universities` 获取全库院校，支持 country/tier 过滤 | P1 |
| F5-4 | `GET /api/universities/lookup?name=` 院校名查层级，不存在返回 404 | P1 |
| F5-5 | `GET /api/universities/stats` 院校统计（总数/按层级/按国家） | P2 |

### F6 — 实时通知（WebSocket）

| ID | 需求 | 优先级 |
|----|------|--------|
| F6-1 | 连接后立即推送 heartbeat 事件 | P0 |
| F6-2 | 支持 ping 消息，服务端回复 heartbeat | P0 |
| F6-3 | 支持 subscribe 消息，按 positionId 订阅事件 | P1 |
| F6-4 | 候选人新增 / 评分完成 / 邮件收取摘要等事件通过 EventBus 广播 | P1 |
| F6-5 | 非法消息格式返回 error 事件 | P0 |

### F7 — 健康检查

| ID | 需求 | 优先级 |
|----|------|--------|
| F7-1 | `GET /health` 返回 200 `{ status: "ok" }` | P0 |

---

## 四、非功能性需求

| 类别 | 要求 |
|------|------|
| 运行时 | Bun 1.3.11，ESM only |
| 数据库 | PostgreSQL 16，Drizzle ORM，类型安全 |
| AI 模型 | DeepSeek Chat（可替换） |
| 本地文件解析 | pdf-parse + mammoth，无外部 API 调用 |
| 评分精度 | 所有分数字段保留两位小数 |
| 事务安全 | 候选人 + 简历 + 评分写入使用 DB 事务，任一失败回滚 |
| 幂等性 | 邮件按 Message-ID 去重 |
| 测试覆盖 | 所有 P0 路由均有单元/集成测试，`bun test` 0 fail |
| 安全 | `.env` gitignored，API Key 不进版本库 |
| CSV 兼容 | UTF-8 BOM，Excel 可直接打开 |

---

## 五、数据模型概要

```
positions         → 职位（title, skillConfig, scoringWeights, locale）
candidates        → 候选人（name, email, jlptLevel, universityTier, age, major...）
resumes           → 简历文件（fileName, rawText, filePath, source）
scores            → AI 评分（totalScore, grade, matchedSkills...）
university_tiers  → 院校层级库（482 条种子数据）
email_process_logs → 邮件处理日志（Message-ID 去重）
```

---

## 六、API 端点一览

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | /health | 健康检查 |
| GET | /api/positions | 职位列表 |
| GET | /api/positions/:id | 职位详情 |
| POST | /api/positions | 创建职位 |
| PATCH | /api/positions/:id | 更新职位 |
| DELETE | /api/positions/:id | 删除职位 |
| GET | /api/candidates | 候选人列表（支持筛选） |
| GET | /api/candidates/stats | 候选人聚合统计 |
| GET | /api/candidates/export | 导出 CSV |
| GET | /api/candidates/search | 按姓名/邮箱搜索 |
| GET | /api/candidates/:id | 候选人详情+评分 |
| PATCH | /api/candidates/:id | 更新候选人 |
| POST | /api/resumes/upload | 上传简历并评分 |
| POST | /api/email/poll | 触发邮件收取 |
| GET | /api/email/stats | 邮件处理统计 |
| GET | /api/universities | 院校列表 |
| GET | /api/universities/lookup | 院校层级查询 |
| GET | /api/universities/stats | 院校统计 |
| WS | /ws | WebSocket 实时通知 |

---

## 七、评分公式

```
educationScore = { S:95, A:85, B:70, C:55, D:30 }[universityTier]
totalScore     = mustScore × w.must
               + niceScore × w.nice
               + educationScore × w.education
               - rejectPenalty × w.reject

默认权重：must=0.5, nice=0.2, education=0.2, reject=0.1
grade：A(≥80) / B(≥65) / C(≥50) / D(≥35) / F(<35)
```

---

## 八、费用估算（DeepSeek Chat）

| 操作 | 费用/份 |
|------|---------|
| PDF/DOCX 文本提取 | ¥0.00 |
| 正则提取 | ¥0.00 |
| LLM 结构化提取 | ≈¥0.003 |
| LLM AI 评分 | ≈¥0.008 |
| **合计** | **≈¥0.011** |
