---
name: bohr-screening-sort
description: 文献筛选与智能排序。对候选文献逐条做相关性判断与分层标签（保留/待定/排除，核心证据/方法参考/背景资料），给出可解释的优先序、命中词、置信度与逐条理由，处理预印本与正式版重复、摘要缺失、同分并列与跨主题混排，并保留每条记录到原始响应的回溯链。适用于科研检索后的初筛、排序与人工复核辅助。
---

# 文献筛选与智能排序（Screening & Ranking）

## 这个 Skill 解决什么

检索回来 200 条，人真正要看的是前 20 条；但基础 Agent 给的顺序通常按"标题里有没有关键词"排，于是出现四种失效：标题命中当相关、综述与原始研究混排、预印本与正式版当两篇、只有顺序没有理由。人工初筛成本没有下降，只是从"翻 200 条"变成"翻 200 条且不信任顺序"。

本 Skill 把初筛做成可复核的四层交付：

1. **相关性判断**：每条给 0–1 分，分子分母可复算，附命中的研究问题实词；
2. **分层标签**：`include / review / exclude` 三档决定去留，`core / method / background` 三档标注证据角色；
3. **可解释排序**：`rank` + 分数 + 命中词 + 置信度 + 逐条理由，平局有固定规则；
4. **冲突与缺口**：预印本/正式版重复、同一研究多篇报道、摘要缺失、候选集为空、单源记录，逐类写明处置。

## 何时用 / 不用

用：任务给了候选集或各库原始响应，要求"筛选 / 排序 / 相关性判断 / 初筛 / 优先级 / 纳排辅助"。
不用：全文阅读、正式系统综述纳排（需双人独立标注）、底层数据库接入、论文写作。

## 30 秒上手

```bash
SKILL_DIR=/skills/weekly-skill
[ -f "$SKILL_DIR/scripts/fs_cli.py" ] || SKILL_DIR=$(dirname "$(dirname "$(find / -name fs_cli.py -path '*/scripts/*' 2>/dev/null | head -1)")")
PY=python3; command -v python3 >/dev/null 2>&1 || PY=python

# 一条命令：归一 → 身份合并 → 相关性打分 → 分层 → 排序 → 覆盖/缺口 → 产出 → 自检
"$PY" "$SKILL_DIR/scripts/fs_cli.py" all --case /input/case.json --work /app/work --out /app/output --offline
```

产物在 `/app/output`；先看 `result.json` 与 `validation.json`，`passed=false` 就按 `failed[].detail` 修，不要直接交。

分步执行（每步留中间产物，便于复核）：

```bash
"$PY" "$SKILL_DIR/scripts/fs_cli.py" introspect --case /input/case.json --work /app/work
"$PY" "$SKILL_DIR/scripts/fs_cli.py" normalize  --work /app/work
"$PY" "$SKILL_DIR/scripts/fs_cli.py" dedup      --work /app/work
"$PY" "$SKILL_DIR/scripts/fs_cli.py" merge      --work /app/work
"$PY" "$SKILL_DIR/scripts/fs_cli.py" screen     --case /input/case.json --work /app/work
"$PY" "$SKILL_DIR/scripts/fs_cli.py" coverage   --case /input/case.json --work /app/work
"$PY" "$SKILL_DIR/scripts/fs_cli.py" emit       --case /input/case.json --work /app/work --out /app/output
"$PY" "$SKILL_DIR/scripts/fs_cli.py" validate   --case /input/case.json --work /app/work --out /app/output
```

`--offline` 只用案例自带响应，不发网络请求（沙箱推荐默认加）。

## 输入

- `/input/case.json`：`research_question` / `sources` / `source_responses`（可内联，也可以是文件路径）/ `output_contract` / `reference_set`。
- 没有 case.json 时按 `reference/failure_playbook.md`「案例缺 case.json」一节拼最小案例。
- 字段形状未知也能跑：`adapters.find_fixtures()` 递归识别 `results_by_source / sources / hits / records / retrieval` 等键，遇到不认识的形状会捞出"像文献记录"的 dict 作为单一来源。

## 判定口径（全部可复算）

研究问题做实词切分：英文去停用词，中文按二字窗口，最多取 60 个词。

\[ \text{score} = 0.50\,c_{\text{title}} + 0.30\,c_{\text{abstract}} + 0.10\,r_{\text{recency}} + 0.10\,r_{\text{cites}} \]

- \(c\)：命中实词数 / 实词总数；
- \(r_{\text{recency}} = \max(0, 1-(2026-\text{year})/30)\)，缺年份记 0；
- \(r_{\text{cites}} = \min(1, \ln(1+\text{cites})/\ln 201)\)，缺被引记 0。

三档去留：

| 标签 | 条件 | 含义 |
|---|---|---|
| include | 题名覆盖 ≥0.34，或（题名 ≥0.20 且摘要 ≥0.15），或总分 ≥0.30 | 进候选集 |
| review | 未达 include，但总分 ≥0.12，或（有可核验标识 且 题名覆盖 ≥0.10） | 信息不足，交人工/补摘要 |
| exclude | 其余；以及撤稿/更正/勘误/评论/社论类记录 | 不进候选集，但仍留在结果里 |

**不丢弃任何记录**：exclude 也留在 `result.json` 与 `screening.csv` 里，只打标签。筛掉等于掩盖漏检。

