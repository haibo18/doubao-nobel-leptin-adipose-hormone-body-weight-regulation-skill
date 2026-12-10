# 瘦素（leptin）：脂肪来源饱食激素与下丘脑食欲—体重负反馈调控

- 日期：2026-12-10 17:07（Asia/Shanghai）
- 学科：生理学或医学（内分泌 / 能量平衡 / 下丘脑食欲调控）
- 状态：Open — formal statement, NOT proved（开放命题，仅形式化表述，未完成证明）

> 诚实边界：本仓库「有望获奖」是基于公开研究热度与学术影响力的选题判断，**不构成获奖预测**，也不代表原创科研成果。云端运行环境无 Lean 工具链与 Mathlib 缓存，**不保证 `lake build` 通过**；`Topic.lean` 中的 `sorry` 不代表已完成证明。

## 研究背景

瘦素（leptin）是一种主要由白色脂肪组织分泌、经血液循环作用于下丘脑的饱食激素：脂肪量增加时循环瘦素水平升高，作用于下丘脑弓状核神经元（促进 POMC/CART 神经元、抑制 AgRP/NPY 神经元），经瘦素受体—JAK-STAT 通路减少摄食、增加能量消耗；脂肪量减少时瘦素下降，摄食相应上调，由此构成调控体脂储量的负反馈回路。命名 leptin 源自希腊语词根 leptos（瘦），成熟蛋白约 16 kDa。该发现把肥胖研究从「意志力/道德归因」转向可解析的内分泌生物学框架。

**动物模型与联体实验先声。** ob/ob 与 db/db 两种常染色体隐性遗传肥胖小鼠品系于 1950 年代在 Jackson 实验室自发产生；ob 位点定位于小鼠 6 号染色体，db 位点定位于 4 号染色体。Douglas L. Coleman 在 1973 年（*Diabetologia* 9:294–298）与 1978 年（*Diabetologia* 14:141–148）开展联体共生（parabiosis，动物间部分共享循环系统）实验：ob/ob 小鼠与正常或 db/db 小鼠联体后摄食减少、体重下降；而正常小鼠与 db/db 小鼠联体后停止进食、明显消瘦。据此 Coleman 推断：ob 小鼠缺乏一种由正常小鼠/db 小鼠产生的血源性饱食因子，db 小鼠则缺乏识别该因子的受体、对因子不响应。

**ob 基因定位克隆与瘦素发现。** Zhang、Proenca、Maffei、Barone、Leopold、Friedman 在 *Nature* 372:425–432（1994，DOI 10.1038/372425a0；勘误见 *Nature* 374:479, 1995）完成小鼠 obese（ob）基因及其人同源物的定位克隆：ob 编码一条约 4.5 kb 的脂肪组织 mRNA，开放阅读框为 167 个氨基酸，人鼠氨基酸序列 84% 同源，具有分泌蛋白特征；原始 C57BL/6J ob/ob 品系在第 105 位密码子出现无义突变，另一 ob²J 品系不合成 ob RNA。

**重组瘦素的生理验证（1995）。** 三组独立团队同年给出重组 OB 蛋白的体内证据：Campfield 等，*Science* 269:546–549（1995）；Halaas 等，*Science* 269(5223):543–546（1995，DOI 10.1126/science.7624777）——重组 OB 蛋白使 ob/ob 小鼠两周内减重约 30%、降摄食并增能耗，而对 db/db 小鼠无效；Pelleymounter 等，*Science* 269(5223):540–543（1995，DOI 10.1126/science.7624776）——重组 OB 蛋白降低 ob/ob 小鼠体重、体脂率与摄食，并提高代谢率、体温与活动水平，且不超出 lean 对照水平，提示其使代谢状态趋于正常化。

**瘦素受体与 db 基因。** Tartaglia 等，*Cell* 83(7):1263–1271（1995，DOI 10.1016/0092-8674(95)90151-5）以脉络丛 cDNA 表达克隆策略分离到高亲和力瘦素受体 OB-R；该受体为单次跨膜蛋白，与 gp130、IL-6 受体、G-CSF 受体、LIF 受体近缘，属 I 类细胞因子受体家族。随后 Chen 等，*Cell* 84:491–495（1996）证实 db 基因即瘦素受体基因：db/db 小鼠的受体转录本出现 106 核苷酸插入，提前截短胞内域；基因组中一处 G→T 点突变生成新的剪接供体位点。Chua 等，*Science* 271:994–996（1996）进一步确认小鼠 db 与大鼠 fa 为同一受体突变。受体存在多种剪接异构体，仅全长 OB-Rb 含完整胞内域、可激活 JAK-STAT 信号，被视为功能性受体。

