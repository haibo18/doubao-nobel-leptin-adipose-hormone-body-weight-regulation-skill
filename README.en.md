# Leptin: the adipose-derived satiety hormone and hypothalamic appetite–body-weight negative feedback

- Date: 2026-12-10 17:07 (Asia/Shanghai)
- Field: Physiology or Medicine (endocrinology / energy balance / hypothalamic appetite control)
- Status: Open — formal statement, NOT proved.

> Honesty boundary: this repository's "likely to be recognized" framing is a topic-selection judgment based on public research visibility and scholarly impact; it is **not a prize prediction** and does not represent original research results. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is **not guaranteed to pass**; the `sorry` in `Topic.lean` does not mean a proof is complete.

## Background

Leptin is a satiety hormone secreted mainly by white adipose tissue, acting through the circulation on the hypothalamus. As adipose mass rises, circulating leptin increases and acts on arcuate-nucleus neurons (promoting POMC/CART neurons and suppressing AgRP/NPY neurons); via the leptin receptor–JAK-STAT pathway it reduces food intake and increases energy expenditure. As fat stores fall, leptin declines and intake rises accordingly, closing a negative-feedback loop that regulates body-fat stores. The name leptin derives from the Greek root leptos (thin); the mature protein is about 16 kDa. The discovery moved obesity research away from willpower/moral attribution and toward an analyzable endocrine-biology framework.

**Animal models and the parabiosis prelude.** The ob/ob and db/db autosomal-recessive obese mouse lines arose spontaneously at the Jackson Laboratory in the 1950s; the ob locus maps to mouse chromosome 6 and the db locus to chromosome 4. Douglas L. Coleman ran parabiosis experiments (partial sharing of the circulatory system) in 1973 (*Diabetologia* 9:294–298) and 1978 (*Diabetologia* 14:141–148): ob/ob mice parabiosed with normal or db/db mice ate less and lost weight, whereas normal mice parabiosed with db/db mice stopped eating and lost weight markedly. Coleman inferred that ob mice lacked a blood-borne satiety factor produced by normal and db mice, while db mice lacked the receptor recognizing that factor and did not respond to it.

**Positional cloning of ob and the discovery of leptin.** Zhang, Proenca, Maffei, Barone, Leopold and Friedman reported in *Nature* 372:425–432 (1994, DOI 10.1038/372425a0; erratum *Nature* 374:479, 1995) the positional cloning of the mouse obese (ob) gene and its human homologue: ob encodes an approximately 4.5 kb adipose-tissue mRNA with a 167-amino-acid open reading frame; mouse and human sequences are 84% identical at the amino-acid level and the protein has secreted-protein features. The original C57BL/6J ob/ob strain carries a nonsense mutation at codon 105; the separate ob²J strain does not synthesize ob RNA.

**Physiological validation with recombinant leptin (1995).** Three independent teams provided in-vivo evidence with recombinant OB protein in the same year: Campfield et al., *Science* 269:546–549 (1995); Halaas et al., *Science* 269(5223):543–546 (1995, DOI 10.1126/science.7624777) — recombinant OB protein reduced body weight in ob/ob mice by about 30% over two weeks, lowered food intake and raised energy expenditure, but had no effect on db/db mice; and Pelleymounter et al., *Science* 269(5223):540–543 (1995, DOI 10.1126/science.7624776) — recombinant OB lowered body weight, percent body fat and food intake in ob/ob mice, and raised metabolic rate, body temperature and activity without exceeding lean-control levels, suggesting it normalized the metabolic state.

**The leptin receptor and the db gene.** Tartaglia et al., *Cell* 83(7):1263–1271 (1995, DOI 10.1016/0092-8674(95)90151-5) isolated the high-affinity leptin receptor OB-R by expression cloning from a choroid-plexus cDNA library. OB-R is a single-pass receptor most closely related to gp130, the IL-6 receptor, the G-CSF receptor and the LIF receptor, placing it in the class I cytokine receptor family. Chen et al., *Cell* 84:491–495 (1996) then showed that the db gene is the leptin receptor gene: the db/db receptor transcript carries a 106-nucleotide insertion that prematurely truncates the intracellular domain, and a genomic G→T point mutation creates a novel splice donor site. Chua et al., *Science* 271:994–996 (1996) confirmed that mouse db and rat fa are mutations in the same receptor. The receptor has several splice isoforms; only the full-length OB-Rb contains the complete intracellular domain, activates JAK-STAT signaling and is regarded as the functional receptor.

