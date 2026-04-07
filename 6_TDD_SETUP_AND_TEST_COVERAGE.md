# TDD 建立、Skill 创建与测试覆盖补全

**日期**: 2026-04-07  
**归属**: AI_Resume_v2_20260407 第二轮 Chat 记录

---

## 一、什么是 TDD（前辈的建议）

前辈说"让 AI TDD 开发，先写测试"——这是 **Test-Driven Development（测试驱动开发）**。

### 核心规则
```
RED   → 先写一个会失败的测试（描述期望行为）
GREEN → 写最少的代码让测试通过
REFACTOR → 整理代码，保持测试绿色
```

**关键原则：必须先看到测试失败，才能证明测试在测真实的东西。**  
先写代码再补测试 = 测试一开始就通过 = 无法证明有效。

### 本项目 TDD 工具
- 测试运行器：`bun test`（bun:test，非 Jest/Vitest）
- mock 机制：`test/setup.ts` 通过 `bunfig.toml` preload 加载，preemptive 替换所有外部依赖
- HTTP 层测试：`app.handle(new Request(...))` 无需启动真实服务器

---

## 二、发现并修复的 Mock 缺口

运行 `bun test` 时发现 9 个测试失败（resumes、universities 等），根本原因：

### 缺口 1：`extractJlptLevel` 未加入 mock

`test/setup.ts` 的 `university-lookup` mock 块中缺少 `extractJlptLevel`，  
但 `src/routes/resumes.ts` 导入了它，导致路由测试时报：

```
SyntaxError: Export named 'extractJlptLevel' not found in module
```

**修复**（`test/setup.ts` 第 214 行附近）：
```ts
mock.module(resolve(ROOT, "src/services/university-lookup"), () => ({
  // ... 其他函数 ...
  extractJlptLevel: (_text: string) => null,   // ← 补充
}));
```

### 缺口 2：`extractStructuredResume` 未加入 mock

`src/routes/resumes.ts` 新增了 LLM 结构化提取调用，但 `test/setup.ts` 未 mock，  
测试时会真正调用 DeepSeek API → 超时 → 500。

**修复**（新增 mock 模块）：
```ts
mock.module(resolve(ROOT, "src/services/resume-extractor"), () => ({
  extractStructuredResume: async () => ({
    name: null, phone: null, age: null, gender: null,
    education: null, major: null, university: null,
    jlptLevel: null, workYears: null, relocationWilling: null,
  }),
}));
```

**修复后结果：** 9 fail → **0 fail**，通过数从 105 → 159。

---

## 三、hr-backend-tdd Skill 创建

### 目的
让 Claude 在未来每次对 hr_backend 做改动时，自动遵循 TDD 流程，不需要每次重新解释 mock 模式和项目规范。

### Skill 位置
```
~/.claude/skills/hr-backend-tdd/SKILL.md
```

### Skill 触发条件
当对话中出现以下内容时自动触发：
- "加功能"、"修 bug"、"加端点"、"加字段"、"重构"
- 任何针对 hr_backend 的实现类任务

### Skill 核心内容
1. **项目路径和测试命令**（`bun test`）
2. **Red-Green-Refactor 三步流程**及代码模板
3. **Chainable Drizzle mock 写法**（每个测试文件的标准模式）
4. **所有已注册 mock 的一览表**（防止漏加导致 500）
5. **测试文件对应表**（路由 → 测试文件）
6. **DB schema 变更流程**（generate → migrate → test）
7. **完成检查清单**

### 打包
```bash
python3 ~/.claude/skills/skill-creator-new/scripts/package_skill.py \
  ~/.claude/skills/hr-backend-tdd
# → AI_Resume_v2_20260407/hr-backend-tdd.skill
```

---

## 四、PRD 编写（PRD.md）

基于对源码的完整分析（schema、routes、services）编写了 `PRD.md`，包含：

- 7 个功能模块（F1 职位 → F7 健康检查）
- 30+ 需求条目，含优先级（P0/P1/P2）
- API 端点一览表（19 个端点）
- 评分公式
- 非功能性需求
- 费用估算

---

## 五、测试覆盖补全（从 159 → 178 个测试）

### 发现缺口

通过逐一比对 PRD 需求与现有测试用例，发现以下 4 处未覆盖：

| 缺口 | PRD ID |
|------|--------|
| `extractJlptLevel` 纯函数没有测试 | F2-6 |
| `GET /candidates/stats`、`/export`、`/search` 没有测试 | F3-3/F3-4/F3-5 |
| `scoringWeights` 在职位创建/传递中没有测试 | F1-7 / F2-15b |
| 上传简历响应中 `structuredInfo` 字段没有断言 | F2-7 |

### 新增测试

**`test/university-tiers.test.ts`** — extractJlptLevel 8 个用例：
```ts
it("extracts N2 from 'JLPT N2'", () => {
  expect(extractJlptLevel("持有 JLPT N2 证书")).toBe("N2");
});
it("picks the highest level when multiple are mentioned", () => {
  expect(extractJlptLevel("曾持有N3，现已通过N1考试")).toBe("N1");
});
// ... 共 8 个
```

**`test/candidates.test.ts`** — stats / export / search / jlptLevel 筛选：
- `GET /stats` 返回 5 个维度字段
- `GET /export` Content-Type、UTF-8 BOM、header 行、Content-Disposition
- `GET /search` 空 q、有结果、limit 限制
- `GET ?jlptLevel=N2` 筛选参数

**`test/positions.test.ts`** — skillConfig / scoringWeights：
```ts
it("accepts custom scoringWeights", async () => { ... });
it("accepts skillConfig with must/nice/reject arrays", async () => { ... });
```

**`test/resumes.test.ts`** — structuredInfo + 权重传递：
```ts
it("passes position scoringWeights to scoreResume", async () => {
  const scoreSpy = spyOn(aiScorer, "scoreResume");
  // 验证第 7 个参数（weights）与 position.scoringWeights 一致
  expect(callArgs[6]).toEqual({ must: 0.65, nice: 0.20, education: 0.10, reject: 0.05 });
});
```

### 同步修复 Fixture

`FAKE_POSITION` 缺少 `scoringWeights` 字段（与 schema 不同步），补全：
```ts
export const FAKE_POSITION = {
  // ...
  scoringWeights: { must: 0.5, nice: 0.2, education: 0.2, reject: 0.1 },
  // ...
};
```

### 最终结果

```
178 pass，0 fail，308 expect() calls
19 个测试文件，运行时间 ~437ms
```

---

## 六、相关文件

| 文件 | 内容 |
|------|------|
| `PRD.md` | 完整产品需求文档 |
| `TEST_REPORT.md` | 业务标准测试结果报告 |
| `~/.claude/skills/hr-backend-tdd/SKILL.md` | TDD Skill 定义文件 |
| `hr_backend/test/setup.ts` | mock 配置（含本次修复）|
| `hr_backend/test/candidates.test.ts` | 候选人 API 测试（新增 stats/export/search）|
| `hr_backend/test/university-tiers.test.ts` | 院校/JLPT 提取纯函数测试 |
