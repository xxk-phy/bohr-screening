# SUBMISSION · 文献筛选与智能排序

## 好任务

检索不是难点，初筛才是。"找到 200 篇"之后，人要做的第一件事是判断哪 20 篇值得读、哪 150 篇可以放下、剩下 30 篇为什么拿不准。基础 Agent 在这一步的四种失效，都能在真实交付里看到：

- **标题命中当相关**：题名里出现关键词就排前面，实际研究对象、方法或人群并不匹配；
- **综述与原始研究混排**：证据等级不同，却按同一个"相关"尺度排序；
- **版本重复当两篇**：预印本与正式发表、会议版与期刊版各占一行，用户读了两遍同一篇；
- **只有顺序没有理由**：用户不知道为什么排除、为什么第一，也不知道换一批候选集后这个顺序还成不成立。

这道题值得做，因为初筛是科研检索的结算口：**排序不可解释，后面所有精读都在为错误顺序付时间**。

## 好作品

一个可被 Agent 调用的 Skill，一条命令完成「读候选集 → 逐条相关性判断 → 分层标签 → 排序 → 重复/版本合并 → 缺口声明 → 自检」：

```bash
"$PY" "$SKILL_DIR/scripts/fs_cli.py" all --case /input/case.json --work /app/work --out /app/output --offline
```

关键做法：

1. **相关性打分可复算**：研究问题做实词切分（英文去停用词，中文走二字窗口），
   \(\text{score} = 0.50\cdot c_{\text{title}} + 0.30\cdot c_{\text{abstract}} + 0.10\cdot r_{\text{recency}} + 0.10\cdot r_{\text{cites}}\)
   其中 \(c\) 为命中实词占比，时效按 30 年线性折算，被引做 \(\log(1+x)/\log(201)\) 压缩。权重与分子分母都写进 `screening.json`，换一批候选集仍可复算。
2. **三档标签，不丢记录**：`include / review / exclude` 三档各自写明判定条件；**任何一条都不从结果里删除**，只标标签与理由。筛掉就等于掩盖漏检，宁可标 `review` 交人工。
3. **排序可解释**：每条给 `rank`、`relevance_score`、`matched_query_terms`（命中了研究问题里的哪些词）与 `screening_reason`。平局按"分数 → 年份 → merged_id"固定顺序处理，重复运行顺序一致。
4. **重复与版本合并**：DOI/PMID 精确匹配 → 题名相似 + 年份容差 + 作者重叠 → 灰区进 `arbitration.csv` 交人工，不自动合并。合并后每条保留 `sources[]` 与字段级来源。
5. **缺口与异常显式**：候选集为空、摘要缺失、年份缺失、某库失败、单源记录，分别进 `coverage.json` 的缺口分类，不静默丢条目。
6. **同条件对照**：在同一批候选集上算"机械复制查询 + 直拼 + DOI/题名最粗去重"与"本 Skill"的指标差，写入 `comparison.md`，数字全部现场算。

输入：`/input/case.json`（研究问题、候选集/各库响应、output_contract、参考集，均可选）。
输出：`result.json` 主交付（按 rank 排序）+ `screening.csv`（逐条分数、标签、命中词、理由）+ `evidence.json`（来源链）+ `coverage.json`（缺口）+ `arbitration.csv`（灰区）+ `comparison.md`（对照）+ `rubric_map.json`（维度→文件）+ `validation.json`（自检 12 项）。

## 好效果

随包示例 `examples/case_min.json`（3 个来源、6 条原始响应，示意数据）上的实际运行结果：

| 指标 | 基础做法（直拼） | 本 Skill |
|---|---|---|
| 原始记录 | 6 条全部保留 | 6 条 → 合并 4 条（识别重复 2 条） |
| 重复识别 | 只按 DOI，漏掉无 DOI 的同文 | 题名+年+作者三层，灰区进仲裁 |
| 相关性 | 无，按返回顺序 | 每条 0–1 分，逐条给命中词 |
| 标签 | 无 | include / review / exclude 三档 |
| 来源可追溯 | 0% | 100% |
| 缺口声明 | 无 | 失败库、缺失字段、单源记录分别列出 |

`bench/` 下五个真实三库快照案例（162 条原始响应）回归：基线只去重 1 条，本 Skill 合并 4 条，多出的 3 条全部是无 DOI 的同文（预印本与期刊版、库内重复），只靠题名精确/近似 + 年份 + 作者才能判定；来源可追溯率从 0 提到 100%。

执行预算：`result.json` 带 `execution_budget`，`model_requests: 0`——打分、合并、排序全是确定性代码，运行期不调用模型；同一输入重复运行结果逐字节一致。

## 复现

```bash
"$PY" "$SKILL_DIR/src/reproduce.py"   # 读 /input/case.json，产物落 /app/output
"$PY" "$SKILL_DIR/scripts/fs_cli.py" screen --case examples/case_min.json --work /tmp/work --out /tmp/out
```

## 已知边界

- 相关性判断基于题名/摘要的实词覆盖，不读全文；摘要缺失时分会偏保守，`screening_reason` 会写明"仅题名"。
- 参考集为空时只能给"相对排序"，不能给"绝对相关性"；报告会注明该假设。
- 灰区（题名相似 0.72–0.92 且年/作者不能确认）不自动合并，交 `arbitration.csv` 人工裁决。
- 不做全文阅读、不做系统综述的正式纳排、不替代数据库接入。