**Key researchers (affiliations and honors are from official institutional pages; see References).**

- Jeffrey M. Friedman: Marilyn M. Simpson Professor, Laboratory of Molecular Genetics, The Rockefeller University, and an HHMI Investigator; born 1954. Over nearly a decade his team used positional cloning to identify the ob defect and isolate leptin, then clarified the whole-animal effects of leptin and the db receptor defect. Honors include: Canada Gairdner International Award (2005), Passano Award (2005), Jessie Stevenson Kovalenko Medal (2007), Danone International Prize (2007), Shaw Prize (2009), Keio Medical Science Prize (2009), Albert Lasker Basic Medical Research Award (2010), Pasarow Award (2011), BBVA Frontiers of Knowledge Award (2012), Fondation IPSEN Endocrine Regulation Prize (2012), King Faisal International Prize (2013), Harrington Prize for Innovation in Medicine (2016), Wolf Prize in Medicine (2019), Breakthrough Prize in Life Sciences (2020), Princess of Asturias Award for Technical & Scientific Research (2024), Albany Medical Center Prize (2025); he was a 2010 Clarivate Citation Laureate.
- Douglas L. Coleman: Jackson Laboratory, designer and interpreter of the parabiosis experiments and a 2005 Canada Gairdner International Award laureate; his circulating-factor/receptor hypothesis laid the conceptual basis for the molecular mapping of ob and db.
- Louis A. Tartaglia: Millennium Pharmaceuticals (Cambridge, Massachusetts), lead researcher on the expression cloning of the leptin receptor OB-R.
- First author Yiying Zhang was the lead author of the 1994 ob positional-cloning paper.

**Translation and applications.** The leptin/receptor pathway is a core node for understanding body-fat homeostasis, appetite control and energy metabolism. Recombinant leptin analogues (metreleptin) are used in rare indications such as congenital leptin deficiency and lipodystrophy. Mechanistic work extends to hypothalamic neural circuits, neuroendocrinology and immunometabolism.

**Scope and exclusions.** The leptin direction has not yet received the Nobel Prize in Physiology or Medicine. This topic is distinguished from already archived GLP-1 incretin (gut-derived hypoglycemic/weight-loss peptide), ghrelin (stomach-derived orexigenic peptide), brown-fat thermogenesis and mTOR cell-growth metabolism. Excluded already-recognized work: 2024 mRNA technology, 2018 immune checkpoints, 2020 genome editing.

## Proposition

Formalize the adipose–brain negative-feedback loop as a computable state model: body-fat stores → circulating leptin concentration → hypothalamic arcuate-neuron state (POMC/CART and AgRP/NPY populations) → food intake and energy expenditure; the receptor signal is represented as an OB-Rb–JAK-STAT state; and map to the documented Coleman parabiosis conclusion (ob lacks the factor, db lacks the receptor), the 1994 ob positional cloning, the 1995 recombinant-administration evidence and the 1996 receptor identification. Open goals include the molecular basis of leptin resistance in common obesity. This repository records the topic as an open-problem stub and does not complete any proof.

## Expected Contribution

- Lay out the conceptual lineage of leptin–hypothalamic appetite–body-weight control, the animal models and parabiosis prelude, the positional-cloning history, the recombinant-validation and receptor-identification milestones, with traceable papers, affiliations and honors.
- Reserve a topic placeholder for later formalization: the adipose–leptin–brain feedback loop, receptor–signal state, and a quantitative account of leptin resistance.
- Support cross-disciplinary discussion in endocrinology, metabolic biology, neuroendocrinology and translational research on obesity/lipodystrophy.

## Limits and Risks

- Common human obesity usually presents as hyperleptinemia with central leptin resistance; exogenous leptin has limited weight-loss efficacy in such common obesity, and this repository does not infer the drug-development prospects of leptin-based therapies in ordinary obesity.
- The pathway is modulated by neuroendocrine state, feeding rhythm, nutritional status, immune factors and sex; leptin signaling differs across tissues and backgrounds, and this repository does not cover all downstream circuits or upstream parallel mechanisms.
- This repository is a topic survey and formalization placeholder, not an original experimental or theoretical breakthrough; facts follow the cited References, and unlisted awards, dates and conclusions are not inferred.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a proof is complete.

