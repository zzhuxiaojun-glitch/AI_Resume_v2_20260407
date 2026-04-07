# HR智能筛选系统 — 变更日志 + HR使用指南

> 文档生成日期：2026-04-07

---

## 一、本次所有操作记录（Changelog）

### 1. 环境搭建

| 操作 | 详情 |
|------|------|
| 安装 Bun 运行时 | `curl -fsSL https://bun.sh/install \| bash`，安装 Bun 1.3.11 |
| 添加 SSH 主机密钥 | `ssh-keyscan -p 7722 git.keiten-jp.com >> ~/.ssh/known_hosts`，解决 clone 时的 Host key verification failed |
| 安装项目依赖 | `bun install`，安装 108 个包 |
| 创建 `.env` 文件 | 从 `.env.example` 复制，填入开发环境配置 |

---

### 2. AI 服务切换：MiniMax → DeepSeek

**文件变更：**

| 文件 | 变更内容 |
|------|---------|
| `src/env.ts` | `MINIMAX_API_KEY` 重命名为 `DEEPSEEK_API_KEY` |
| `src/lib/ai.ts` | `createOpenAI` baseURL 改为 `https://api.deepseek.com/v1`，模型改为 `deepseek-chat` |
| `.env` | 填入真实 DeepSeek API Key |
| `.env.example` | 更新为通用模板（不含真实密钥） |

**原因：** MiniMax 未提供测试 Key，使用用户的 DeepSeek 账号（余额 ¥9.69）进行测试。

**安全保障：** `.env` 已在 `.gitignore` 中，API Key 和邮箱密码**不会进入 git 历史**。

---

### 3. 邮件配置切换：公司邮箱 → Gmail 测试

| 字段 | 旧值 | 新值 |
|------|------|------|
| `IMAP_HOST` | mail.ivis-sh.com | imap.gmail.com |
| `IMAP_PORT` | 143 | 993 (SSL) |
| `IMAP_USER` | hr@ivis-sh.com | zzhuxiaojun@gmail.com |
| `SMTP_HOST` | mail.ivis-sh.com | smtp.gmail.com |
| `SMTP_PORT` | 587 | 587 |

⚠️ **注意：** 测试完成后请将邮件配置改为公司邮箱，同时注意 Gmail 开启了两步验证的账号需要使用 App Password。

---

### 4. 数据库 Schema 新增字段

**文件：** `src/db/schema.ts`

**新增字段：** `candidates.jlptLevel`

```typescript
/** 日语能力等级（JLPT）：N1/N2/N3/N4/N5，从简历中提取 */
jlptLevel: text({ enum: ["N1", "N2", "N3", "N4", "N5"] }),
```

**迁移文件：** `drizzle/0004_aberrant_kabuki.sql`

```sql
ALTER TABLE "candidates" ADD COLUMN "jlptLevel" text;
```

---

### 5. JLPT 自动提取逻辑

**文件：** `src/services/university-lookup.ts`

**新增函数：** `extractJlptLevel(text: string)`

- 使用正则从简历文本中提取 JLPT 等级
- 支持格式：`N2`、`JLPT N1`、`日本語能力試験N3`、`日语N2级`、`日语能力考试N3` 等
- 若简历中有多个等级描述，取最高级（数字最小）
- 已在简历上传（`resumes.ts`）和邮件处理（`email.ts`）两处接入

---

### 6. 后端 API 新增接口

**文件：** `src/routes/candidates.ts`

#### 6.1 `GET /api/candidates/search`（新增）

按姓名或邮箱模糊搜索，返回院校信息和 JLPT 等级。

```
GET /api/candidates/search?q=田中&limit=20
```

#### 6.2 `GET /api/candidates/stats`（新增）

候选人聚合统计，用于 Dashboard。

```json
{
  "total": 42,
  "byGrade": {"A": 5, "B": 12, "C": 18, "D": 7},
  "byStatus": {"new": 10, "screening": 8, "shortlisted": 6, ...},
  "byUniversityTier": {"S": 3, "A": 8, "B": 15, ...},
  "byJlptLevel": {"N1": 2, "N2": 10, "N3": 5}
}
```

#### 6.3 `GET /api/candidates/export`（新增）

导出候选人列表为 CSV 文件（UTF-8 BOM，Excel 兼容）。

```
GET /api/candidates/export?status=shortlisted&grade=A
```

支持与列表接口相同的全部筛选参数。CSV 字段：ID、姓名、邮箱、电话、大学、院校层级、JLPT、学历、状态、AI 分数、评级、登录日期、备注。

