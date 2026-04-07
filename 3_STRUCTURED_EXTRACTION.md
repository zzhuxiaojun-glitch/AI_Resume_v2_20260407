# 3_STRUCTURED_EXTRACTION — LLM 结构化简历提取 + 评分权重配置

> 文档生成日期：2026-04-07

---

## 一、功能概述

在原有 `parseResume()` 文本提取的基础上，新增 **LLM 结构化信息提取**步骤，以及 **HR 可自定义的 AI 评分权重**配置。

### 两种提取方式并存（互补）

| 提取方式 | 技术 | 费用 | 提取字段 |
|---------|------|------|---------|
| **方式 A：本地正则（原有，保留）** | `extractUniversityName()` + `extractJlptLevel()` | 免费 | 毕业院校名 → 层级 S/A/B/C/D、JLPT 等级 N1~N5 |
| **方式 B：LLM 结构化提取（新增）** | DeepSeek Chat + `extractStructuredResume()` | ~¥0.003/份简历 | 见下表 |

### 优先级规则

- **院校 / JLPT**：正则结果优先，LLM 结果作为兜底（正则未匹配时才使用）
- **其他字段**（姓名、电话、年龄等）：仅 LLM 提取，正则不涉及

---

## 二、LLM 结构化提取字段

| 字段 | 数据库列名 | 类型 | 说明 |
|------|-----------|------|------|
| 姓名 | `name` | text | 上传时用户填写优先；填"Unknown"则用 LLM 提取 |
| 手机号 | `phone` | text | 保留原始格式（如 `138-0000-0000`） |
| 年龄 | `age` | integer | 整数；无法确定返回 null |
| 性别 | `gender` | text | 男 / 女 / 其他 / null |
| 最高学历 | `educationLevel` | text | 博士 / 硕士 / 本科 / 专科 / 高中 / 其他 |
| 专业 | `major` | text | 如"计算机科学与技术" |
| 毕业院校 | `university` | text | 作为正则的兜底 |
| JLPT 等级 | `jlptLevel` | enum N1~N5 | 作为正则的兜底 |
| 工作年限 | `workYears` | integer | 应届生 = 0 |
| 赴日/外地意向 | `relocationWilling` | boolean | true=愿意 / false=不愿意 / null=未提及 |

---

## 三、处理流程（上传 / 邮件两路相同）

```
简历文件（PDF / DOCX）
       │
       ▼
① parseResume()          — 本地文本提取（免费，pdf-parse / mammoth）
       │
       ▼
② 正则提取               — extractUniversityName() + extractJlptLevel()（免费）
       │
       ├──────────────────────────────────────┐
       ▼                                      ▼
③ extractStructuredResume()          ③ scoreResume()
   LLM 结构化提取                        LLM AI 评分
   （DeepSeek Chat, ~1 个请求）          （DeepSeek Chat, ~1 个请求）
   ─ 并发执行，节省时间 ─────────────────────────────────
       │                                      │
       └──────────────┬───────────────────────┘
                      ▼
④ DB 写入候选人 + 简历 + 评分（事务）
   正则结果优先，LLM 结果兜底/补充
```

**并发策略：** `Promise.all([extractStructuredResume, scoreResume])` — 两个 LLM 请求同时发出，总延迟约等于单次请求时间（而非两倍）。

---

## 四、费用评估

### DeepSeek Chat 定价（截至 2026-04）

| 项目 | 单价（标准缓存未命中） |
|------|---------------------|
| 输入 Token | $0.27 / 1M tokens（约 ¥1.96/1M） |
| 输出 Token | $1.10 / 1M tokens（约 ¥8.00/1M） |

### 各环节 Token 消耗估算

**一份典型简历（约 500～2000 汉字 ≈ 600～2500 tokens）**

#### 步骤 ①：本地文本提取

| 格式 | 工具 | Token 消耗 | 费用 |
|------|------|-----------|------|
| PDF | pdf-parse（本地） | 0 | **免费** |
| DOCX | mammoth（本地） | 0 | **免费** |
| DOC | mammoth（本地） | 0 | **免费** |

> 文本提取完全在本地执行，无 API 调用，无论何种格式均**免费**。

#### 步骤 ③-A：结构化提取（新增 LLM 调用）

| 项目 | Token 数量 | 备注 |
|------|-----------|------|
| 系统提示 + 指令 | ~200 tokens | 固定开销 |
| 简历文本（截取前 3000 字符） | 600～2500 tokens | 视简历长短 |
| 输出（JSON 结果） | ~150 tokens | 固定格式 |
| **合计输入** | 800～2700 tokens | |
| **合计输出** | ~150 tokens | |

**单次费用：** `(1750 × 1.96 + 150 × 8.00) / 1,000,000` ≈ **¥0.0034 / 份** （约 0.003 元）

#### 步骤 ③-B：AI 评分（原有）

| 项目 | Token 数量 |
|------|-----------|
| 提示词（含职位描述 + 简历） | 2000～4000 tokens |
| 输出（JSON 评分结果） | ~300 tokens |

**单次费用：** `(3000 × 1.96 + 300 × 8.00) / 1,000,000` ≈ **¥0.0082 / 份**

