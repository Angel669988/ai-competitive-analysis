# AI Competitive Analysis Skill

[中文](#中文) | [English](#english)

---

## 中文

### 概述

**AI Native 产品竞品分析 Skill** — 帮 AI PM 针对某个产品方向，系统性地分析竞争格局，输出一份可直接发给老板/高管的结构化报告。

核心回答一个问题：**这个方向，现在值不值得做，我们的切入点在哪。**

### 适用场景

- 新产品方向立项评估
- AI 应用层竞争格局调研
- 竞品深度对比分析
- 市场进入时机判断

### 触发方式

以下关键词会自动触发本 Skill：

> 竞品分析、竞品调研、做竞分、立项评估、市场调研、竞争格局、对标分析、competitive analysis、market research、product landscape

### 分析框架

采用**五步流程 + 五维分析**的结构化方法：

```
第一步：信息收集 ─── 先问再分析，确认关键背景信息
     │
第二步：竞品识别 ─── 直接竞品 / 间接竞品 / 潜在威胁
     │
第三步：信息搜索 ─── 短词精确搜索 + 降级处理机制
     │
第四步：五维分析 ─── 市场规模 / 用户痛点 / 竞品壁垒 / 差异化空间 / 入场时机
     │
第五步：输出报告 ─── 结论前置，结构化模板，角标引用
```

#### 五维分析框架

| 维度 | 核心问题 |
|------|---------|
| 市场规模与增速 | 细分市场多大？AI 渗透率还有多少提升空间？ |
| 用户痛点与解决程度 | 用户真正的痛点是什么？竞品解决到什么程度？ |
| 竞品核心壁垒 | 模型能力 / 数据飞轮 / 生态集成 / 品牌信任 / 成本优势 |
| 差异化切入机会 | 竞品的结构性弱点在哪？哪些地方竞品不会去守？ |
| 入场时机判断 | 技术成熟度、用户教育、竞品节奏、监管风险 |

### 输出格式

生成的报告严格遵循以下结构：

```
> **结论**：[值得做 / 谨慎 / 不建议] ｜ [一句话核心理由]

## 竞争格局概览
## 核心竞品对比（表格）
## 五维评估（评分表）
## 我们的切入机会
## 主要风险
## 建议与下一步
## 参考资料
```

### 核心特性

- **结论驱动**：报告开头给出明确立场（值得做 / 谨慎 / 不建议），拒绝"各有优劣"的模糊结论
- **证据溯源**：关键数据带角标引用，推断标注 `[推断]`，缺失标注 `[未公开]`
- **信息不足先追问**：不假设场景，缺什么问什么
- **搜索策略优化**：短词精确搜索（1-6 词），每类信息独立搜索
- **优雅降级**：搜索受限时有完整的降级处理机制
- **模型能力前瞻**：每份报告评估"基础模型能力提升后壁垒是否还成立"

### 评测数据

基于 7 个测试用例的评测结果（v2）：

| 指标 | 使用 Skill | 不使用 Skill | 提升 |
|------|-----------|-------------|------|
| 通过率 | **93%** | 41% | **+52%** |

| 测试场景 | 使用 Skill | 不使用 Skill |
|---------|-----------|-------------|
| 合同审查方向（信息完整） | 6/6 ✅ | 4/6 |
| AI 写作工具（信息不足） | 2/2 ✅ | 0/2 |
| 法庭记录（竞品信息有限） | 4/4 ✅ | 3/4 |
| 英文输入 | 3/3 ✅ | 2/3 |
| 初创团队电商客服 | 4/4 ✅ | 2/4 |
| 字节跳动编程助手 | 4/4 ✅ | 1/4 |
| 视频剪辑（需 Web 搜索） | 3/6 | 0/6 |

> 注：Eval 7 的 3 项失败均因评测环境中 WebSearch 工具不可用，非 Skill 本身缺陷。

### 文件结构

```
ai-competitive-analysis/
├── SKILL.md                         # 核心 Skill 定义
├── references/
│   ├── report-template.md           # 报告结构模板
│   └── formatting-guide.md          # 排版与引用规范
└── evals/
    └── evals.json                   # 7 个评测用例
```

### 安装

将本仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/Angel669988/ai-competitive-analysis.git \
  ~/.agents/skills/ai-competitive-analysis
```

### 使用示例

```
我们是一家有千万 DAU 的笔记应用，想做 AI 合同审查功能，
已知竞品有 Harvey AI 和 SpellBook，帮我分析竞争格局。
```

```
We're building an AI document agent for enterprise.
Can you do a competitive analysis? We know Microsoft Copilot and Notion AI are in this space.
```

---

## English

### Overview

**AI Native Product Competitive Analysis Skill** — Helps AI PMs systematically analyze the competitive landscape for a product direction and produce a structured report ready for executive review.

Core question answered: **Is this direction worth pursuing, and where should we enter?**

### Use Cases

- New product direction feasibility assessment
- AI application layer competitive landscape research
- Deep competitor comparison analysis
- Market entry timing evaluation

### Trigger Keywords

> competitive analysis, market research, product landscape, competitive landscape, 竞品分析, 竞品调研, 立项评估, 市场调研

### Analysis Framework

A structured **5-step process + 5-dimension analysis**:

```
Step 1: Info Gathering ─── Ask before analyzing; confirm key context
     │
Step 2: Competitor ID ─── Direct / Indirect / Potential threats
     │
Step 3: Research ──────── Short precise searches + graceful degradation
     │
Step 4: 5D Analysis ───── Market size / Pain points / Moats / Differentiation / Timing
     │
Step 5: Report Output ─── Conclusion-first, structured template, cited sources
```

#### Five-Dimension Framework

| Dimension | Core Question |
|-----------|--------------|
| Market Size & Growth | How large is the niche? How much room for AI penetration? |
| User Pain Points | What are the real pain points? How well do competitors solve them? |
| Competitor Moats | Model capability / Data flywheel / Ecosystem integration / Brand trust / Cost advantage |
| Differentiation Opportunity | What are competitors' structural weaknesses they won't defend? |
| Entry Timing | Tech maturity, user education, competitor pace, regulatory risk |

### Output Format

Generated reports follow this strict structure:

```
> **Conclusion**: [Worth doing / Proceed with caution / Not recommended] | [One-line rationale]

## Competitive Landscape Overview
## Core Competitor Comparison (Table)
## Five-Dimension Assessment (Scored Table)
## Our Entry Opportunity
## Key Risks
## Recommendations & Next Steps
## References
```

### Key Features

- **Conclusion-driven**: Clear stance upfront (Go / Caution / No-go) — no vague "it depends"
- **Evidence-traced**: Key data with footnote citations, inferences marked `[Inferred]`, gaps marked `[Undisclosed]`
- **Ask before assuming**: Probes for missing context instead of fabricating scenarios
- **Optimized search strategy**: Short precise queries (1-6 words), separate searches per info need
- **Graceful degradation**: Complete fallback mechanisms when search is limited
- **Model capability foresight**: Every report assesses "will this moat hold if foundation models improve?"

### Benchmark Results

Evaluation across 7 test cases (v2):

| Metric | With Skill | Without Skill | Delta |
|--------|-----------|---------------|-------|
| Pass Rate | **93%** | 41% | **+52%** |

| Test Scenario | With Skill | Without Skill |
|--------------|-----------|-------------|
| Contract review (complete info) | 6/6 ✅ | 4/6 |
| AI writing tool (incomplete info) | 2/2 ✅ | 0/2 |
| Court recording (limited competitor data) | 4/4 ✅ | 3/4 |
| English language input | 3/3 ✅ | 2/3 |
| Startup e-commerce CS tool | 4/4 ✅ | 2/4 |
| ByteDance coding assistant | 4/4 ✅ | 1/4 |
| Video editing (requires web search) | 3/6 | 0/6 |

> Note: 3 failures in Eval 7 were caused by WebSearch tool unavailability in the test environment, not a Skill deficiency.

### File Structure

```
ai-competitive-analysis/
├── SKILL.md                         # Core Skill definition
├── references/
│   ├── report-template.md           # Report structure template
│   └── formatting-guide.md          # Formatting & citation guide
└── evals/
    └── evals.json                   # 7 evaluation test cases
```

### Installation

Clone this repo into your Claude Code skills directory:

```bash
git clone https://github.com/Angel669988/ai-competitive-analysis.git \
  ~/.agents/skills/ai-competitive-analysis
```

### Usage Examples

```
We're a note-taking app with 10M DAU, exploring AI contract review.
Known competitors: Harvey AI and SpellBook. Analyze the competitive landscape.
```

```
我们是字节跳动旗下产品，想做 AI 编程助手，对标 GitHub Copilot 和 Cursor。
```

---

## License

MIT