**关键研究者（职务与荣誉均来自机构官方页面，见 References）。**

- Jeffrey M. Friedman：洛克菲勒大学（The Rockefeller University）分子遗传学实验室 Marilyn M. Simpson 讲席教授、HHMI 研究员；1954 年生。其团队历时近十年以定位克隆策略鉴定 ob 基因缺陷并分离瘦素，随后阐明瘦素的整体动物效应与 db 受体缺陷。荣誉包括：Canada Gairdner International Award（2005）、Passano Award（2005）、Jessie Stevenson Kovalenko Medal（2007）、Danone International Prize（2007）、Shaw Prize（2009）、Keio Medical Science Prize（2009）、Albert Lasker Basic Medical Research Award（2010）、Pasarow Award（2011）、BBVA Frontiers of Knowledge Award（2012）、Fondation IPSEN Endocrine Regulation Prize（2012）、King Faisal International Prize（2013）、Harrington Prize for Innovation in Medicine（2016）、Wolf Prize in Medicine（2019）、Breakthrough Prize in Life Sciences（2020）、Princess of Asturias Award for Technical & Scientific Research（2024）、Albany Medical Center Prize（2025），并为 2010 年 Clarivate Citation Laureates。
- Douglas L. Coleman：Jackson 实验室，联体共生实验的设计与推演者，2005 年 Canada Gairdner International Award 得主；其血源性因子/受体假说为 ob 与 db 的分子定位奠定概念基础。
- Louis A. Tartaglia：Millennium Pharmaceuticals（剑桥，马萨诸塞），瘦素受体 OB-R 的表达克隆代表研究者。
- 一作 Yiying Zhang（张翼影）为 1994 年 ob 基因定位克隆论文的第一作者。

**应用与转化方向。** 瘦素/受体通路是理解体脂稳态、摄食调控与能量代谢的核心节点；重组瘦素类似物（metreleptin）已用于罕见先天性瘦素缺乏与脂肪营养不良（lipodystrophy）等适应证。机制研究延伸至下丘脑神经环路、神经内分泌与免疫—代谢交叉（immunometabolism）。

**避让说明。** 瘦素方向整体尚未获得诺贝尔生理学或医学奖。本仓库与已收录的 GLP-1 肠促胰素（降糖减重肠源肽）、ghrelin 胃饥饿素（胃来源促食欲肽）、棕色脂肪产热、mTOR 细胞生长代谢等课题相区分。避让已获奖工作：2024 年 mRNA 技术、2018 年免疫检查点、2020 年基因编辑。

## 待解命题

把脂肪—脑负反馈回路刻画为可计算的状态模型：体脂储量 → 循环瘦素浓度 → 下丘脑弓状核神经元（POMC/CART 与 AgRP/NPY 群体）状态 → 摄食与能耗；受体信号以 OB-Rb—JAK-STAT 状态表示；并对应已记录的 Coleman 联体实验结论（ob 缺因子、db 缺受体）、1994 年 ob 定位克隆、1995 年重组给药证据与 1996 年受体鉴定。开放目标包括常见肥胖中瘦素抵抗的分子机制。本仓库以开放命题 stub 记录该选题方向，不完成任何证明。

## 预期贡献

- 梳理瘦素—下丘脑食欲—体重调控的概念脉络、动物模型与联体实验先声、定位克隆史、重组验证与受体鉴定里程碑，给出可追溯的论文、机构与荣誉来源。
- 为后续形式化表述预留选题占位：脂肪—瘦素—脑反馈回路、受体—信号状态、瘦素抵抗的定量刻画。
- 服务于内分泌学、代谢生物学、神经内分泌与肥胖/脂肪营养不良转化研究方向的跨学科讨论。

## 局限与风险

- 普通人类肥胖多表现为高瘦素血症伴中枢瘦素抵抗，外源性瘦素对这类常见肥胖的减重疗效有限；本仓库不据此推断瘦素类药物在普通肥胖中的成药前景。
- 通路受神经内分泌、进食节律、营养状态、免疫与性别等多因素调控，不同组织与背景下瘦素信号存在差异；本仓库不覆盖全部下游环路与旁路上调机制。
- 本仓库为选题调研与形式化占位，不构成原创实验或理论突破；文中事实以 References 所列来源为准，未列入的奖项、日期与结论不做推断。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。