#### 6.4 `GET /api/candidates` 新增 jlptLevel 筛选

```
GET /api/candidates?jlptLevel=N2
```

#### 6.5 `GET /api/candidates` 返回字段新增 jlptLevel

列表接口现在返回 `jlptLevel` 字段。

---

### 7. 前端全面重建

**文件：** `hr_frontend/index.html`（单文件 SPA，无需构建步骤）

参考了旧版 `AI_Resume` 项目（React + Recharts + Supabase）的功能设计，用原生 HTML/CSS/JS + Chart.js CDN 实现。

#### 7.1 新增页面和功能

| 页面 | 功能 |
|------|------|
| **Dashboard** | 统计卡片（总数/A级/入围/面试/录用/邮件处理数）、招聘漏斗流水线、4个可视化图表（状态分布/评级分布/JLPT/院校层级）、最近10条候选人 |
| **候选人管理** | 全量列表、7维度筛选（职位/状态/评级/院校层级/JLPT）、姓名邮箱搜索、CSV导出、点击查看详情模态框 |
| **候选人详情** | 基本信息、院校+JLPT展示、状态一键切换、备注编辑、AI评分可视化（得分条形图）、匹配/缺失技能标签、AI评价文字 |
| **职位管理** | 职位卡片列表、新建/编辑/删除、技能配置（Must/Nice/Reject标签式编辑）、部门/描述/状态/AI语言设置 |
| **上传简历** | 拖拽/点击上传（PDF/DOC/DOCX）、多文件队列、实时进度、上传结果展示（含评分等级） |
| **邮件处理** | 手动触发收件箱轮询、轮询结果展示（新增候选人数）、邮件处理统计面板（分类/状态/候选人/简历文件） |

#### 7.2 WebSocket 实时推送

- 连接状态显示在导航栏（绿点=已连接，红点=断开）
- 新候选人入库时 Toast 通知并自动刷新列表
- AI 评分完成时 Toast 通知
- 断线后 4 秒自动重连

#### 7.3 UI 设计特点

- 深色导航栏 + 白色卡片，现代商务风格
- 彩色徽章体系：评级（A/B/C/D/F）、院校层级（S/A/B/C/D）、JLPT（N1-N5）、候选状态（6种）各有独立配色
- 响应式布局，支持移动端/平板访问

---

### 8. 参考 AI_Resume 项目的功能

旧版 `AI_Resume`（React + Supabase）中以下功能被借鉴融入本次前端：

| 旧版功能 | 本次实现方式 |
|----------|------------|
| Dashboard 可视化图表（Recharts） | Chart.js CDN，实现相同的状态/评级/JLPT/层级四图 |
| 招聘漏斗（Pass Rate / Conversion） | 导航栏流水线展示每阶段人数 |
| CSV 导出 | 后端新增 `/api/candidates/export` 端点（含 BOM，Excel 兼容） |
| 候选人状态管理（一键切换） | 详情模态框内状态按钮组 |
| 评分细项可视化（mustScore/niceScore/...） | 可视化横向进度条 |
| 技能标签（matched / missing） | 颜色区分的技能标签 |
| 技能配置（Must/Nice/Reject） | 职位编辑模态框的标签式技能输入 |
| 上传队列 + 状态追踪 | 上传页面的文件队列 + 实时状态更新 |
| 邮件统计面板 | 邮件页面的统计展示 |
| Toast 通知系统 | 右下角 Toast，成功/错误颜色区分 |

---

## 二、新增内容总结

### 后端新增

```
src/db/schema.ts          +1 字段：candidates.jlptLevel
src/services/university-lookup.ts  +1 函数：extractJlptLevel()
src/services/email.ts     提取 jlptLevel 并存库
src/routes/resumes.ts     提取 jlptLevel 并存库
src/routes/candidates.ts  +3 端点：/search、/stats、/export
                          列表接口新增 jlptLevel 筛选参数
drizzle/0004_aberrant_kabuki.sql  数据库迁移文件
```

### 前端新增

```
hr_frontend/index.html    全新多页面 SPA（1600+ 行，纯 HTML/CSS/JS）
  - 5 个页面：Dashboard / 候选人 / 职位 / 上传 / 邮件
  - WebSocket 实时推送
  - Chart.js 可视化图表
  - 完整的候选人详情模态框
  - 职位 CRUD 管理
  - CSV 导出
```

### 配置变更