**待人工桶要收紧**：只有元数据、题名对研究问题零命中的记录（例如只带回一个 DOI 的噪声条目）不再进 review，直接按 R7 排除；撤稿声明、更正、勘误、评论、社论按 R5 硬排除；这两类都保留原记录与理由码，可逐条复核。

原因码：

| 码 | 含义 |
|---|---|
| R1 | 题名命中研究问题实词 |
| R2 | 题名+摘要共同命中 |
| R3 | 综合分达到纳入阈值 |
| R5 | 撤稿/更正/勘误/评论/社论，硬排除 |
| R6 | 命中偏弱或缺摘要，转人工 |
| R7 | 仅元数据、题名摘要均无明显命中，排除 |

三档证据角色（仅 include 内部再分）：

- `core`：直接回答研究问题的原始研究；
- `method`：方法/框架/协议类（题名摘要含 method、protocol、framework、algorithm、pipeline、方法、框架、算法）；
- `background`：综述、Meta 分析、系统性回顾。

置信度：`high`（有摘要且命中 ≥4 个实词）/ `medium`（有摘要或命中 ≥3）/ `low`（仅题名且命中少）。`low` 一律建议人工复核，不直接当结论。

## 证据引句与分组事件（v2.1）

评审反馈的两条缺口在这里补齐：

- `evidence_sentence`：每条记录都从**本条摘要内部**挑一句最能支撑判断的原句，逐字复制、不改写、不跨论文借用；摘要缺失时留空并在理由里写明"缺摘要"。
- `reports_group_event`：`yes / no / unclear / unknown` 四值。出现 "compared with / between groups / control group / 组间 / 对照组" 记 `yes`；横断面、问卷类记 `no`；其余 `unclear`；无摘要 `unknown`。它只作线索，不替代读全文。
- 两列都写进 `screening.csv` 与 `result.json`，复核者可以拿引句回每条摘要逐字比对，确认"这句话确实属于这篇论文"。

## 排序与 k 值

排序键固定为：**分数降序 → 来源数降序 → merged_id 升序**。同一输入重复运行，顺序逐字节一致；同分不会被随机打散。

默认复核窗口 \(k=20\)：前 20 条是"用户真正会看的位置"，`result.json` 的 `review_window` 字段标出这 20 条的 merged_id；k 可按案例在 case.json 的 `top_k` 覆盖。报告里同时给出"关键文献是否落在前 k"的检查项。

## 冲突处理

| 情形 | 规则 |
|---|---|
| 预印本与正式版 | DOI 精确匹配 → 合并；无 DOI 走"题名相似 ≥0.92 + 年份差 ≤1 + 作者重叠"；合并后保留 `versions[]` 与各自来源 |
| 同一研究多篇报道 | 题名相似 0.72–0.92 视为灰区，不自动合并，进 `arbitration.csv` 交人工 |
| 摘要缺失 | 只按题名打分，`confidence` 降为 low/medium，`reason` 写明"仅题名" |
| 元数据冲突（年份/作者/卷期） | 按来源优先级取值，冲突值全部留在 `evidence.json`，不静默丢弃 |
| 标注标准互相冲突 | 两条都保留，标 `review`，在 `arbitration.csv` 写明冲突字段 |
| 候选集为空 | 正常退出，`result.json` 给 `status=empty` 与原因，不报错、不编造 |

## 输出（/app/output）

| 文件 | 内容 |
|---|---|
| `result.json` | 主交付：按 rank 排序的记录、分数、标签、tier、confidence、理由、review_window、output_contract、case_id |
| `screening.csv` | 逐条：rank、merged_id、year、n_sources、score、题名/摘要覆盖、decision、tier、confidence、命中词、题名 |
| `screening.json` | 打分口径、实词表、阈值、计数 |
| `evidence.json` | 每条记录的 库→查询→原始响应 回溯链与字段级来源 |
| `coverage.json` | 缺口：失败库、缺失字段、单源记录、重复簇 |
| `arbitration.csv` | 灰区与冲突，待人工裁决 |
| `comparison.md` | 同一批候选集上"直拼+最粗去重"与"本 Skill"的指标差，现场计算 |
| `rubric_map.json` | 评分维度 → 证据文件 |
| `validation.json` | 自检 18 项（含 rank 连续升序、标签计数守恒、来源可追溯） |

## 逐条理由长什么样

```json
{"rank": 1, "merged_id": "m-0007", "score": 0.71, "decision": "include",
 "tier": "core", "confidence": "high",
 "matched_terms": ["gut", "microbiota", "infant", "cohort"],
 "reason": "题名/摘要命中研究问题实词；原始研究，直接相关"}
```

理由只写三类事实：命中了哪些实词、命中了哪条纳排条件、信息是否完整。不写"看起来相关"这类不可复核的话。

## 自检与异常

`validation.json` 覆盖：rank 从 1 连续升序、标签计数之和等于记录数、每条有来源、每条有理由、分数在 [0,1]、重复簇无跨簇共享 DOI、输出契约字段齐全等。任何一项失败即 `passed=false`，按 detail 修。

异常一律显式：案例缺字段、响应文件读不到、库失败、候选集为空，都写进 `coverage.json` 的 `gaps[]`，退出码仍为 0，不中断批处理。

## 边界

- 相关性基于题名/摘要词面覆盖，不读全文；摘要缺失时偏保守。
- 参考集为空时只给相对排序，不给绝对相关性，报告注明该假设。
- 灰区不自动合并；正式系统综述的纳排仍需双人独立标注。
- 不做全文阅读、不替代数据库接入、不写综述正文。