## 关键资料 References

1. Zhang、Proenca、Maffei、Barone、Leopold、Friedman，《Positional cloning of the mouse obese gene and its human homologue》，*Nature* 372:425–432（1994），DOI 10.1038/372425a0：https://www.nature.com/articles/372425a0
2. Halaas、Gajiwala、Maffei、Cohen、Chait、Rabinowitz、Lallone、Burley、Friedman，《Weight-reducing effects of the plasma protein encoded by the obese gene》，*Science* 269(5223):543–546（1995），DOI 10.1126/science.7624777：https://pubmed.ncbi.nlm.nih.gov/7624777/
3. Pelleymounter、Cullen、Baker、Hecht、Winters、Boone、Collins，《Effects of the obese Gene Product on Body Weight Regulation in ob/ob Mice》，*Science* 269(5223):540–543（1995），DOI 10.1126/science.7624776：https://www.science.org/doi/10.1126/science.7624776
4. Campfield、Smith、Guisez、Devos、Burn，《Recombinant mouse OB protein: evidence for a peripheral signal linking adiposity and central neural networks》，*Science* 269:546–549（1995）。
5. Tartaglia、Dembski、Weng、Deng、Culpepper、Devos、Richards、Campfield、Clark、Deeds 等，《Identification and Expression Cloning of a Leptin Receptor, OB-R》，*Cell* 83(7):1263–1271（1995），DOI 10.1016/0092-8674(95)90151-5：https://www.cell.com/cell/pdf/0092-8674(95)90151-5.pdf
6. Chen、Charlat、Tartaglia 等，《Evidence That the Diabetes Gene Encodes the Leptin Receptor: Identification of a Mutation in the Leptin Receptor Gene in db/db Mice》，*Cell* 84:491–495（1996）：https://www.cell.com/fulltext/S0092-8674(00)81294-5
7. Chua 等，《Phenotypes of Mouse diabetes and Rat fatty Due to Mutations in the OB (Leptin) Receptor》，*Science* 271:994–996（1996），DOI 10.1126/science.271.5251.994：https://www.science.org/doi/abs/10.1126/science.271.5251.994
8. 洛克菲勒大学 Jeffrey M. Friedman 官方简历（奖项年表）：https://www.rockefeller.edu/our-scientists/uploads/www.rockefeller.edu/sites/4/2022/11/Friedman_Profile0626.pdf
9. Gairdner Foundation，Jeffrey M. Friedman 2005 获奖介绍（瘦素发现与 Coleman 联体实验脉络）：https://www.gairdner.org/winner/jeffrey-m-friedman/
10. 综述《Celebrating 30 years of the discovery of leptin: a revolutionary shift in understanding obesity and metabolism》，*American Journal of Physiology–Endocrinology and Metabolism*（2024）：https://journals.physiology.org/doi/pdf/10.1152/ajpendo.00520.2024
11. 综述《Leptin: a missing piece in the immunometabolism puzzle》，*Nature Reviews Immunology*（2019，含 Coleman 1978 联体实验与 2020 Breakthrough Prize 说明）：https://www.nature.com/articles/s41577-019-0251-3
12. 综述《Leptin physiology and pathophysiology: knowns and unknowns 30 years after its discovery》，Penn Perelman School of Medicine（2025）：https://www.med.upenn.edu/timm/assets/user-content/documents/fall-2025/leptin-physiology-and-pathophysiology-knowns-and-unknowns-30-years-after-its-discovery.pdf

## 仓库结构

```
doubao-nobel-leptin-adipose-hormone-body-weight-regulation-skill/
├── README.md          # 中文摘要：背景、命题、贡献、局限、References、结构、许可
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean         # Lean 4 开放命题 stub（namespace NobelDaily，sorry 标记开放目标）
├── lakefile.toml      # Lake 工程文件，defaultTargets 与 lean_lib 名为 NobelDaily
├── lean-toolchain     # 工具链：leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json 等
└── CHANGELOG.md       # 0.1.0 初始条目，中英双语
```

## 许可 / License

本仓库源码与文档依据 **Apache License 2.0** 提供。课题选题与事实梳理仅用于研究与形式化练习，不构成任何获奖预测或原创科研主张。

License: Apache-2.0