```
src/env.ts                MINIMAX_API_KEY → DEEPSEEK_API_KEY
src/lib/ai.ts             MiniMax → DeepSeek（deepseek-chat 模型）
.env                      DeepSeek Key + Gmail IMAP/SMTP（gitignored）
.env.example              更新为通用模板
PROJECT_OVERVIEW.md       完整后端说明文档（新增）
CHANGELOG_AND_GUIDE.md    本文档（新增）
```

---

## 三、HR 用户使用指南

### 3.1 系统启动

**第一次运行（需在终端执行）：**

```bash
# 1. 安装 PostgreSQL（如未安装）
sudo apt-get install -y postgresql
sudo service postgresql start
sudo -u postgres psql -c "CREATE USER hr_user WITH PASSWORD 'hr_dev_pass';"
sudo -u postgres psql -c "CREATE DATABASE hr_screening OWNER hr_user;"

# 2. 进入后端目录
cd ~/20260331_MangaTL_ClaudeQ/AI_Resume_v2_20260407/hr_backend
export PATH="$HOME/.bun/bin:$PATH"

# 3. 初始化数据库
bun run db:migrate              # 执行所有迁移（包含 jlptLevel 字段）
bun run db:seed-universities    # 导入院校层级数据（清华/北大/日本大学等）

# 4. 启动后端
bun dev
# 看到 "HR Screening API running on http://localhost:3001" 即成功
```

**日常启动（只需这两行）：**

```bash
sudo service postgresql start
export PATH="$HOME/.bun/bin:$PATH" && cd ~/20260331_MangaTL_ClaudeQ/AI_Resume_v2_20260407/hr_backend && bun dev
```

**打开前端：**

用浏览器直接打开文件：
```
file:///home/zzhuxiaojun/20260331_MangaTL_ClaudeQ/AI_Resume_v2_20260407/hr_frontend/index.html
```
或在 Windows Explorer 中双击 `hr_frontend/index.html`

---

### 3.2 Dashboard（首页）

打开系统后默认进入 Dashboard。

| 功能区 | 说明 |
|--------|------|
| **统计卡片** | 快速查看候选人总数、A级数量、各阶段人数 |
| **招聘漏斗** | 直观看到每个阶段的候选人数量，评估转化率 |
| **状态分布图** | 柱状图，一眼看出处于各阶段的候选人比例 |
| **AI评级图** | 饼图，看评级分布是否合理 |
| **JLPT 图** | 柱状图，了解日语能力分布，方便筛选 N2+ 候选人 |
| **院校层级图** | 柱状图，了解学历背景构成 |
| **最近候选人** | 最新入库的 10 名候选人，快速预览 |

---

### 3.3 候选人管理（最常用功能）

#### 搜索候选人

在搜索框输入**姓名**或**邮箱**的关键字，自动实时搜索，无需点击按钮。

#### 多维筛选

可同时使用以下筛选条件：
- **职位**：按投递的职位筛选
- **状态**：未处理 / 筛选中 / 已入围 / 已面试 / 已录用 / 已淘汰
- **AI 评级**：A / B / C / D / F（A 最优）
- **院校层级**：S（985）/ A（211）/ B（省重点）/ C（普通一本）/ D（普通本科）
- **JLPT 等级**：N1 / N2 / N3 / N4 / N5（可筛选 N2 及以上）

> **常用筛选示例：** `状态=全部` + `JLPT=N2` → 快速找出所有日语 N2 及以上的候选人

#### 查看候选人详情

点击表格中任意一行，弹出详情面板：

1. **基本信息**：姓名、邮箱、电话、学历
2. **院校层级 + JLPT**：彩色徽章，一目了然
3. **状态切换**：直接点击按钮切换候选人状态（无需保存）
4. **备注**：填写面试反馈、HR 备注，点击「保存」
5. **AI 评分详情**：
   - 综合分数（0-100）+ 评级（A/B/C/D/F）
   - 必备技能分、加分项分、院校分、扣分项
   - 可视化进度条
   - 匹配/缺失技能标签
   - AI 评价文字

#### 导出 CSV

点击右上角「⬇ 导出 CSV」，会根据当前筛选条件导出所有候选人数据。

CSV 文件可用 Excel 直接打开（已包含 UTF-8 BOM，中文不乱码）。

---

### 3.4 职位管理

#### 新建职位

1. 点击「＋ 新建职位」
2. 填写职位名称（必填）、部门、描述
3. 设置 AI 输出语言（中文 or 日语）
4. 配置技能规则：
   - **Must（必备技能）**：输入技能名按 Enter 添加，缺少这些技能会显著降分
   - **Nice to have（加分项）**：有这些技能会加分
   - **Reject（排除关键词）**：简历中出现这些词会扣分（如"在职"、"竞品公司"等）