### 合计每份简历 AI 费用

| 步骤 | 费用 |
|------|------|
| 文本提取（PDF/DOCX） | ¥0.00（免费） |
| 正则提取（院校/JLPT） | ¥0.00（免费） |
| LLM 结构化提取（新增） | ≈ **¥0.003** |
| LLM AI 评分（原有） | ≈ ¥0.008 |
| **总计** | ≈ **¥0.011 / 份** |

### 批量处理成本参考

| 简历数量 | 结构化提取成本 | AI 评分成本 | **总计** |
|---------|--------------|------------|---------|
| 10 份 | ¥0.03 | ¥0.08 | **¥0.11** |
| 100 份 | ¥0.30 | ¥0.82 | **¥1.12** |
| 500 份 | ¥1.50 | ¥4.10 | **¥5.60** |
| 1000 份 | ¥3.00 | ¥8.20 | **¥11.20** |

> **结论：** 新增结构化提取仅使每份简历 AI 成本增加约 **¥0.003（0.3 分）**，批量处理 1000 份总成本约 **¥11.2 元**，成本极低。

---

## 五、评分权重自定义功能

### 背景

原有 AI 评分权重**硬编码**在 Prompt 中（`mustScore×0.5 + niceScore×0.2 + educationScore×0.2 − rejectPenalty×0.1`），HR 无法修改。

### 新设计

每个**职位**独立保存 `scoringWeights` 配置（JSONB 字段），HR 在职位编辑界面通过**滑块**自定义：

```json
{
  "must": 0.5,
  "nice": 0.2,
  "education": 0.2,
  "reject": 0.1
}
```

评分公式：
```
totalScore = mustScore × must
           + niceScore × nice
           + educationScore × education
           − rejectPenalty × reject
```

### 如何使用（前端操作）

1. 进入「💼 职位管理」→ 新建或编辑职位
2. 滑动底部的**权重滑块**（步长 0.05）
3. 实时显示权重合计和评分公式预览
4. 建议：`must + nice + education = 1.0`（正项合计为 1，reject 为惩罚系数）
5. 保存后，该职位下的所有**新上传简历**将使用新权重评分

### 权重配置建议

| 场景 | must | nice | education | reject |
|------|------|------|-----------|--------|
| **默认（均衡）** | 0.50 | 0.20 | 0.20 | 0.10 |
| **技术岗位（技能优先）** | 0.65 | 0.20 | 0.10 | 0.05 |
| **管理岗位（学历优先）** | 0.40 | 0.15 | 0.35 | 0.10 |
| **严格筛选（高扣分）** | 0.50 | 0.15 | 0.15 | 0.20 |
| **新人友好（宽松）** | 0.50 | 0.30 | 0.15 | 0.05 |

---

## 六、数据库变更（Migration 0005）

**文件：** `drizzle/0005_dusty_wildside.sql`

```sql
-- candidates 新增字段
ALTER TABLE "candidates" ADD COLUMN "age" integer;
ALTER TABLE "candidates" ADD COLUMN "gender" text;
ALTER TABLE "candidates" ADD COLUMN "educationLevel" text;
ALTER TABLE "candidates" ADD COLUMN "major" text;
ALTER TABLE "candidates" ADD COLUMN "workYears" integer;
ALTER TABLE "candidates" ADD COLUMN "relocationWilling" boolean;

-- positions 新增权重配置
ALTER TABLE "positions" ADD COLUMN "scoringWeights" jsonb
  DEFAULT '{"must":0.5,"nice":0.2,"education":0.2,"reject":0.1}'::jsonb NOT NULL;
```

---

## 七、新增/变更文件列表

| 文件 | 类型 | 说明 |
|------|------|------|
| `src/services/resume-extractor.ts` | **新建** | LLM 结构化提取服务 |
| `src/db/schema.ts` | 修改 | candidates 新增 6 列，positions 新增 scoringWeights |
| `src/services/ai-scorer.ts` | 修改 | 新增 `ScoringWeights` 接口，支持自定义权重 |
| `src/routes/resumes.ts` | 修改 | 并发调用 extractStructuredResume + scoreResume |
| `src/services/email.ts` | 修改 | Phase 2 并发调用提取+评分，回填结构化字段 |
| `drizzle/0005_dusty_wildside.sql` | **新建** | 数据库迁移文件 |
| `hr_frontend/index.html` | 修改 | 候选人列表/详情展示新字段，职位编辑增加权重滑块 |

---

## 八、注意事项

1. **LLM 提取准确率**：受简历写作质量影响，结构较差的简历提取精度会下降。`null` 表示 LLM 无法从文本中识别该字段，而非系统错误。

2. **赴日意向提取**：仅当简历中有明确文字（如"愿意赴日""不接受外派"等）才会返回 true/false，未提及时返回 null。

3. **费用控制**：如需关闭结构化提取以节省 API 费用，可在 `src/routes/resumes.ts` 和 `src/services/email.ts` 中将 `extractStructuredResume()` 调用注释掉，不影响其他功能。

4. **数据库迁移**：运行 `bun run db:migrate` 后，新字段默认为 NULL，已有数据不受影响。