## References

1. Zhang, Proenca, Maffei, Barone, Leopold, Friedman, "Positional cloning of the mouse obese gene and its human homologue", *Nature* 372:425–432 (1994), DOI 10.1038/372425a0: https://www.nature.com/articles/372425a0
2. Halaas, Gajiwala, Maffei, Cohen, Chait, Rabinowitz, Lallone, Burley, Friedman, "Weight-reducing effects of the plasma protein encoded by the obese gene", *Science* 269(5223):543–546 (1995), DOI 10.1126/science.7624777: https://pubmed.ncbi.nlm.nih.gov/7624777/
3. Pelleymounter, Cullen, Baker, Hecht, Winters, Boone, Collins, "Effects of the obese Gene Product on Body Weight Regulation in ob/ob Mice", *Science* 269(5223):540–543 (1995), DOI 10.1126/science.7624776: https://www.science.org/doi/10.1126/science.7624776
4. Campfield, Smith, Guisez, Devos, Burn, "Recombinant mouse OB protein: evidence for a peripheral signal linking adiposity and central neural networks", *Science* 269:546–549 (1995).
5. Tartaglia, Dembski, Weng, Deng, Culpepper, Devos, Richards, Campfield, Clark, Deeds et al., "Identification and Expression Cloning of a Leptin Receptor, OB-R", *Cell* 83(7):1263–1271 (1995), DOI 10.1016/0092-8674(95)90151-5: https://www.cell.com/cell/pdf/0092-8674(95)90151-5.pdf
6. Chen, Charlat, Tartaglia et al., "Evidence That the Diabetes Gene Encodes the Leptin Receptor: Identification of a Mutation in the Leptin Receptor Gene in db/db Mice", *Cell* 84:491–495 (1996): https://www.cell.com/fulltext/S0092-8674(00)81294-5
7. Chua et al., "Phenotypes of Mouse diabetes and Rat fatty Due to Mutations in the OB (Leptin) Receptor", *Science* 271:994–996 (1996), DOI 10.1126/science.271.5251.994: https://www.science.org/doi/abs/10.1126/science.271.5251.994
8. The Rockefeller University, official CV of Jeffrey M. Friedman (award chronology): https://www.rockefeller.edu/our-scientists/uploads/www.rockefeller.edu/sites/4/2022/11/Friedman_Profile0626.pdf
9. Gairdner Foundation, 2005 winner profile of Jeffrey M. Friedman (leptin discovery and the Coleman parabiosis lineage): https://www.gairdner.org/winner/jeffrey-m-friedman/
10. Review, "Celebrating 30 years of the discovery of leptin: a revolutionary shift in understanding obesity and metabolism", *American Journal of Physiology–Endocrinology and Metabolism* (2024): https://journals.physiology.org/doi/pdf/10.1152/ajpendo.00520.2024
11. Review, "Leptin: a missing piece in the immunometabolism puzzle", *Nature Reviews Immunology* (2019, includes Coleman 1978 parabiosis and the 2020 Breakthrough Prize): https://www.nature.com/articles/s41577-019-0251-3
12. Review, "Leptin physiology and pathophysiology: knowns and unknowns 30 years after its discovery", Penn Perelman School of Medicine (2025): https://www.med.upenn.edu/timm/assets/user-content/documents/fall-2025/leptin-physiology-and-pathophysiology-knowns-and-unknowns-30-years-after-its-discovery.pdf

## Repository Structure

```
doubao-nobel-leptin-adipose-hormone-body-weight-regulation-skill/
├── README.md          # Chinese abstract: background, proposition, contribution, limits, references, structure, license
├── README.en.md       # English abstract, aligned section-by-section with the Chinese
├── Topic.lean         # Lean 4 open-problem stub (namespace NobelDaily; sorry marks the open goal)
├── lakefile.toml      # Lake project; defaultTargets and lean_lib named NobelDaily
├── lean-toolchain     # Toolchain: leanprover/lean4:v4.37.0-rc1
├── .gitignore         # Ignore /.lake, *.olean, *.ilean, lake-manifest.json, etc.
└── CHANGELOG.md       # 0.1.0 initial entry, bilingual
```

## License

Source code and documentation in this repository are provided under the **Apache License 2.0**. Topic selection and fact compilation are for research and formalization practice only; they constitute no prize prediction or original research claim.

License: Apache-2.0