5. 点击「💾 保存」

#### 编辑/删除职位

在职位卡片上点击 **✏ 编辑** 或 **🗑 删除**（删除前有确认提示）。

---

### 3.5 上传简历

**适用场景：** HR 收到候选人发来的简历文件，需要手动录入系统。

1. 选择目标职位（必填）
2. 填写候选人姓名（必填）
3. 点击上传区域 或 将文件拖拽进来
4. 支持 **PDF、DOC、DOCX** 格式，可批量添加多个文件
5. 点击「开始上传并评分」
6. 上传完成后显示每个文件的结果（评级、分数）

系统会自动完成：
- 解析简历文本（PDF/DOCX → 纯文本）
- 识别毕业院校并查询层级（S/A/B/C/D）
- 识别日语能力等级（JLPT N1~N5）
- AI 根据职位要求进行评分
- 将候选人和评分存入数据库

---

### 3.6 邮件收取

**适用场景：** 系统会自动轮询 hr@ivis-sh.com 收件箱，也可以手动触发一次。

1. 在下拉框中选择「接收到的简历归入哪个职位」
2. 点击「📬 开始收取邮件」
3. 等待处理完成（时间取决于未读邮件数量和 AI 评分速度）
4. 查看结果：本次新增了几名候选人
5. 点击「📊 查看邮件统计」可看到历史处理汇总

---

### 3.7 实时通知

系统通过 WebSocket 与后端保持连接（导航栏右侧绿点表示已连接）：

- 邮件处理时新候选人入库，右下角会弹出通知
- AI 评分完成时也会弹出通知
- 候选人列表和 Dashboard 会自动刷新

---

### 3.8 筛选日语 N2 以上候选人（重要需求）

1. 进入「👥 候选人」页面
2. 在 **JLPT** 下拉框选择 `N2`
3. 系统会显示所有识别出 N2 等级的候选人

> ⚠️ 注意：JLPT 等级是从简历文本中用正则提取的，如果候选人简历里没有明确写 N2/N1 等字样，则此字段为空（显示「—」）。建议在初步筛选后，点开详情确认。

---

### 3.9 院校等级含义

| 等级 | 国内对应 | 国际对应（QS排名） | AI评分分数 |
|------|---------|-----------------|-----------|
| **S** | 985 院校（清华/北大/复旦等） | QS ≤ 50（东大/京大/MIT等） | 95 |
| **A** | 211 / 双一流 | QS 51-100 | 85 |
| **B** | 省重点一本 | QS 101-300 | 70 |
| **C** | 普通一本 | QS 301-500 | 55 |
| **D** | 普通本科 | QS 500+ / 未匹配 | 30 |

---

### 3.10 AI 评分说明

AI 综合评分（0-100）由四部分加权计算：

```
总分 = 必备技能分 × 0.5
     + 加分项分  × 0.2
     + 院校分    × 0.2
     - 扣分项    × 0.1
```

| 评级 | 分数范围 | 建议 |
|------|---------|------|
| **A** | ≥ 80 | 强烈推荐，优先安排面试 |
| **B** | 65-79 | 推荐，可安排面试 |
| **C** | 50-64 | 一般，视实际情况决定 |
| **D** | 35-49 | 较弱，谨慎考虑 |
| **F** | < 35 | 不推荐 |

---

## 四、常见问题

**Q：前端打开显示「加载失败」？**
A：确认后端已启动（`bun dev`），且监听在 `localhost:3001`。

**Q：WebSocket 显示断开（红点）？**
A：后端未启动，或浏览器阻止了 WebSocket 连接。正常情况下后端启动后会自动重连。

**Q：上传简历后 JLPT 显示空？**
A：简历中没有明确写 N1/N2/N3/N4/N5 字样。建议在候选人详情的备注中手动记录。

**Q：院校层级显示「—」？**
A：院校未在数据库中匹配。可运行 `bun run db:seed-universities` 补充院校数据，或通过 `GET /api/universities` 查看已有院校。

**Q：邮件收取提示连接失败？**
A：Gmail 账号开启了两步验证需使用 App Password。进入 Google 账号 → 安全 → 两步验证 → 应用专用密码，生成后替换 `.env` 中的 `IMAP_PASS`。

**Q：CSV 导出在 Excel 中中文乱码？**
A：CSV 文件已包含 UTF-8 BOM，正常情况下 Excel 不会乱码。如遇问题，用 Excel「数据 → 从文本/CSV 导入」，选择 UTF-8 编码。
