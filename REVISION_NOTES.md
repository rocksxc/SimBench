# 修改说明（ARR 投稿版 writing revision）

## 文件

| 文件 | 说明 |
|---|---|
| `Same_Models__..._SimBench_revised.zip` | **Overleaf 投稿包**：`main.tex`、`references.bib`、`acl.sty`、`acl_natbib.bst`、`figures/`、`tables/`（文件在 zip 根目录）。Overleaf → New Project → Upload Project 直接上传即可。编译器用 pdfLaTeX。 |
| `Same_Models__..._SimBench_revised_preview.pdf` | 本地编译好的预览 PDF（TeX Live 2023，pdfLaTeX + BibTeX），85 页。 |
| `Same_Models__..._SimBench/` | 修改后的源文件（与 zip 内容一致）。 |
| `Same_Models__..._SimBench.zip` | 原始投稿包，保留用于对照。 |

编译检查：无 LaTeX 错误、无未定义引用/文献；正文（到 Recommendations 结束）在第 8 页内，第 8 页还有约 5 行余量，Limitations 从第 8 页末开始。

## 修改原则

- **不改任何数字和结论。** 用脚本逐一比对了原稿和修改稿（正文、附录、全部表格）中出现的所有数字：没有新增或改动的数值；差异只来自格式（如 `+.274` 写成 `.274`、列表参数、日期拆成列表项）。
- 正文所有从原稿删掉的细节，都仍在附录表格中，并保留了指向这些表格的引用。
- 目标读者：各方向、各水平的 CS 研究者。做法是先讲结论再给数字，术语先定义再使用，每句话只讲一件事。

## 主要改动

### 正文
1. **Abstract**：按“问题 → 研究问题 → 方法 → 发现 → 建议”的顺序重写，去掉未定义的行话（remainder、full-mass、separable、spread 等），用平实的英语说明结论（301 → 280 词）。
2. **Introduction**：
   - 加了一个具体的例子说明为什么值得研究：Socrates 在共享 prompt 下对整条答案打分时比 parent 差 .213 TVD，但用它训练时的整数答案格式打分时好 .066。
   - 先把 readout 拆成三部分定义清楚（scored string / serialization / reduction），再介绍实验设计。
   - contributions 每条都先说结论，数字精简。
3. **Related work**：简短解释 surface-form competition、multiverse analysis、verbalized distribution 等概念。
4. **Audit Design**：
   - 3.2 分成 Scored string / Serialization / Reduction / Coverage 四个小段；四种 serialization 条件用 (1)–(4) 编号，并说明各自的用途。
   - 新增 “Coverage” 小段，直观说明为什么低 coverage 的 readout 不可靠。
   - 3.3 先定义 unit、winner、change、decisive reversal，再用 Mistral 的例子演示。
   - 3.4 说明 .05 阈值为什么等效于约 .06，以及 separable 的具体含义。
5. **Results**：每段用一句结论作为段首小标题；稳健性检验的数字集中放进新的 “How firm are these counts?” 段，主线结论因此更容易读。
6. **Recommendations / Limitations / Ethics**：拆开长句，内容不变。
7. **表格和图的标题**：Table 1（术语表）重写并补上 coverage、winner、decisive reversal；Table 2、Table 3、Figure 1、Figure 2 的标题都改写得更短、更清楚。

### 附录
- 附录开头新增 “Appendix overview”，说明每个附录的内容。
- 附录 G 中几段很长的句子（运行记录、表格清单、Generated answers、harness patch、compute 等）改成了列表和短句。
- 附录只加了 `\raggedbottom`：原稿中部分分栏被拉伸出大段空白，这个问题原来就有（log 里的 Underfull \vbox）。

### 术语统一（正文、附录、所有表格）
| 原术语 | 新术语 |
|---|---|
| remainder（coverage < .05） | low-coverage |
| full-mass（coverage ≥ .5） | high-coverage |
| event（被打分的字符串） | scored string / string（表格行名 `Event:` → `String:`） |
| contract | specification |
| decisive floor | decisive threshold |
| premise（DC-PMI） | content-free prompt (premise) |

`\label`/`\ref` 的键名没有改动。

## 需要作者确认的地方
1. **附录 G 的运行次数**：原文写 “in four runs”，但 Table（Design sequence）还记录了一次 *Fourth follow-up run*（2026-09-13，4.7 H100-hours），所以我按该表列成了 5 次运行。另外，Compute 段的总计（123.7 GPU-hours = 86.3 A100 + 37.4 H100）似乎**没有包含**这 4.7 H100-hours，请核对。
2. **Option order 段**：原文让读者看 Table 2 的 option-order 行，但这一行只在完整版表（Table 31, `tab:what-changes-full`）里，已改为引用该表。
3. 原文 “the nine pairs whose template ends in a newline”：OLMo-2 的模板其实也以换行结尾（只是换行被合并进了前一个 token）。已改成 “whose newline is scored first”，与 Table（joint tokenization）一致。
4. **AI-assistance disclosure**：加了一句 “Anthropic's Claude assisted with language editing of the manuscript”，请按实际情况修改或删除。
5. **Abstract 长度**：现在 280 词。ACL 格式指南建议不超过 200 词。如果需要更短的版本，可以用下面这段（约 190 词）：

   > Survey-simulation benchmarks such as SimBench compare a language model's distribution over answer options with human answer distributions. Because models output token probabilities, evaluators must choose a *readout*: which string to score, how to format the prompt, and how to combine per-token scores. We ask whether this choice changes which of two related checkpoints, a fine-tuned model or its parent, looks better. On 15 checkpoint pairs and 2,038 SimBench items, we compute every combination rule from the same stored log-probabilities. Changing only the combination rule produces a decisive reversal in about one comparison in eight when each checkpoint uses its usual prompt format, and in up to one in four under a shared prompt; half or more of these reversals involve a first-token readout that scores a token the model almost never produces. Two public evaluation harnesses reproduce this problem; we release a patch. Scoring a different string, dropping one data source, or matching the sharpness of the predictions changes winners about as often or more. A survey-fine-tuned checkpoint that loses under full-string scoring because of a formatting habit at one token wins under its own answer format. We close with six reporting practices.

6. **附录篇幅**：附录约 76 页、100 多张表。ARR 不限制附录长度，但审稿人不一定会看。可以考虑把部分表移到 supplementary material。
7. **Overleaf 编译**：Overleaf 的 TeX Live 版本可能不同，行断点可能有细微变化。正文目前有约 5 行余量，但编译后仍建议确认 Recommendations 结束在第 8 页。
