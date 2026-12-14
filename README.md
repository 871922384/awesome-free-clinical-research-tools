# Awesome Free Clinical Research Tools

> A curated, bilingual (English / 中文) directory of free, no-login, and local-first tools, open academic infrastructure, and reporting checklists for clinical research, systematic reviews, and meta-analyses.
>
> 精选免费、免登录、本地优先的临床科研与系统评价 / Meta 分析工具、公开学术基础设施及报告核对清单（中英双语）。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Live Free Web Tools Hub / 免费在线工具聚合页**:
- English: [https://global.jikeyan.cn/en/tools/](https://global.jikeyan.cn/en/tools/)
- 中文: [https://jikeyan.cn/](https://jikeyan.cn/)

**In this release / 本次更新**: [MCP v2.3.0: 44 tools + 8 CC-BY-4.0 datasets](#7-mcp-server--machine-readable-agent-catalogs--mcp-server-与机器可读-agent-目录) · [7,500 verified OA medical journals](#6-7500-verified-open-access-medical-journals-directory--7500-本可核验-oa-医学期刊库) · [968-page 8-language biostatistics glossary](#120-term-8-language-biostatistics-glossary-968-pages--120-术语八语种生物统计术语库968-页) · [400 8-language biostatistics decision guides](#4-400-8-language-biostatistics-decision-guides-r--python--spss--400-篇八语种生物统计实操指南) · [Global Research Workbench & free browser tools](#9-submission-planning--research-project-workbenches--投稿排期与科研进度管理) · [63 open-source ecosystem repositories](#73-open-source-repositories-in-this-ecosystem--本生态的-63-个开源仓库) · [618,956-page global shift calendar site](https://jipaiban.junshian.cn/calendars-2027/) · [30,956 MeSH terms](https://global.jikeyan.cn/en/mesh/) · [27,063 OA journals](https://global.jikeyan.cn/en/oa-directory/) · [1,000,000 open-access papers](https://global.jikeyan.cn/en/oa-papers/) · [public REST API](https://global.jikeyan.cn/api/v1/openapi.json)

**Open data surfaces (2026-12-12) / 开放数据入口**: The four live sites now publish **24,697,728 indexable URLs across 4 domains and 8 languages** (**12,658,347** unique canonical URLs), up from 776 URLs at cold start (31,827×). New surfaces are the [30,956-term NLM MeSH database](https://global.jikeyan.cn/en/mesh/), the [27,063-title DOAJ + OpenAlex OA directory](https://global.jikeyan.cn/en/oa-directory/), the [1,000,000-paper open-access library](https://global.jikeyan.cn/en/oa-papers/), the zero-key [OpenAPI description](https://global.jikeyan.cn/api/v1/openapi.json) and the dynamic `.ics` engine at [jipaiban.junshian.cn/en/shift-hub/](https://jipaiban.junshian.cn/en/shift-hub/).

四个线上站点现共 **24,697,728 条 4 域名 8 语种可索引 URL**（唯一规范 URL **12,658,347**），较冷启动 776 URL 扩容 **31,827 倍**；新增 30,956 条 NLM MeSH 检索词、27,063 本 OA 期刊目录、1,000,000 篇开放获取文献、零鉴权 OpenAPI 与动态 `.ics` 引擎入口。

### Official PyPI packages / 官方 PyPI 包（2026-12-12）

Four packages are installable from PyPI without cloning the repositories:

```bash
pip install medical-sample-size-calculator   # 15 clinical sample-size and power formulas
pip install pubmed-doi-open-access-cli       # DOI / PMID / PMCID lookup and lawful OA search
pip install clinical-figures                 # 12 publication-grade SVG figure types
pip install meta-analysis-calculator-cli     # OR / RR / RD / MD / SMD / HR pooling
```

四个官方包均已上线 PyPI：`medical-sample-size-calculator`、`pubmed-doi-open-access-cli`、`clinical-figures`、`meta-analysis-calculator-cli`。

---

## Table of Contents / 目录

1. [Open Academic Infrastructure & Metadata APIs / 公开学术基础设施](#1-open-academic-infrastructure--metadata-apis--公开学术基础设施)
2. [Systematic Review & Meta-Analysis / 系统评价与 Meta 分析](#2-systematic-review--meta-analysis--系统评价与-meta-分析)
3. [Sample Size, Biostatistics & Reporting Guidelines / 样本量、生物统计与报告规范](#3-sample-size-biostatistics--reporting-guidelines--样本量生物统计与报告规范)
4. [400 8-Language Biostatistics Decision Guides (R / Python / SPSS) / 400 篇八语种生物统计实操指南](#4-400-8-language-biostatistics-decision-guides-r--python--spss--400-篇八语种生物统计实操指南)
5. [8-Language Reporting Checklists, AS241 Calculators & SCI Phrasebank / 八语种核对单、AS241 计算器与 SCI 句型库](#5-8-language-reporting-checklists-as241-calculators--sci-phrasebank--八语种核对单as241-计算器与-sci-句型库)
6. [7,500 Verified Open-Access Medical Journals Directory / 7,500 本可核验 OA 医学期刊库](#6-7500-verified-open-access-medical-journals-directory--7500-本可核验-oa-医学期刊库)
7. [MCP Server & Machine-Readable Agent Catalogs / MCP Server 与机器可读 Agent 目录](#7-mcp-server--machine-readable-agent-catalogs--mcp-server-与机器可读-agent-目录)
8. [Open-Access Discovery & Citation Lookup / 开放获取检索与题录修复](#8-open-access-discovery--citation-lookup--开放获取检索与题录修复)
9. [Submission Planning & Research Project Workbenches / 投稿排期与科研进度管理](#9-submission-planning--research-project-workbenches--投稿排期与科研进度管理)
10. [Local-First Literature Reading & Browser Helpers / 本地优先文献阅读与浏览器辅助](#10-local-first-literature-reading--browser-helpers--本地优先文献阅读与浏览器辅助)
11. [Included Checklists & Reference Guides / 仓库内置实用清单](#11-included-checklists--reference-guides--仓库内置实用清单)
12. [Contributing / 贡献指南](#12-contributing--贡献指南)

---

## 1. Open Academic Infrastructure & Metadata APIs / 公开学术基础设施

Core open registries and bibliographic APIs that require no paywall or institutional proxy for metadata discovery and lawful open-access verification.

| Resource | Focus | Access | Link |
| --- | --- | --- | --- |
| **Crossref** | Authoritative DOI registration and bibliographic metadata API / 权威 DOI 注册与题录元数据接口 | Free, open REST API | [crossref.org](https://www.crossref.org/) |
| **Europe PMC** | Biomedical literature index, full-text open-access XML/PDF, and grant links / 生物医学文献与开放获取全文检索 | Free, no login | [europepmc.org](https://europepmc.org/) |
| **OpenAlex** | Open catalog of scholarly papers, authors, institutions, and open-access status / 开放学术图谱与 OA 状态检索 | Free, CC0 metadata | [openalex.org](https://openalex.org/) |
| **Unpaywall** | Legal open-access full-text locator across repositories and publishers / 合法开放获取全文来源定位 | Free API & lookup | [unpaywall.org](https://unpaywall.org/) |
| **DOAJ** | Directory of Open Access Journals with peer-review and license metadata / 开放获取期刊目录与许可信息 | Free, public directory | [doaj.org](https://doaj.org/) |
| **PubMed & NCBI E-utilities** | MEDLINE / biomedical citations and programmatic search API / 生物医学核心题录与检索接口 | Free, public | [pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/) |
| **arXiv / bioRxiv / medRxiv** | Open preprint servers for quantitative biology, medicine, and health sciences / 生命科学与医学预印本平台 | Free, open access | [medrxiv.org](https://www.medrxiv.org/) |
| **ORCID & ROR** | Persistent identifiers for researchers and research organizations / 学者与研究机构持久标识符 | Free, open registries | [orcid.org](https://orcid.org/) / [ror.org](https://ror.org/) |

---

## 2. Systematic Review & Meta-Analysis / 系统评价与 Meta 分析

Tools for screening, flow diagram generation, protocol registration, risk-of-bias assessment, and statistical pooling.

- **[PRISMA 2020 Flow Diagram Builder (EN)](https://global.jikeyan.cn/en/tools/prisma-2020-flow-diagram/)** | **[PRISMA 2020 流程图生成器 (中文)](https://jikeyan.cn/tools/prisma-flow-builder/)** — Free, browser-based, no-login PRISMA 2020 flow diagram generator for systematic reviews and meta-analyses with structured counts and clean export. / 免费免登录的 PRISMA 2020 流程图在线生成工具。
- **[Meta-Analysis Forest Plot Builder (EN)](https://global.jikeyan.cn/en/tools/forest-plot-builder/)** | **[Meta 分析森林图生成器 (中文)](https://jikeyan.cn/tools/forest-plot-builder/)** — Free, no-login, browser-local forest plot builder with inverse-variance fixed-effect and DerSimonian–Laird random-effects summaries, I² / Q heterogeneity indices, log (OR/HR/RR) and linear (MD/SMD) scales, and local SVG / PNG export. For quick checks and teaching; confirm formal systematic reviews with R (`meta`/`metafor`), RevMan, or Stata. / 免费免登录、纯浏览器本地运行的森林图生成器，支持固定/随机效应汇总、I² 与 Q 异质性检验及本地 SVG / PNG 导出（适用于快速核对与教学演示，正式系统评价请以专业统计软件复核）。
- **[Effect-Size & P-Value Converter Suite (EN)](https://global.jikeyan.cn/en/tools/effect-size-converter/)** | **[Two-Sample Mendelian Randomization Workbench (EN)](https://global.jikeyan.cn/en/tools/mendelian-randomization/)** — browser-local effect-size conversion (OR / RR / NNT ↔ Hedges' *g*, p ↔ z) and a two-sample MR workbench with IVW, MR-Egger intercept pleiotropy, weighted median and Cochran's *Q*; both keep imported tables on the device, and the MR page is a teaching and analysis-planning aid, not a causal or clinical conclusion. / 浏览器本地效应量换算与双样本孟德尔随机化工作台，导入数据不出本地，结果仅用于教学与分析规划。
- **[Bayesian Hierarchical Meta-Analysis Workbench (EN)](https://global.jikeyan.cn/en/tools/bayesian-meta-analysis/)** | **[Causal Mediation & Sensitivity Analysis Workbench (EN)](https://global.jikeyan.cn/en/tools/mediation-analysis/)** — browser-local Bayesian random-effects meta-analysis (Turner / Half-Normal / Half-Cauchy priors, exact posterior intervals, Savage–Dickey Bayes factor, shrinkage) and an ACME / ADE mediation decomposition with Sobel / Aroian / Goodman tests and Imai–Keele–Yamamoto sensitivity analysis; imported tables stay on the device, and both pages are teaching and analysis-planning aids. / 浏览器本地贝叶斯层次 Meta 分析与因果中介 / 敏感性分析工作台，导入数据不出本地，仅用于教学与分析规划。
- **[Longitudinal Mixed-Effects (LMM) Workbench (EN)](https://global.jikeyan.cn/en/tools/mixed-effects-lmm/)** | **[Network Meta-Analysis League Table & SUCRA Workbench (EN)](https://global.jikeyan.cn/en/tools/nma-league-table/)** — browser-local repeated-measures analysis with REML / ML random-intercept or random-slope linear mixed models, variance components, ICC, marginal and conditional R², group × time interaction and journal-ready trajectories, plus frequentist network meta-analysis with Moore–Penrose Laplacian estimation, REML / DerSimonian–Laird heterogeneity, a complete league table, P-scores and SUCRA, `Q` total / within / between decomposition and a connectivity check; both export vector SVG and 600 DPI PNG, keep imported tables on the device and are teaching and analysis-planning aids. / 浏览器本地纵向混合效应模型（REML / ML 随机截距或斜率、方差分量、ICC、边际与条件 R²、组 × 时间交互）与频率学派网状 Meta（Moore–Penrose Laplacian、REML / DerSimonian–Laird 异质性、联赛表、P 分数与 SUCRA、Q 分解与连通性检查），导出矢量 SVG 与 600 DPI PNG，导入数据不出本地，仅用于教学与分析规划。
- **[Propensity Score & IPTW Love-Plot Workbench (EN)](https://global.jikeyan.cn/en/tools/propensity-score-iptw/)** | **[Multiple Imputation & Rubin's Rules Pooler (EN)](https://global.jikeyan.cn/en/tools/rubin-rules-mice/)** — browser-local propensity-score estimation with ATE / ATT / overlap weights and stabilized, trimmed IPTW, Kish effective sample size, pre/post absolute standardized mean differences and variance ratios, a weighted treatment effect with robust standard errors, and Love-plot plus propensity-mirror SVGs at 600 DPI with methods text, CSV and JSON, plus a Rubin's Rules pooler for `M ≥ 2` imputations with within- and between-imputation variance, Barnard–Rubin degrees of freedom, FMI, RVI, relative efficiency, a pooled 95% CI on difference or log-ratio scales, and forest plus variance-decomposition SVGs; imported tables stay on the device, and both pages are teaching and analysis-planning aids. / 浏览器本地的倾向性评分与 IPTW 平衡工作台（ATE / ATT / 重叠权重、稳定化与截尾权重、Kish 有效样本量、加权前后 ASMD 与方差比、Love 图与倾向性镜像直方图）与多重插补 Rubin 规则合并器（组内 / 组间方差、Barnard–Rubin 自由度、FMI、RVI、相对效率、合并 95% CI 与森林 / 方差分解图），导入数据不出本地，仅用于教学与分析规划。
- **[Trial Sequential Analysis & Alpha-Spending Plotter (EN)](https://global.jikeyan.cn/en/tools/trial-sequential-analysis/)** | **[Diagnostic Test Accuracy (DTA) SROC Workbench (EN)](https://global.jikeyan.cn/en/tools/diagnostic-dta-sroc/)** — browser-local trial sequential analysis with required information size for binary and continuous outcomes, diversity `D²` inflation, Lan–DeMets O'Brien–Fleming / Pocock / Haybittle–Peto / Kim–DeMets alpha spending, a beta-spending futility wedge and cumulative fixed / random-effects Z curves, plus a Reitsma bivariate DTA meta-analysis with pooled sensitivity and specificity, PLR / NLR / DOR, SROC with AUC and pAUC, confidence and prediction regions and Deeks' funnel asymmetry test; both export journal-ready figures at 600 DPI with CSV / JSON, keep imported tables on the device and are teaching and analysis-planning aids. / 浏览器本地试验序贯分析（RIS、`D²`、α 消耗与无效边界、累积 Z 曲线）与 DTA 双变量 Meta 分析（合并敏感度 / 特异度、SROC / AUC / pAUC、Deeks 检验），导出 600 DPI 期刊图与 CSV / JSON，数据不出本地，仅用于教学与分析规划。
- **[PRISMA Statement](https://www.prisma-statement.org/)** — Official PRISMA 2020 checklist, explanation and elaboration documents, and flow diagram templates. / PRISMA 2020 官方指南与模板。
- **[PROSPERO](https://www.crd.york.ac.uk/prospero/)** — International prospective register of systematic reviews. / 系统评价国际前瞻性注册平台。
- **[RoB 2 & ROBINS-I](https://www.riskofbias.info/)** — Cochrane risk-of-bias tools for randomized trials (RoB 2) and non-randomized studies of interventions (ROBINS-I). / 随机与非随机研究偏倚风险评估工具。
- **[R `meta` & `metafor`](https://www.metafor-project.org/)** — Open-source R packages for fixed/random-effects models, forest plots, funnel plots, and meta-regression. / 开源 Meta 分析与森林图 R 包。
- **[ASReview LAB](https://asreview.nl/)** — Local-first open-source active-learning software for title/abstract screening. / 本地优先开源文献初筛工具。

---

## 3. Sample Size, Biostatistics & Reporting Guidelines / 样本量、生物统计与报告规范

- **[Clinical Sample Size Calculator (EN)](https://global.jikeyan.cn/en/tools/sample-size-calculator/)** | **[临床研究样本量估算器 (中文)](https://jikeyan.cn/tools/sample-size-estimator/)** — Free, no-login browser calculator for common clinical study designs (two-group means, proportions, survival/event rates, and attrition adjustment). / 免费免登录的临床研究样本量在线估算器。
- **[ROC Curve & AUC Calculator (EN)](https://global.jikeyan.cn/en/tools/roc-auc-calculator/)** | **[ROC 曲线与 AUC 计算器 (中文)](https://jikeyan.cn/tools/roc-auc-calculator/)** — Free, no-login, browser-local ROC curve plotter with trapezoidal AUC, Hanley–McNeil approximate 95% CI, Youden-index cutoff, and local SVG / PNG export. For quick checks and teaching; confirm formal analyses with R, SAS, SPSS, or Stata. / 免费免登录、浏览器本地运行的 ROC 曲线绘制与 AUC 计算器，支持梯形法 AUC、Hanley–McNeil 近似 95% CI 与约登指数最佳截断值（适用于快速核对与教学演示，正式论文请以专业统计软件复核）。
- **[Kaplan–Meier Survival Curve Estimator (EN)](https://global.jikeyan.cn/en/tools/kaplan-meier-estimator/)** | **[Kaplan–Meier 生存曲线绘图器 (中文)](https://jikeyan.cn/tools/kaplan-meier-estimator/)** — Free, no-login, browser-local product-limit survival curve plotter with censoring ticks (`+`), median survival, number-at-risk table, approximate Log-rank reference test, and local SVG / PNG export. For quick checks and teaching; confirm formal papers with R (`survival`/`survminer`), SAS, SPSS, or Stata. / 免费免登录、浏览器本地运行的乘积极限法生存曲线工具，支持删失标记、中位生存期、风险人数表与 Log-rank 参考检验（适用于快速核对与教学演示，正式论文请以专业统计软件复核）。
- **[NNT / NNH & ARR Calculator (EN)](https://global.jikeyan.cn/en/tools/nnt-arr-calculator/)** | **[NNT / ARR 循证疗效与图标矩阵计算器 (中文)](https://jikeyan.cn/tools/nnt-arr-calculator/)** — Free, no-login, browser-local evidence-based medicine calculator for ARR, RRR, NNT/NNH with 95% CI and 100-person icon array visualization from 2×2 counts or event rates. For literature reading and teaching only; not for clinical decision-making. / 免费免登录、浏览器本地运行的循证医学指标计算器，由四格表或事件率计算 ARR、RRR、NNT/NNH 及 95% CI 并生成 100 人图标矩阵（适用于文献速读与教学演示，不替代临床决策）。
- **[G\*Power](https://www.psychologie.hhu.de/arbeitsgruppen/allgemeine-psychologie-und-arbeitspsychologie/gpower)** — Free desktop power analysis software for t-tests, F-tests, chi-square, and exact tests. / 免费跨平台统计功效与样本量桌面软件。
- **[EQUATOR Network](https://www.equator-network.org/)** — Central library of health research reporting guidelines: CONSORT (RCTs), STROBE (observational), PRISMA (systematic reviews), STARD (diagnostic accuracy), TRIPOD+AI (prediction models), and CARE (case reports). / 国际临床研究报告规范总目录。
- **[ClinicalTrials.gov](https://clinicaltrials.gov/) / [ChiCTR](https://www.chictr.org.cn/)** — Public clinical trial registries for protocol registration and outcome verification. / 临床试验公开注册平台。
- **[R `pwr` & `epiR`](https://cran.r-project.org/)** — Reproducible command-line statistical power and epidemiology calculations in R. / 可复现的 R 语言样本量与流行病学计算包。
- **[`medical-sample-size-calculator`](https://github.com/871922384/medical-sample-size-calculator)** — Open-source, zero-dependency Python package and CLI covering 15 classic clinical sample-size and power formulas, with an R reference implementation. / 开源零依赖 Python 包与 CLI，覆盖 15 个经典临床样本量与效能公式，附 R 对照实现。
- **[Alcovra SAS V5 .xpt & CDISC Dataset-JSON Viewer](https://www.alcovra.com/tools/dataset-inspector)** — Free, no-login, 100% client-side zero-upload browser viewer for decoding binary SAS V5 `.xpt` (including IBM S/360 floats) and CDISC Dataset-JSON v1.0/v1.1 files locally without uploading trial data. / 免费免登录、100% 浏览器本地零上传的 SAS V5 `.xpt` 与 CDISC Dataset-JSON 查看器。
- **[SAS V5 .xpt FDA Compliance Linter](https://www.alcovra.com/tools/xpt-compliance-linter)** — Free, no-login, 100% client-side zero-upload browser validator checking FDA Study Data Technical Conformance Guide limits (8-byte names, 40-byte labels, 200-byte character values) on `.xpt` and Dataset-JSON files. / 免费免登录、100% 浏览器本地零上传的 FDA `.xpt` 与 Dataset-JSON 合规校验工具。

### Biostatistics Method Selection & Reporting Guides (36 EN + 36 中文) / 生物统计方法选型与报告规范库

- **Hub / 聚合目录**: **[Biostatistics Method Selection Library (EN, 36 Guides)](https://global.jikeyan.cn/en/stats/)** | **[生物统计方法选型库 (中文, 36 篇)](https://jikeyan.cn/stats/)**

| English Guide (`global.jikeyan.cn/en/stats/`) | 中文指南 (`jikeyan.cn/stats/`) |
| --- | --- |
| [Independent-samples t-test](https://global.jikeyan.cn/en/stats/independent-t-test/) | [两独立样本 t 检验](https://jikeyan.cn/stats/independent-t-test/) |
| [Paired-samples t-test](https://global.jikeyan.cn/en/stats/paired-t-test/) | [配对样本 t 检验](https://jikeyan.cn/stats/paired-t-test/) |
| [Mann–Whitney U test](https://global.jikeyan.cn/en/stats/mann-whitney-u-test/) | [Mann–Whitney U 检验](https://jikeyan.cn/stats/mann-whitney-u-test/) |
| [Wilcoxon signed-rank test](https://global.jikeyan.cn/en/stats/wilcoxon-signed-rank/) | [Wilcoxon 符号秩检验](https://jikeyan.cn/stats/wilcoxon-signed-rank/) |
| [One-way ANOVA](https://global.jikeyan.cn/en/stats/one-way-anova/) | [单因素 ANOVA](https://jikeyan.cn/stats/one-way-anova/) |
| [Kruskal–Wallis H test](https://global.jikeyan.cn/en/stats/kruskal-wallis-test/) | [Kruskal–Wallis H 检验](https://jikeyan.cn/stats/kruskal-wallis-test/) |
| [Chi-square test](https://global.jikeyan.cn/en/stats/chi-square-test/) | [卡方检验](https://jikeyan.cn/stats/chi-square-test/) |
| [Fisher exact test](https://global.jikeyan.cn/en/stats/fisher-exact-test/) | [Fisher 精确检验](https://jikeyan.cn/stats/fisher-exact-test/) |
| [McNemar test](https://global.jikeyan.cn/en/stats/mcnemar-test/) | [McNemar 检验](https://jikeyan.cn/stats/mcnemar-test/) |
| [Pearson correlation](https://global.jikeyan.cn/en/stats/pearson-correlation/) | [Pearson 相关](https://jikeyan.cn/stats/pearson-correlation/) |
| [Spearman rank correlation](https://global.jikeyan.cn/en/stats/spearman-correlation/) | [Spearman 秩相关](https://jikeyan.cn/stats/spearman-correlation/) |
| [Multiple linear regression](https://global.jikeyan.cn/en/stats/linear-regression/) | [多元线性回归](https://jikeyan.cn/stats/linear-regression/) |
| [Binary logistic regression](https://global.jikeyan.cn/en/stats/logistic-regression/) | [二元 Logistic 回归](https://jikeyan.cn/stats/logistic-regression/) |
| [Cox regression](https://global.jikeyan.cn/en/stats/cox-regression/) | [Cox 回归](https://jikeyan.cn/stats/cox-regression/) |
| [Propensity score matching (PSM)](https://global.jikeyan.cn/en/stats/propensity-score-matching/) | [倾向性评分匹配（PSM）](https://jikeyan.cn/stats/propensity-score-matching/) |
| [Subgroup and interaction analysis](https://global.jikeyan.cn/en/stats/subgroup-interaction-analysis/) | [亚组分析与交互检验](https://jikeyan.cn/stats/subgroup-interaction-analysis/) |
| [Repeated-measures ANOVA](https://global.jikeyan.cn/en/stats/repeated-measures-anova/) | [重复测量 ANOVA](https://jikeyan.cn/stats/repeated-measures-anova/) |
| [Linear mixed-effects models](https://global.jikeyan.cn/en/stats/mixed-effects-model/) | [线性混合效应模型](https://jikeyan.cn/stats/mixed-effects-model/) |
| [ROC and AUC interpretation](https://global.jikeyan.cn/en/stats/roc-auc-interpretation/) | [ROC 与 AUC 解读](https://jikeyan.cn/stats/roc-auc-interpretation/) |
| [Kaplan–Meier curves and log-rank](https://global.jikeyan.cn/en/stats/kaplan-meier-logrank/) | [Kaplan–Meier 曲线与 Log-rank](https://jikeyan.cn/stats/kaplan-meier-logrank/) |
| [Competing-risks analysis](https://global.jikeyan.cn/en/stats/competing-risks-analysis/) | [竞争风险分析](https://jikeyan.cn/stats/competing-risks-analysis/) |
| [Bland–Altman agreement analysis](https://global.jikeyan.cn/en/stats/bland-altman-agreement/) | [Bland–Altman 一致性分析](https://jikeyan.cn/stats/bland-altman-agreement/) |
| [Cohen’s kappa and ICC](https://global.jikeyan.cn/en/stats/cohens-kappa-icc/) | [Kappa 与 ICC 一致性](https://jikeyan.cn/stats/cohens-kappa-icc/) |
| [Cronbach’s alpha reliability](https://global.jikeyan.cn/en/stats/cronbachs-alpha-reliability/) | [Cronbach α 信度](https://jikeyan.cn/stats/cronbachs-alpha-reliability/) |
| [Meta-analysis: fixed vs. random effects](https://global.jikeyan.cn/en/stats/meta-fixed-vs-random-effects/) | [Meta 固定效应 vs 随机效应](https://jikeyan.cn/stats/meta-fixed-vs-random-effects/) |
| [Meta-analysis: I², τ² and Egger test](https://global.jikeyan.cn/en/stats/meta-heterogeneity-i2-eggertest/) | [Meta 异质性 I²、τ² 与漏斗图](https://jikeyan.cn/stats/meta-heterogeneity-i2-eggertest/) |
| [NNT and ARR clinical significance](https://global.jikeyan.cn/en/stats/nnt-arr-clinical-significance/) | [NNT 与 ARR 临床获益](https://jikeyan.cn/stats/nnt-arr-clinical-significance/) |
| [Superiority vs. non-inferiority sample size](https://global.jikeyan.cn/en/stats/sample-size-superiority-noninferiority/) | [优效与非劣效样本量设计](https://jikeyan.cn/stats/sample-size-superiority-noninferiority/) |
| [CONSORT checklist (RCTs)](https://global.jikeyan.cn/en/stats/consort-rct-reporting/) | [CONSORT 清单（RCT）](https://jikeyan.cn/stats/consort-rct-reporting/) |
| [STROBE checklist (Observational)](https://global.jikeyan.cn/en/stats/strobe-observational-reporting/) | [STROBE 清单（观察性研究）](https://jikeyan.cn/stats/strobe-observational-reporting/) |
| [PRISMA 2020 (Systematic reviews)](https://global.jikeyan.cn/en/stats/prisma-2020-systematic-review/) | [PRISMA 2020 清单（系统评价）](https://jikeyan.cn/stats/prisma-2020-systematic-review/) |
| [TRIPOD (Prediction models)](https://global.jikeyan.cn/en/stats/tripod-prediction-model/) | [TRIPOD 清单（预测模型）](https://jikeyan.cn/stats/tripod-prediction-model/) |
| [STARD (Diagnostic accuracy)](https://global.jikeyan.cn/en/stats/stard-diagnostic-accuracy/) | [STARD 清单（诊断试验）](https://jikeyan.cn/stats/stard-diagnostic-accuracy/) |
| [CARE checklist (Case reports)](https://global.jikeyan.cn/en/stats/care-case-report-guideline/) | [CARE 清单（病例报告）](https://jikeyan.cn/stats/care-case-report-guideline/) |
| [SPIRIT checklist (Clinical protocols)](https://global.jikeyan.cn/en/stats/spirit-clinical-protocol/) | [SPIRIT 清单（临床方案）](https://jikeyan.cn/stats/spirit-clinical-protocol/) |
| [GRADE (Evidence certainty)](https://global.jikeyan.cn/en/stats/grade-evidence-certainty/) | [GRADE 证据确定性评价](https://jikeyan.cn/stats/grade-evidence-certainty/) |

---

## 4. 400 8-Language Biostatistics Decision Guides (R / Python / SPSS) / 400 篇八语种生物统计实操指南

The method-selection library in §3 answers *which* test to run. This companion library answers *how* to run it: 50 decision guides, each published in 8 languages (EN / 中文 / 日本語 / Español / Deutsch / 한국어 / Français / Português), for **400 indexable pages** covering assumption checks, the actual R / Python / SPSS code, the table or figure to produce, and the sentence to write in the manuscript.

Section §3 的方法选型库回答「该用哪种检验」，本实操库回答「具体怎么做」：50 个决策指南 × 8 语种 = **400 个可索引页面**，每篇包含前提条件核对、R / Python / SPSS 可复制代码、应输出的表或图，以及可直接写进论文的结果句。

| Hub | Language | Scope |
| --- | --- | --- |
| [Biostatistics decision guides (中文)](https://jikeyan.cn/biostatistics/) | 中文 | 50 篇统计实操页：t 检验 / 方差分析 / 卡方 / 回归 / 生存分析 / 诊断准确性 / Meta 分析 |
| [Biostatistics decision guides (EN)](https://jikeyan.cn/en/biostatistics/) | English | 50 English walkthroughs with the same structure, code blocks and reporting sentences |

- **Same 50 decisions across 8 locales**: every guide has a stable URL per language, so a team can cite the Chinese version internally and the English version in a manuscript without re-deriving the method.
- **Three toolchains, one page**: each guide carries R (`stats`, `survival`, `metafor`, `pROC`, `lme4`), Python (`scipy.stats`, `statsmodels`, `lifelines`), and SPSS menu paths, so readers are not forced onto one stack.
- **Assumption checks first**: normality, homoscedasticity, independence, proportional hazards and sample-size adequacy are stated as explicit preconditions rather than footnotes.
- **Reporting sentences included**: each guide closes with a draft results sentence and the matching EQUATOR item, so the output can be pasted into a manuscript and then verified.

> Scope: teaching and analysis-planning content only. Guides show standard statistical procedure; they are not a diagnostic or clinical decision instrument, and every number must be re-run on the reader's own data.

---

## 5. 8-Language Reporting Checklists, AS241 Calculators & SCI Phrasebank / 八语种核对单、AS241 计算器与 SCI 句型库

Four machine- and human-readable reference families, all free and no-login, aligned with the EQUATOR guidelines listed in §3:

| Family | Pages | What It Gives You | Link |
| --- | --- | --- | --- |
| **Clinical reporting checklists** | 8 languages | CONSORT (RCT), STROBE (observational), PRISMA 2020 (systematic review), TRIPOD (prediction model), CARE (case report), STARD (diagnostic accuracy) — item-by-item with the section each item belongs to | [jikeyan.cn/checklists/](https://jikeyan.cn/checklists/) |
| **AS241 sample-size calculators** | 8 languages | Browser-side sample-size and power calculation built on the AS241 normal-quantile algorithm: means, proportions, non-inferiority margins, survival events, attrition adjustment | [jikeyan.cn/calculators/](https://jikeyan.cn/calculators/) |
| **SCI phrasebank** | 8 languages | Reusable academic phrasing for methods, results, discussion and limitation paragraphs, each phrase tagged by function (compare, hedge, attribute, transition) | [jikeyan.cn/phrases/](https://jikeyan.cn/phrases/) |
| **Biostatistics glossary** | 8 languages | 120 clinical-research and biostatistics terms, each with a short definition, a worked usage note and cross-links to the method pages above | [jikeyan.cn/glossary/](https://jikeyan.cn/glossary/) · [English](https://global.jikeyan.cn/en/glossary/) |
| **Repository checklists (§11)** | EN / 中文 | The three Markdown checklists bundled in this repo, ready to drop into a protocol folder | [checklists/](checklists/) |

- **One vocabulary, eight languages**: checklist item IDs, calculator input labels and phrasebank function tags stay identical across locales, which makes the set usable for multi-country author teams and for machine translation QA.
- **Calculators are reproducible, not magic**: results expose the formula, the inputs and the AS241 quantile used, so a reviewer can re-derive the number in R with `pwr` or `TrialSize`.
- **Phrasebank is descriptive, not generative**: it supplies wording patterns for a claim you have already established, with no fabricated citations, no invented p-values and no journal-specific promises.
- **Reuse the checklist source**: [`clinical-biostatistics-and-reporting-checklists`](https://github.com/871922384/clinical-biostatistics-and-reporting-checklists) publishes the same 6 standards as 204 bilingual Markdown items, plus 49 statistical rules, 120 terms, 128 SCI sentence patterns and 8 protocol blueprints. / 同一批 6 套规范以 204 条双语 Markdown 条目开源，并附 49 条统计规则、120 条术语、128 条 SCI 句型与 8 份方案蓝图。

### 120-Term 8-Language Biostatistics Glossary (968 pages) / 120 术语八语种生物统计术语库（968 页）

**120 biostatistics glossary terms × 8 languages = 960 entity pages + 8 index pages = 968 pages**, added in the same release as the 7,500-journal directory. Each term page gives a one-paragraph definition written for clinical researchers, the assumptions or common misreadings that matter in practice, the related method page, and the source note. The glossary is also shipped as a CC-BY-4.0 dataset and exposed through the `lookup_clinical_glossary` MCP tool.

| Entry Point | Language | Coverage |
| --- | --- | --- |
| [jikeyan.cn/glossary/](https://jikeyan.cn/glossary/) | 中文 | 120 个临床研究与生物统计术语 + 8 个索引页 |
| [global.jikeyan.cn/en/glossary/](https://global.jikeyan.cn/en/glossary/) | English | The same 120 terms in English, with the same cross-links |

- **One term, one stable URL per language**: cite the Chinese page in an internal protocol and the English page in a manuscript without re-deriving the definition.
- **Definitions, not scores**: the glossary explains concepts such as confounding, censoring, non-inferiority margin and multiplicity; it publishes no journal metric and no diagnostic conclusion.
- **Machine-readable**: the same 120 entries are in `clinical-research-glossary-120.json` (CC-BY-4.0) and in the MCP server, so a page and an agent answer cannot drift apart.

---

## 6. 7,500 Verified Open-Access Medical Journals Directory / 7,500 本可核验 OA 医学期刊库

A directory of **7,500 medical and health journals** cross-checked against **DOAJ** (peer-review status, license, APC transparency) and **OpenAlex** (ISSN mapping, subject classification, open-access status). Every entry is built from those two open sources and states which source each field came from.

| Entry Point | Language | Coverage |
| --- | --- | --- |
| [jikeyan.cn/journals/](https://jikeyan.cn/journals/) | 中文 | 7,500 本期刊实体页 + 41 个医学学科聚合页 + 期刊索引 |
| [global.jikeyan.cn/en/journals/](https://global.jikeyan.cn/en/journals/) | English | The same 7,500 entities in English, with subject aggregates and index pages |

- **Entity pages, not listicles**: each journal has its own stable URL with ISSN, publisher, license route (Gold / Green / Diamond / Hybrid), subject classification and the DOAJ or OpenAlex record it was derived from.
- **41 medical subject aggregates**: cardiology, oncology, paediatrics, nursing, public health, dentistry, psychiatry and the rest, each aggregating the journals classified into that subject.
- **Source transparency over scores**: the directory deliberately **does not display impact factor, quartile or other citation-metric snapshots**. It tells you whether a journal is genuinely open access and under which license, which is the question that actually blocks a submission.
- **Built for lawful reuse**: fields are CC0-derived metadata, so the pages can be quoted, re-indexed and cited by other tools.
- **Reuse the dataset directly**: [`open-biomedical-oa-journals`](https://github.com/871922384/open-biomedical-oa-journals) ships the same 7,500 records as CSV/JSONL with Python and R examples, including the 1,582 no-APC, 3,505 with-APC and 2,413 undisclosed split. / 同一批 7,500 条记录以 CSV/JSONL 开源，附 Python 与 R 示例，并保留 1,582 / 3,505 / 2,413 的 APC 分层。

---

## 7. MCP Server & Machine-Readable Agent Catalogs / MCP Server 与机器可读 Agent 目录

Everything above is also exposed to AI agents as tools and JSON catalogs, so an assistant can answer "which test, what sample size, which checklist, is this journal open access" without scraping HTML.

### 7.1 Open-source MCP server (MIT)

[**`jikeyan-research-mcp` v2.3.0**](https://github.com/871922384/jikeyan-research-mcp/releases/tag/v2.3.0) — MIT-licensed, no API key, no account, no telemetry, **44 tools and 8 CC-BY-4.0 datasets**, 249/249 tests. Optional Academic BYOK lifts throughput from local environment variables without adding a required key, and an explicit-opt-in hosted tool API pilot quotes before any spend and needs a user-supplied key. One-line start:

```bash
npx -y github:871922384/jikeyan-research-mcp
```

| Tool | What It Returns |
| --- | --- |
| `recommend_clinical_stat` | Candidate statistical methods for a described design, with assumptions and reporting guideline |
| `calculate_sample_size` | Sample size / power for means, proportions, non-inferiority, survival and attrition-adjusted designs |
| `search_sci_phrasebank` | Reusable academic phrasing by function and section |
| `reporting_checklist` | CONSORT / STROBE / PRISMA / TRIPOD / CARE / STARD items for a given study type |
| `lookup_doi_pmid` | Bibliographic metadata repair from DOI, PMID or ISSN |
| `search_open_access` | Lawful open-access locations via Europe PMC, OpenAlex, Unpaywall, DOAJ and preprint servers — never a paywall bypass |
| `generate_submission_timeline` | Backward-planned submission, revision and resubmission milestones |
| `generate_shift_cycle` | RFC 5545 `.ics` shift-cycle calendars (shared with the shift-template repository below) |
| `search_oa_medical_journals` | Offline search over the 7,500 verified open-access biomedical journals, 41 subject aggregates |
| `get_2027_holiday_shift_calendar` | 12-country 2027 public-holiday × shift-overlap calendars and download links |
| `lookup_clinical_glossary` | Look up any of the 120 clinical-research and biostatistics glossary terms in 8 languages |
| `design_clinical_study_protocol` | Eight study-protocol blueprints (design, outcomes, sample-size inputs, ethics and reporting checkpoints) |
| `generate_clinical_table1` | Publication-ready Table 1 baseline summaries with SMD, missingness and Markdown / LaTeX booktabs output |
| `evaluate_covariate_balance_psm` | Propensity-score balance diagnostics: per-covariate SMD, variance ratios, Kish ESS and weighted pre/post comparison |
| `run_clinical_regression` | Publication-grade Table 2: OLS with VIF, logistic and Zou 2004 modified Poisson with HC0/HC1, crude vs adjusted estimates and a vector forest plot |
| `run_meta_analysis` | OR / RR / RD / MD / SMD / HR pooling with fixed-effect, Mantel-Haenszel and DerSimonian-Laird random effects, Q / I² / τ² and forest/funnel data |
| `evaluate_diagnostic_accuracy` | 2×2 accuracy with Clopper-Pearson / Wilson intervals, DeLong paired ROC, decision curve analysis and Brier calibration |
| `generate_rct_randomization` | Simple, variable permuted-block, stratified and Pocock–Simon minimization allocation with SHA-256 audit manifests and CONSORT text |
| `calculate_survival_km_logrank` | Kaplan-Meier with Greenwood log-log intervals, the log-rank family, Cox with Harrell's C-index and RMST / ΔRMST |
| `evaluate_agreement_reliability` | Cohen / weighted / Fleiss κ, Gwet AC1, six ICC forms, Lin's CCC, Bland–Altman with LoA intervals and Cronbach α |
| `grade_evidence_sof` | GRADE certainty rating and Summary of Findings: OR / RR / HR to absolute risk per 1,000, Altman NNT, OIS, five downgrade and three upgrade domains with footnotes |
| `pool_multiple_imputation_rubin` | Clinical missing-data audit, Rubin's Rules pooling with Barnard–Rubin degrees of freedom, FMI and tipping-point sensitivity analysis |
| `adjust_multiple_testing_fdr` | Seven FWER/FDR corrections, Storey q-values and Lan-DeMets O'Brien-Fleming / Pocock / HSD group-sequential boundaries |
| `analyze_competing_risks_cif` | Aalen-Johansen cumulative incidence per cause, Aalen influence-function SEs, log-log CIs, the Gray (1988) K-sample test, and the naive `1 − KM` over-estimate at landmarks |
| `run_network_meta_analysis` | Rücker (2012) graph-theoretical NMA for two- and multi-arm trials: pseudoinverse down-weighting, common-effect and generalised DL random effects, all-pairs league table, P-scores and node-splitting |
| `build_pubmed_clinical_query` | Balanced PubMed / Europe PMC / OpenAlex search strings for 10 study designs, with broad/narrow presets, PICO composition and a PRISMA-S record |
| `generate_prisma_2020_flow` | PRISMA 2020 flow diagram with four conservation identities, SVG output and a 27-item bilingual checklist |
| `evaluate_model_calibration` | Prediction-model validation: calibration-in-the-large and slope, Brier score, ICI / E50 / E90, Hosmer-Lemeshow, DeLong AUC, DCA and NRI / IDI |
| `calculate_cluster_rct_icc` | Cluster-randomised trial ICC, design effect, intra-cluster correlation and cluster-adjusted power / sample size |
| `run_interrupted_time_series` | Segmented interrupted time series with Durbin-Watson / Ljung-Box diagnostics, Newey-West HAC, AR(1) GLS and controlled ITS |
| `run_nonparametric_clinical_test` | Mann-Whitney U, signed-rank, Kruskal-Wallis, Friedman and exact categorical tests with Hodges-Lehmann intervals and effect sizes |
| `search_multi_source_literature` | One query across five public registries at once, with per-source counts and deduplicated records |
| `read_oa_paper_fulltext_slice` | Page / section slices of lawful open-access full text from public sources, with source and licence shown |
| `explore_citation_graph` | Forward and backward citation neighbourhoods from the OpenAlex graph for one DOI / PMID |
| `verify_and_auto_cite` | Verify each reference against live registries and return journal-ready citations in the requested style |
| `search_clinical_trials_gov` | ClinicalTrials.gov v2 study search by condition, intervention, phase and status |
| `get_academic_byok_status` | Report whether optional Academic BYOK keys are present in the local environment, with per-provider throughput notes |

The server ships **8 CC-BY-4.0 datasets** that can be downloaded and reused without the server: 128 bilingual SCI phrases, 49 biostatistics decision rules, 204 checklist items across 6 reporting guidelines, 21 shift-cycle templates, 7,500 OA journal records across 41 subjects, 141 public holidays for 12 countries, 120 glossary terms, and 8 study-protocol blueprints.

### 7.2 Public agent discovery endpoints

| Endpoint | 中文站 | 英文镜像 |
| --- | --- | --- |
| Full-text corpus for LLMs | [jikeyan.cn/llms-full.txt](https://jikeyan.cn/llms-full.txt) | [global.jikeyan.cn/llms-full.txt](https://global.jikeyan.cn/llms-full.txt) |
| Agent manifest | [/.well-known/agent.json](https://jikeyan.cn/.well-known/agent.json) | [/.well-known/agent.json](https://global.jikeyan.cn/.well-known/agent.json) |
| MCP descriptor | [/.well-known/mcp.json](https://jikeyan.cn/.well-known/mcp.json) | — |
| OpenAPI description | [/.well-known/openapi.json](https://jikeyan.cn/.well-known/openapi.json) | — |
| Checklist catalog | [/api/catalog/checklists.json](https://jikeyan.cn/api/catalog/checklists.json) | — |
| Biostatistics catalog | [/api/catalog/biostatistics.json](https://jikeyan.cn/api/catalog/biostatistics.json) | — |
| Phrasebank catalog | [/api/catalog/phrasebank.json](https://jikeyan.cn/api/catalog/phrasebank.json) | — |
| OA journal catalog | [/api/catalog/oa-journals.json](https://jikeyan.cn/api/catalog/oa-journals.json) | — |

- **Why this matters for a literature workflow**: an agent can resolve "is there an OA version of this DOI" or "which checklist applies to a diagnostic accuracy study" as a typed tool call, with a citable source, instead of paraphrasing a search result.
- **No auth, no rate-limit key, no vendor lock-in**: the catalogs are static JSON and the MCP server runs locally over stdio.
- **Same facts as the human pages**: tool output is generated from the same datasets that back §3–§6, so an agent answer and the corresponding page cannot drift apart.

### 7.3 Open-source repositories in this ecosystem / 本生态的 63 个开源仓库

All repositories are public, free to use without an account, and state their own scope. The four live sites now publish **24,697,728 indexable URLs across 4 domains and 8 languages** (12,658,347 unique canonical URLs); the shift site alone is **618,956 pages** across 40 countries, 21 shift cycles and 2026–2029, including 609,758 SSR shift URLs, 2027 monthly printable calendars, 1,128 single-holiday duty-matrix pages, 1,536 career × pattern pages (24 careers × 8 patterns × 8 languages) and 210 pairwise shift-pattern comparisons in 8 languages.

以下仓库全部公开、免账号，并各自写明适用范围。四个线上站点合计 **24,697,728 条 4 域名 8 语种可索引 URL**（唯一规范 URL 12,658,347）；倒班站单独 **618,956 页**，覆盖 40 国、21 套班制与 2026–2029，含 609,758 条 SSR 排班 URL、2027 逐月可打印日历、1,128 个单节假日值班矩阵页、1,536 页 24 职业 × 8 适配班制页与 210 对 × 8 语种班制两两对比矩阵。

| Repository | Version | What it provides |
| --- | --- | --- |
| [`jikeyan-research-mcp`](https://github.com/871922384/jikeyan-research-mcp) | `v2.3.0` | 44 no-auth MCP tools and 8 CC-BY-4.0 datasets, including multi-source literature search, open-access full-text slicing, the OpenAlex citation graph, reference verification and ClinicalTrials.gov v2; optional Academic BYOK and an explicit-opt-in hosted tool API pilot that quotes first; 249/249 tests; `npx -y github:871922384/jikeyan-research-mcp` |
| [`jikeyan-agent-skills`](https://github.com/871922384/jikeyan-agent-skills) | `v1.7.0` | 26 cross-platform agent skills, including meta-analysis, network meta-analysis, diagnostic accuracy, survival analysis, competing risks, prediction-model calibration, longitudinal LMM, dose-response, AFT, ITS/DiD, nonparametric exact tests, Table 1, Table 2 regression, RCT randomization, agreement/reliability, GRADE, Rubin's Rules and multiple testing; 33/33 tests + 1 live, 75 HTTP-200 endpoints; `npx skills add 871922384/jikeyan-agent-skills` |
| [`open-biomedical-oa-journals`](https://github.com/871922384/open-biomedical-oa-journals) | `v1.0.0` | 7,500 DOAJ + OpenAlex biomedical OA journals, 41 subjects, Python and R examples |
| [`clinical-research-figure-templates`](https://github.com/871922384/clinical-research-figure-templates) | `v1.0.0` | 12 publication-grade figure types: zero-dependency Python SVG CLI plus 12 R and 12 Python templates, synthetic data only |
| [`medical-sample-size-calculator`](https://github.com/871922384/medical-sample-size-calculator) | `v1.0.0` | 15 clinical sample-size and power formulas; zero-dependency Python package, CLI and R reference |
| [`clinical-biostatistics-and-reporting-checklists`](https://github.com/871922384/clinical-biostatistics-and-reporting-checklists) | `v1.0.0` | 6 reporting standards, 204 bilingual checklist items, 49 statistical rules, 120 terms, 128 SCI sentence patterns, 8 protocol blueprints |
| [`pubmed-doi-open-access-cli`](https://github.com/871922384/pubmed-doi-open-access-cli) | `v1.0.0` | Zero-dependency DOI / PMID / PMCID lookup, BibTeX and RIS export, lawful OA search |
| [`global-shift-calendars-2027-ics`](https://github.com/871922384/global-shift-calendars-2027-ics) | `v1.0.0` | 273 RFC 5545 2027 `.ics` calendars: 12 countries × 21 patterns plus 21 generic calendars, 24 careers |
| [`shift-work-ics-mcp`](https://github.com/871922384/shift-work-ics-mcp) | `v1.0.0` | Zero-auth, zero-dependency MCP server with 10 shift tools: 13 patterns, day-by-day schedules, RFC 5545 `.ics`, 2026–2027 holiday checks across nine countries, night-shift sleep plans, Dinic leave allocation and SHA-256 duty draws; 147/147 tests |
| [`meta-analysis-calculator-cli`](https://github.com/871922384/meta-analysis-calculator-cli) | `v1.0.0` | `meta-calc`: OR/RR/RD/MD/Hedges' g/HR pooling, Q/I²/τ², Egger, forest and funnel SVG; R `metafor` alignment to 10 decimals |
| [`diagnostic-test-accuracy-cli`](https://github.com/871922384/diagnostic-test-accuracy-cli) | `v1.0.0` | `dta-calc`: 2×2 accuracy, Clopper-Pearson/Wilson CIs, DeLong 1988 paired ROC, Vickers DCA, Brier calibration; R `pROC` alignment to 12 decimals |
| [`survival-analysis-km-logrank-cli`](https://github.com/871922384/survival-analysis-km-logrank-cli) | `v1.0.0` | `surv-calc`: Kaplan-Meier, log-rank family, Cox with Harrell's C-index, RMST/ΔRMST; R `survival` alignment |
| [`propensity-score-matching-cli`](https://github.com/871922384/propensity-score-matching-cli) | `v1.0.0` | `psm-calc`: propensity-score matching and IPTW, SMD / variance-ratio balance, Love plots and PS mirror plots; R `glm` alignment to 1e-14 / 1e-15; 32/32 tests |
| [`clinical-propensity-score-matching-cli`](https://github.com/871922384/clinical-propensity-score-matching-cli) | `v1.0.0` | `clinical-psm`: propensity-score matching with calipers and replacement, IPTW / ATT / stabilized / overlap weights, SMD and variance-ratio balance, Love and PS-mirror SVGs and matched-outcome estimates; R 4.6.1 `glm` parity within 1e-8; 399/399 tests |
| [`clinical-table1-baseline-cli`](https://github.com/871922384/clinical-table1-baseline-cli) | `v1.0.0` | `table1-calc`: clinical Table 1 baselines with SMD, missingness and six publication-grade exports; 58-item R 4.6.1 reconciliation; 51/51 tests |
| [`clinical-regression-models-cli`](https://github.com/871922384/clinical-regression-models-cli) | `v1.0.0` | `reg-table2`: OLS with VIF, logistic and Zou 2004 modified Poisson with HC0/HC1, crude vs adjusted Table 2 and vector forest plot; 277-item R 4.6.1 reconciliation; 64/64 tests |
| [`clinical-trial-randomization-cli`](https://github.com/871922384/clinical-trial-randomization-cli) | `v1.0.0` | `rct-rand`: simple, variable permuted-block, stratified and Pocock–Simon minimization allocation with SHA-256 audit manifests and CONSORT text; 32/32 tests |
| [`clinical-agreement-reliability-cli`](https://github.com/871922384/clinical-agreement-reliability-cli) | `v1.0.0` | `agree-calc`: Cohen / weighted / Fleiss κ, Gwet AC1, six ICC forms, Lin's CCC, Bland–Altman with LoA intervals and Cronbach α; 115-item R 4.6.1 reconciliation; 55/55 tests |
| [`clinical-evidence-grading-grade-cli`](https://github.com/871922384/clinical-evidence-grading-grade-cli) | `v1.0.0` | `grade-sof`: GRADE certainty and Summary of Findings, OR / RR / HR to absolute risk per 1,000, Altman NNT, OIS, five downgrade and three upgrade domains; 34/34 tests, R 4.6.1 bit-identical Δ=0.0 |
| [`missing-data-rubins-rules-cli`](https://github.com/871922384/missing-data-rubins-rules-cli) | `v1.0.0` | Missing-data audit, Rubin's Rules with Barnard–Rubin degrees of freedom, FMI and tipping-point sensitivity heatmaps; 40/40 tests, R 4.6.1 maximum relative difference 6.2e-14 |
| [`clinical-multiple-testing-fdr-cli`](https://github.com/871922384/clinical-multiple-testing-fdr-cli) | `v1.0.0` | Seven FWER/FDR methods, Storey q-values and Lan-DeMets O'Brien-Fleming / Pocock / HSD group-sequential boundaries; 59/59 tests, bit-identical to R `p.adjust` and checked against `mvtnorm` |
| [`clinical-missing-data-imputation-cli`](https://github.com/871922384/clinical-missing-data-imputation-cli) | `v1.0.0` | `clinical-mice`: MICE / PMM multiple imputation with chained equations, missingness diagnostics and Rubin's Rules pooling with Barnard–Rubin degrees of freedom; 77-item R 4.6.1 `mice` reconciliation, maximum relative difference 1.20e-14; 447/447 tests |
| [`clinical-competing-risks-cif-cli`](https://github.com/871922384/clinical-competing-risks-cif-cli) | `v1.0.0` | `cif-calc`: Aalen-Johansen CIF with Aalen influence-function SEs and log-log CIs, Gray (1988) test, cause-specific Cox and Fine-Gray IPCW subdistribution hazards, number-at-risk SVG; R 4.6.1 `cmprsk` / `survival` parity, 6/6 CI jobs green; 488/488 tests |
| [`clinical-competing-risks-cli`](https://github.com/871922384/clinical-competing-risks-cli) | `v1.0.0` | `clinical-competing-risks`: Aalen–Johansen cumulative incidence for K ≥ 2 causes with Aalen delta-method variance and log-log / linear CIs, Gray (1988) K-sample test with `(1−F)^ρ` weights, Fine–Gray subdistribution hazard regression (robust SE, Wald CI) and naive `1−KM` comparison, plus a self-contained SVG report; NumPy-only; R 4.6.1 `cmprsk 2.2-12` parity under 1e-15; 400 tests (358 pure Python + 42 R parity) |
| [`clinical-diagnostic-meta-cli`](https://github.com/871922384/clinical-diagnostic-meta-cli) | `v1.0.0` | `clinical-dta`: Diagnostic Test Accuracy (DTA) bivariate meta-analysis with the Reitsma (2005) random-effects model on `(logit sens, logit spec)`, ML / REML fits, bivariate prediction region, SROC / AUC and Deeks' funnel-plot asymmetry test; spot-checked against R 4.6.1 `metafor::rma.mv(..., struct = "UN")` to at least eight decimal places; 462/462 tests |
| [`clinical-trial-sequential-analysis-cli`](https://github.com/871922384/clinical-trial-sequential-analysis-cli) | `v1.0.0` | `clinical-tsa`: Trial Sequential Analysis with Required Information Size (RIS) and `D²` diversity inflation for binary and continuous outcomes, Lan–DeMets O'Brien–Fleming / Pocock / Kim–DeMets alpha-spending and futility boundaries, and a cumulative Z-curve SVG; base-R 4.6.1 cross-verification with maximum absolute difference ≤ 3e-9 on the boundary computations; 390/390 tests |
| [`clinical-mendelian-randomization-cli`](https://github.com/871922384/clinical-mendelian-randomization-cli) | `v1.0.0` | `clinical-mr`: two-sample Mendelian randomization from GWAS summary statistics with allele harmonisation, per-SNP and mean *F* / *R²*, IVW fixed and random effects, MR-Egger with intercept pleiotropy test and *I²<sub>GX</sub>*, weighted / simple median and weighted mode, Cochran's *Q*, leave-one-out, single-SNP and MR-Steiger directionality and scatter / forest / funnel SVGs; parity with an independent R 4.6.1 implementation to 7.1e-15; 358/358 tests, 96% coverage |
| [`clinical-bayesian-meta-cli`](https://github.com/871922384/clinical-bayesian-meta-cli) | `v1.0.0` | `clinical-bayes-meta`: Bayesian hierarchical random-effects meta-analysis with exact 2D Gauss–Legendre quadrature, Normal–Normal study-level model, Turner / Half-Normal / Half-Cauchy priors, exact posterior mixture intervals, a Savage–Dickey `BF10` for heterogeneity and study-level shrinkage, with JSON / CSV / Markdown / SVG output and `--r-code`; parity with an independent R 4.6.1 implementation across 329 checks to about 1e-12; 822 pytest checks across Python 3.10–3.12 |
| [`clinical-causal-mediation-cli`](https://github.com/871922384/clinical-causal-mediation-cli) | `v1.0.0` | `clinical-mediation`: causal mediation analysis and Imai sensitivity analysis for a continuous mediator and outcome, with natural indirect (ACME) and direct (ADE) effects, total effect and proportion mediated, Sobel / delta-method / seeded Monte-Carlo / nonparametric bootstrap inference, an Imai residual-correlation sensitivity curve over `rho ∈ [-0.9, 0.9]` with exact zero crossing `rho*`, zero-dependency SVG path diagrams and sensitivity curves, and `analyze` / `sensitivity` / `plot` / `validate` / `demo` commands with `--json` / `--csv` / `--md` / `--svg`; 17-check base-R 4.6.1 parity to 1.1e-14; 489 pytest tests across Python 3.10–3.12 |
| [`clinical-ipd-reconstruction-cli`](https://github.com/871922384/clinical-ipd-reconstruction-cli) | `v1.0.0` | `clinical-ipd`: Guyot (2012) individual-patient-data reconstruction from digitized Kaplan–Meier curves with number-at-risk intervals and an optional total-events constraint, downstream Kaplan–Meier re-estimation, Cox proportional hazards with hazard ratio and 95% CI, log-rank / Wilcoxon / Tarone–Ware tests, RMST difference and overlay / risk-table SVGs; R 4.6.1 `survival 3.8.6` cross-verification to 7.3e-14; 278 pytest tests across Python 3.10–3.12 |
| [`clinical-calibration-nomogram-cli`](https://github.com/871922384/clinical-calibration-nomogram-cli) | `v1.0.0` | `clinical-calibration`: prediction-model calibration and clinical utility with CITL and calibration slope, O/E ratio, Brier and scaled Brier / IPA, weighted-LOESS ICI / E50 / E90, Hosmer–Lemeshow, DeLong AUC and Harrell C-index, and decision curve analysis over thresholds 0.01–0.99, plus LOESS calibration-curve and DCA SVGs and `evaluate` / `dca` / `compare` / `plot` / `validate` / `demo` commands (`--json` / `--csv` / `--md`); base-R 4.6.1 `glm` / `pchisq` parity to 8.5e-12; 361 pytest tests across Python 3.10–3.12 |
| [`clinical-landmark-immortal-cli`](https://github.com/871922384/clinical-landmark-immortal-cli) | `v1.0.0` | Landmark and immortal-time survival analysis: naive KM / Cox versus landmark analysis, Simon–Makuch and Mantel–Byar adjusted survival, counting-process time-dependent Cox and an immortal person-time ledger, with risk-table SVGs; R 4.6.1 `survival 3.8.6` parity under 1e-11 (ledger to 1e-15); 497 pytest tests (424 pure Python + 73 R parity) |
| [`clinical-bland-altman-ccc-cli`](https://github.com/871922384/clinical-bland-altman-ccc-cli) | `v1.0.0` | Bland–Altman bias and 95% limits of agreement with exact t-based CIs, proportional-bias regression, Lin's CCC (ρc, r, Cb) with a Fisher z CI, and Passing–Bablok plus Deming regression, with a two-panel SVG; R 4.6.1 parity ≤ 1e-15; 597 pytest tests (515 pure Python + 82 R parity) |
| [`clinical-roc-dca-auc-cli`](https://github.com/871922384/clinical-roc-dca-auc-cli) | `v1.0.0` | Empirical ROC with trapezoidal AUC, exact DeLong variance and CIs, paired and unpaired DeLong tests, Youden / Closest-TopLeft / cost-weighted cutoffs, continuous and categorical NRI and IDI, and decision curve analysis with net benefit and net reduction; 614 pytest tests (355 pure Python + 259 R 4.6.1 `pROC` / `dcurves` / `Hmisc::improveProb` parity, maximum absolute difference 3.3e-13) |
| [`clinical-network-meta-analysis-cli`](https://github.com/871922384/clinical-network-meta-analysis-cli) | `v1.0.0` | Rücker (2012) graph-theoretical NMA, multi-arm pseudoinverse down-weighting, league table, P-scores and node-splitting; R `netmeta 3.9.0` maximum absolute difference 1.07e-14; 413/413 tests |
| [`clinical-meta-regression-cli`](https://github.com/871922384/clinical-meta-regression-cli) | `v1.0.0` | `clinical-metareg`: study-level meta-regression with continuous or categorical moderators, fixed-effect / DerSimonian–Laird / REML fits, Knapp–Hartung coefficient and omnibus tests, residual `Q_E` / `I²_res`, `R²` and `Q_M`, a deterministic permutation test, influence diagnostics, bubble-plot SVG and a PRISMA methods paragraph; R 4.6.1 `metafor 5.2.1` 126-check reconciliation, maximum absolute difference 1.26e-10; 343/343 tests |
| [`jikeyan-open-api-sdk`](https://github.com/871922384/jikeyan-open-api-sdk) | `v1.4.0` | Zero-dependency Python and Node/TypeScript SDK plus CLI for the public REST API: 10 endpoints, eight-language MeSH × design links for all 10 designs, OA journal checklist / submission-kit and shift comparison links, hosted manuscript-review tools; 132 Python + 78 Node tests |
| [`clinical-study-protocol-generator-cli`](https://github.com/871922384/clinical-study-protocol-generator-cli) | `v1.1.0` | `clinical-protocol`: scaffolds all 10 study designs in Chinese or English and Markdown / JSON / LaTeX, with CONSORT / SPIRIT / PRISMA / STROBE / STARD / TRIPOD / CARE checklist maps; 60/60 tests |
| [`pubmed-mesh-clinical-queries-cli`](https://github.com/871922384/pubmed-mesh-clinical-queries-cli) | `v1.0.0` | `pubmed-query`: balanced PubMed / Europe PMC / OpenAlex searches for 10 designs, broad/narrow presets, PICO composition, static validation and a PRISMA-S record; 103/103 tests |
| [`medical-systematic-review-prisma-cli`](https://github.com/871922384/medical-systematic-review-prisma-cli) | `v1.0.0` | `prisma-review`: PRISMA 2020 SVG flow diagram with four conservation identities, RIS / BibTeX / CSV three-level de-duplication, Cochrane RoB 2 traffic-light and summary plots; 141/141 tests |
| [`clinical-biostatistics-r-templates`](https://github.com/871922384/clinical-biostatistics-r-templates) | `v1.0.0` | 16 independent R 4.x clinical-biostatistics scripts with synthetic datasets, a base-R verification suite and Quarto/Markdown templates; 71/71 tests |
| [`clinical-research-latex-templates`](https://github.com/871922384/clinical-research-latex-templates) | `v1.0.0` | Eight journal-neutral LaTeX templates (RCT/CONSORT, STROBE, PRISMA 2020, STARD, TRIPOD, CARE, SPIRIT, cover letter + response), all compiling with `pdflatex`; 43/43 tests |
| [`clinical-epidemiology-calculators-cli`](https://github.com/871922384/clinical-epidemiology-calculators-cli) | `v1.0.0` | `clinical-epi`: stratified Mantel-Haenszel OR/RR, CMH and Breslow-Day, direct ASR / indirect SMR, person-time incidence, PAF, McNemar and R0; R 4.6.1 parity to 9.9e-14; 136/136 tests |
| [`clinical-pharmacokinetics-nca-cli`](https://github.com/871922384/clinical-pharmacokinetics-nca-cli) | `v1.0.0` | `clinical-pk`: non-compartmental analysis, bioequivalence TOST 90% CI, one-compartment IV bolus / oral Bateman models and a dual-panel linear + semi-log SVG; 189/189 tests |
| [`clinical-prediction-model-calibration-cli`](https://github.com/871922384/clinical-prediction-model-calibration-cli) | `v1.0.0` | `clinical-predcal`: calibration-in-the-large and slope, Brier score, ICI / E50 / E90, Hosmer-Lemeshow, DeLong AUC, DCA and continuous / categorical NRI / IDI; 313/313 tests |
| [`clinical-longitudinal-lmm-cli`](https://github.com/871922384/clinical-longitudinal-lmm-cli) | `v1.0.0` | `clinical-lmm`: REML/ML linear mixed models, ICC and design effect, repeated-measures ANOVA with GG/HF epsilon, cluster-trial power and an SVG trajectory plot; 295/295 tests |
| [`clinical-dose-response-curves-cli`](https://github.com/871922384/clinical-dose-response-curves-cli) | `v1.0.0` | `clinical-dr`: 4PL/5PL Hill curves, quantal probit/logit ED50, Michaelis-Menten kinetics and Bliss/HSA/Loewe synergy with semi-log and heatmap SVG; 251/251 tests |
| [`clinical-parametric-survival-aft-cli`](https://github.com/871922384/clinical-parametric-survival-aft-cli) | `v1.0.0` | `clinical-aft`: Weibull / exponential / log-normal / log-logistic / Gompertz MLE, AFT regression, AIC/AICc/BIC, landmark survival and RMST; 409/409 tests |
| [`clinical-quasi-experimental-its-did-cli`](https://github.com/871922384/clinical-quasi-experimental-its-did-cli) | `v1.0.0` | `clinical-its-did`: segmented ITS with Durbin-Watson / Ljung-Box diagnostics, Newey-West HAC, AR(1) GLS, controlled ITS and TWFE difference-in-differences; 312/312 tests |
| [`clinical-nonparametric-exact-tests-cli`](https://github.com/871922384/clinical-nonparametric-exact-tests-cli) | `v1.0.0` | `clinical-nonparam`: Mann-Whitney, signed-rank, Kruskal-Wallis, Friedman, exact categorical tests and Hodges-Lehmann intervals; R 4.6.1 parity to 2.7e-14; 361/361 tests |
| [`clinical-bayesian-trial-design-cli`](https://github.com/871922384/clinical-bayesian-trial-design-cli) | `v1.0.0` | `clinical-bayes-trial`: Beta-Binomial posterior with HPD intervals, PPoS, Simon two-stage designs, BOIN and O'Hagan assurance; R 4.6.1 parity to Simon 3.6e-14 / BOIN 1.0e-15; 297/297 tests |
| [`clinical-subgroup-interaction-forest-cli`](https://github.com/871922384/clinical-subgroup-interaction-forest-cli) | `v1.0.0` | `clinical-subgroup`: 2×2 subgroup effects with inverse-variance / Mantel-Haenszel / DerSimonian-Laird pooling, Cochran Q / Breslow-Day / Gail-Simon interaction tests, Bonferroni / Holm / BH adjusted p-values, arm × subgroup regression and deterministic forest-plot SVG; R 4.6.1 parity to 8.97e-13; 619/619 tests |
| [`clinical-causal-mediation-analysis-cli`](https://github.com/871922384/clinical-causal-mediation-analysis-cli) | `v1.0.0` | `clinical-mediation`: Imai–Keele–Tingley ACME/ADE decomposition, Sobel / Aroian / Goodman tests, exposure-mediator interaction, Monte-Carlo inference, IKY sensitivity analysis and SVG output; R 4.6.1 parity within 9.1e-14; 352/352 tests |
| [`jikeyan-scholar-workbench`](https://github.com/871922384/jikeyan-scholar-workbench) | `v1.0.0` | Local-first, zero-auth research workbench: multi-registry search, lawful open-access full-text reading, citation graph, reference verification and a local SQLite project store behind a no-CDN web desk; wheel + sdist; 295/295 offline tests |
| [`dsh-jikeyan-scholar`](https://github.com/871922384/dsh-jikeyan-scholar) | `v1.0.0` | DeepSeek Harness native Cordis bundle plugin: 12 zero-auth tools for multi-source search, open-access full-text slicing, citation graph, citation verification, ClinicalTrials.gov v2, MeSH / OA journal catalogs and biostatistics; zero runtime dependencies; 79/79 tests |
| [`jikeyan-plugin-codex`](https://github.com/871922384/jikeyan-plugin-codex) | `v1.0.0` | Multi-harness plugin for OpenAI Codex, Claude Code, OpenClaw, Cursor, Windsurf, VS Code / Cline and A2A runtimes: 8 workflow skills over the 44-tool MCP server and one dry-run installer per harness; 13/13 tests |
| [`dify-plugin-jikeyan-scholar`](https://github.com/871922384/dify-plugin-jikeyan-scholar) | `v1.0.0` | Dify / Coze / Custom GPT plugin as a `.difypkg` plus OpenAPI 3.1 spec: 8 tools for multi-source search, legal open-access full text, citation graph, reference styles, ClinicalTrials.gov v2, sample size and meta-analysis; 181/181 tests |
| [`jikeyan-ide-extensions`](https://github.com/871922384/jikeyan-ide-extensions) | `v1.0.0` | Extension and installer pack for VS Code, Open VSX, ByteDance Trae, Tencent WorkBuddy / CodeBuddy, Coder, Cursor, Windsurf, Cline, Roo, Kiro and Zed: brings the workbench and the 44-tool MCP server into each editor; 23/23 tests; release also ships `jikeyan-scholar-1.0.0.vsix` |
| [`jikeyan-scholar-extension`](https://github.com/871922384/jikeyan-scholar-extension) | `v1.0.0` | Manifest V3 companion for Chrome, Edge, Brave, Arc and Firefox: one click captures DOI metadata into the workbench, looks up lawful open-access full text and copies a formatted citation; only `activeTab` + `storage`, revoked when the popup closes; `addons-linter` 0 errors / 0 warnings; 46/46 tests |
| [`awesome-free-clinical-research-tools`](https://github.com/871922384/awesome-free-clinical-research-tools) | — | This directory: free clinical research tools, OA journals, glossary, guides, checklists and MCP surface |
| [`awesome-shift-work-schedules-and-ics-templates`](https://github.com/871922384/awesome-shift-work-schedules-and-ics-templates) | — | Global shift `.csv` / `.ics` templates, the 618,956-page calendar site, country indexes, career guides and 1,536 career × pattern pages |
| [`clinical-research-and-shift-templates`](https://github.com/871922384/clinical-research-and-shift-templates) | — | Downloadable research project, submission and shift-rotation templates, cross-linked with both Awesome indexes |
| [`871922384`](https://github.com/871922384/871922384) | — | GitHub Profile hub: all 63 public repositories in one page, one-line install commands, the four live sites and the compliance boundary |

---

## 8. Open-Access Discovery & Citation Lookup / 开放获取检索与题录修复

- **[Open-Access Paper Finder (EN)](https://global.jikeyan.cn/en/tools/open-access-paper-finder/)** | **[开放获取文献检索 (中文)](https://jikeyan.cn/tools/oa-finder/)** — Free, no-login lookup for lawful open-access PDFs across public sources (such as Europe PMC, OpenAlex, Unpaywall, DOAJ, and preprint servers) with source and license transparency. Does not bypass publisher paywalls. / 免费免登录的合法开放获取文献检索工具，明确标注来源与许可，不绕过出版方访问控制。
- **[DOI / PMID Citation Generator & Lookup (EN)](https://global.jikeyan.cn/en/tools/doi-citation-generator/)** | **[DOI / PMID 题录查询与修复 (中文)](https://jikeyan.cn/tools/doi-pmid-lookup/)** — Free, browser-based metadata lookup and citation formatting from DOI, PMID, or ISSN without creating an account. / 免费免登录的 DOI / PMID 题录补全与引用格式生成工具。
- **[JabRef](https://www.jabref.org/)** — Open-source, local-first BibTeX / BibLaTeX reference manager. / 开源本地优先 BibTeX 文献管理器。
- **[Citation Style Language (CSL)](https://citationstyles.org/)** — Open XML specification and repository of thousands of journal citation styles (Vancouver, AMA, APA, Nature, etc.). / 开源期刊引用格式标准与样式库。
- **[`pubmed-doi-open-access-cli`](https://github.com/871922384/pubmed-doi-open-access-cli)** — Open-source, zero-dependency command-line tool for DOI / PMID / PMCID cross-lookup, BibTeX and RIS export, and lawful OA search across Crossref, Europe PMC, OpenAlex and DOAJ. / 开源零依赖命令行工具，支持 DOI / PMID / PMCID 互查、BibTeX / RIS 导出与合法 OA 检索。

---

## 9. Submission Planning & Research Project Workbenches / 投稿排期与科研进度管理

- **[Submission Timeline Planner (中文)](https://jikeyan.cn/tools/submission-timeline/)** — Free web tool to map manuscript preparation, ethics/registration checkpoints, submission, revision, and follow-up milestones. / 免费论文投稿时间线排期工具。
- **[极科研 (Jikeyan)](https://jikeyan.cn/jikeyan/)** — Local-first clinical research project progress workbench (iOS / Android / Web) for managing projects, milestones, waiting items, submissions, and timelines.
  - Usable without sign-in; personal notes remain on device (SQLite on native, local JSON on web).
  - **Explicit Scope Boundary**: Not a patient-level CRF and not a medical device; does not collect patient names, admission numbers, diagnoses, or follow-up text. No official in-app paid chat, no subscription, and no payment. Users may optionally connect their own automation agent via an API key.
  - 中文说明：本地优先的临床科研项目进度工作台，免登录可用，个人笔记留在设备本机；明确**不是患者级 CRF**，不收集患者隐私或病例数据；无官方应用内付费聊天与订阅付费。
- **[OSF (Open Science Framework)](https://osf.io/)** — Free, open platform for pre-registration, study materials, and reproducible analysis files. / 开源开放科学预注册与材料托管平台。

### Free browser workbenches & calculators / 免费浏览器工作台与计算器

These 55 free browser tools run entirely in the browser: no account, no upload to a server, and results stay on the local machine. Every live site also carries a floating Feedback entry wired to a live SMTP notification pipeline, so a tool issue reaches the maintainer without an account. / 全部在浏览器本地运行，不上传服务器；每个线上站点都有接入实时 SMTP 通知管道的浮动反馈入口，无需账号即可反馈。

- **[Global Research Workbench (EN)](https://global.jikeyan.cn/en/workbench/)** — Local-first research desk with optional Academic / LLM dual-BYOK: multi-source search, lawful open-access reading, citation graph, reference verification and a local project store. / 本地优先在线科研工作台，支持学术 / LLM 双 BYOK。
- **[Screening Workbench (EN)](https://global.jikeyan.cn/en/tools/screening-workbench/)** — Title/abstract and full-text screening desk as a lightweight browser-local alternative to cloud review platforms; records never leave the browser. / 浏览器本地文献筛选工作台，记录不出本地。
- **[CONSORT 2025 / STROBE Flow Builder (EN)](https://global.jikeyan.cn/en/tools/consort-flow-builder/)** — Participant-flow diagram builder with structured counts and clean export. / CONSORT 2025 / STROBE participants 流程图生成器。
- **[Table 1 Generator (EN)](https://global.jikeyan.cn/en/tools/table1-generator/)** — Browser-local baseline table with SMD and missingness. / 浏览器本地基线表生成器。
- **[RoB 2 Traffic Light (EN)](https://global.jikeyan.cn/en/tools/rob2-traffic-light/)** — Cochrane RoB 2 domain judgements rendered as a traffic-light plot. / Cochrane RoB 2 红绿灯图生成器。
- **[Dose–Response / IC50 Fitter (EN)](https://global.jikeyan.cn/en/tools/dose-response-ic50/)** — 4PL/5PL and probit/logit curve fitting with EC/IC and ED50 intervals. / 剂量反应与 IC50 曲线拟合器。
- **[Bland–Altman Agreement (EN)](https://global.jikeyan.cn/en/tools/bland-altman-agreement/)** — Agreement plot with limits of agreement and their confidence intervals. / Bland–Altman 一致性分析工具。
- **[Sample Size Pro (EN)](https://global.jikeyan.cn/en/tools/sample-size-pro/)** — Browser-local multi-design sample-size and power planning with the same formulas as the CLI tools. / 浏览器本地多设计样本量与效能计算。
- **[Calibration Nomogram (EN)](https://global.jikeyan.cn/en/tools/calibration-nomogram/)** — Prediction-model calibration nomogram rendered in the browser, no upload. / 预测模型校准列线图，数据不出本地。
- **[Landmark Survival & Immortal-Time Bias Workbench (EN)](https://global.jikeyan.cn/en/tools/landmark-survival/)** — browser-local comparison of naive, landmark, Mantel–Byar and Simon–Makuch survival analyses with immortal person-time, time-dependent hazard ratios and log-rank p-values, exporting a vector SVG with risk tables and a 600 DPI PNG; imported data stays on the device. / 浏览器本地对比朴素、landmark、Mantel–Byar 与 Simon–Makuch 生存分析（不朽人时、时依风险比与 log-rank P 值），导出含风险表的矢量 SVG 与 600 DPI PNG，数据不出本地。
- **[NNT / NNH Clinical Decision Workbench (EN)](https://global.jikeyan.cn/en/tools/nnt-calculator/)** — browser-local CER / EER / ARR / RRR / RR / OR from a 2×2 trial with an Altman 1998 NNT / NNH confidence interval, stratified ARR and NNT across baseline risks, time-specific NNT(t) from `S0(t)` and a hazard ratio, and a Cates 100-person icon array; exports vector SVG, 600 DPI PNG, a Methods paragraph and CSV / JSON. / 浏览器本地 NNT / NNH 决策工作台（Altman 1998 CI、分层 NNT、NNT(t) 与 Cates 100 人图示），数据不出本地。
- **[Bland–Altman, Lin's CCC & Passing–Bablok Workbench (EN)](https://global.jikeyan.cn/en/tools/bland-altman-ccc/)** — browser-local method comparison with Bland–Altman bias, SD of differences, 95% limits of agreement and exact t-based CIs, proportional-bias regression, Lin's CCC with a Fisher z CI and Passing–Bablok regression with rank-based CIs; two-panel vector SVG, 600 DPI PNG, CSV and JSON, no upload. / 浏览器本地方法比较（Bland–Altman 偏倚与 LoA、比例偏倚、Lin's CCC 与 Passing–Bablok 回归），数据不出本地。
- **[Kaplan–Meier, RMST & Log-Rank Workbench (EN)](https://global.jikeyan.cn/en/tools/kaplan-meier-rmst/)** — estimates Kaplan–Meier curves with Greenwood and log–log intervals, median and landmark survival, RMST and the RMST difference, the log-rank test and a Cox hazard ratio; exports a vector SVG with risk tables and a 600 DPI PNG. / 浏览器本地 Kaplan–Meier、RMST 与 log-rank 工作台，导出含风险表 SVG 与 600 DPI PNG。
- **[Kappa & ICC Reliability Workbench (EN)](https://global.jikeyan.cn/en/tools/icc-kappa-reliability/)** — browser-local inter-rater reliability with a confusion matrix, percent agreement, Cohen's kappa and closed-form SE, linear and quadratic weighted kappa, Fleiss' kappa, and ICC(1,1), ICC(2,1), ICC(3,1), ICC(2,k) and ICC(3,k) with F-based 95% CIs; vector SVG and 600 DPI PNG. / 浏览器本地 Kappa 与 ICC 信度工作台（Cohen / 加权 / Fleiss κ 与 5 型 ICC），数据不出本地。
- **[Shift Pattern Comparator (EN)](https://jipaiban.junshian.cn/en/tools/shift-pattern-comparator/)** · **[New-Hire Shift Onboarding Packet (EN)](https://jipaiban.junshian.cn/en/tools/shift-onboarding-packet/)** · **[Zero-PHI SBAR Shift Handover (EN)](https://jipaiban.junshian.cn/en/tools/shift-handover-sbar/)** · **[Team Leave & Holiday Coverage Gap Matrix (EN)](https://jipaiban.junshian.cn/en/tools/leave-coverage-matrix/)** — browser-local planning aids: compare two or three rotating patterns over 28–84 days on duty days, night blocks, full weekends off, longest run, quick turnarounds and a recovery score; build a printable new-hire onboarding packet with a first-cycle cheat sheet, handoff checkpoints and a 90-day grid; run a structured SBAR handover with completeness scoring, critical-blocker flags and a one-page A4 card that carries zero patient identifiers; and map on-duty, leave, training and off days for 4–24 people over 14–90 days to expose the daily seat gap and every understaffed day. Each exports SVG / CSV / `.ics` or a Slack / WeCom summary and keeps the data on the device. / 浏览器本地的班制对比、新员工 90 天入职包、零 PHI 的 SBAR 交接与团队休假 / 节假日覆盖缺口矩阵，导出 SVG / CSV / `.ics` 或 Slack / 企业微信摘要，数据不出本地。
- **[Meta-Regression & Bubble-Plot Workbench (EN)](https://global.jikeyan.cn/en/tools/meta-regression-bubble/)** · **[Interrupted Time Series & DiD Workbench (EN)](https://global.jikeyan.cn/en/tools/its-did-workbench/)** · **[Multi-Ward Float Pool Allocator (EN)](https://jipaiban.junshian.cn/en/tools/float-pool-allocator/)** · **[Standby On-Call Escalation Tree (EN)](https://jipaiban.junshian.cn/en/tools/standby-escalation-tree/)** — browser-local study-level meta-regression with fixed-effect, DerSimonian–Laird and REML fits, Knapp–Hartung coefficient and omnibus tests and a bubble plot; a segmented interrupted time series with Newey–West HAC errors beside a difference-in-differences design; a 3–12 ward × 7–14 day coverage shortfall detector that dispatches a 2–20 person cross-trained float pool under eligibility tags, one shift per day and balanced load; and a Primary → Secondary Standby → Escalation Lead → Ops Duty Manager ladder with acknowledgement SLA targets that flags single-point-of-failure gaps. Each page exports vector SVG, CSV, an RFC 5545 `.ics` calendar or a Slack / WeCom summary, and imported tables stay on the device. / 浏览器本地研究级元回归（FE / DerSimonian–Laird / REML、Knapp–Hartung 检验与气泡图）、分段 ITS（Newey–West HAC）与双重差分、多病区浮动人力池调度（3–12 病区 × 7–14 天缺口识别，按资质标签、每日一班与负荷均衡派单）与值班升级树（多层 SLA 与单人瓶颈校验），导出矢量 SVG / CSV / `.ics` 或 Slack / 企业微信摘要，数据不出本地。
- **[GRADE SoF Builder (EN)](https://global.jikeyan.cn/en/tools/grade-sof-builder/)** · **[E-value / Fragility (EN)](https://global.jikeyan.cn/en/tools/evalue-fragility/)** · **[BibTeX Cleaner (EN)](https://global.jikeyan.cn/en/tools/bibtex-cleaner/)** · **[Reading Queue (EN)](https://global.jikeyan.cn/en/tools/reading-queue/)** · **[Rebuttal Matrix (EN)](https://global.jikeyan.cn/en/tools/rebuttal-matrix/)** — Browser-local GRADE Summary of Findings tables, E-value and fragility-index sensitivity checks, BibTeX clean-up and de-duplication, a paper reading queue and a reviewer-comment rebuttal matrix; imported files and notes stay on the device. / 浏览器本地的 GRADE SoF 表、E-value 与脆弱度敏感性、BibTeX 清洗去重、文献阅读队列与审稿意见回复矩阵，文件与笔记不出本地。
- **[Kaplan–Meier Curve Digitizer (EN)](https://global.jikeyan.cn/en/tools/km-curve-digitizer/)** — digitise a published KM curve and reconstruct Guyot-style individual patient data in the browser. / 浏览器内数字化已发表 KM 曲线并重建 Guyot IPD。
- **[PICO Extraction Matrix (EN)](https://global.jikeyan.cn/en/tools/pico-extraction-matrix/)** — PICO data-extraction matrix with dual-reviewer reconciliation; rows and conflicts stay on the device. / PICO 数据提取矩阵与双人核对，数据不出本地。
- **[RCS Dose–Response Plotter (EN)](https://global.jikeyan.cn/en/tools/rcs-dose-response/)** — restricted cubic spline and dose–response curve plotter rendered locally. / 限制性立方样条与剂量反应曲线绘图。
- **[Randomization Generator (EN)](https://global.jikeyan.cn/en/tools/randomization-generator/)** — clinical-trial randomization list and block-allocation generator with a downloadable list. / 临床试验随机化列表与区组分配生成器。
- **[Effect-Size & P-Value Converter Suite (EN)](https://global.jikeyan.cn/en/tools/effect-size-converter/)** — browser-local conversion between OR / RR / NNT and Hedges' *g*, with p-value and z-score cross-checks and a summary table you can copy out. / 浏览器本地的效应量与 P 值互换工具，支持 OR / RR / NNT 与 Hedges' *g*。
- **[Two-Sample Mendelian Randomization Workbench (EN)](https://global.jikeyan.cn/en/tools/mendelian-randomization/)** — paste GWAS summary statistics and run IVW, MR-Egger with intercept pleiotropy, weighted median and Cochran's *Q* in the browser; the table stays on the device, and the output is a teaching and analysis-planning aid rather than a causal or clinical conclusion. / 浏览器内双样本孟德尔随机化工作台（IVW、MR-Egger 多效性截距、加权中位数与 Cochran's *Q*），数据不出本地，结果仅用于教学与分析规划。
- **[Bayesian Hierarchical Meta-Analysis Workbench (EN)](https://global.jikeyan.cn/en/tools/bayesian-meta-analysis/)** — browser-local Bayesian random-effects meta-analysis with Turner / Half-Normal / Half-Cauchy priors, exact posterior intervals, a Savage–Dickey Bayes factor and study-level shrinkage; imported tables stay on the device. / 浏览器本地贝叶斯层次 Meta 分析（Turner / 半正态 / 半柯西先验、精确后验区间、Savage–Dickey 贝叶斯因子与收缩），数据不出本地。
- **[Causal Mediation & Sensitivity Analysis Workbench (EN)](https://global.jikeyan.cn/en/tools/mediation-analysis/)** — browser-local ACME / ADE mediation decomposition with Sobel / Aroian / Goodman tests, exposure-mediator interaction and Imai–Keele–Yamamoto sensitivity analysis; imported tables stay on the device. / 浏览器本地因果中介分析（ACME / ADE 分解、Sobel / Aroian / Goodman 检验与 IKY 敏感性分析），数据不出本地。
- **[Longitudinal Mixed-Effects (LMM) Workbench (EN)](https://global.jikeyan.cn/en/tools/mixed-effects-lmm/)** — browser-local repeated-measures analysis with REML / ML random-intercept or random-slope linear mixed models, variance components, ICC, marginal and conditional R², group × time interaction and journal-ready trajectories; exports vector SVG and 600 DPI PNG, and imported tables stay on the device. / 浏览器本地纵向混合效应模型（REML / ML 随机截距或斜率、方差分量、ICC、边际与条件 R²、组 × 时间交互），导出矢量 SVG 与 600 DPI PNG，数据不出本地。
- **[Network Meta-Analysis League Table & SUCRA Workbench (EN)](https://global.jikeyan.cn/en/tools/nma-league-table/)** — browser-local frequentist network meta-analysis with Moore–Penrose Laplacian estimation, REML / DerSimonian–Laird heterogeneity, a complete league table, P-scores and SUCRA, `Q` total / within / between decomposition and a connectivity check; exports SVG, 600 DPI PNG, CSV and JSON, and imported tables stay on the device. / 浏览器本地频率学派网状 Meta（Moore–Penrose Laplacian、REML / DerSimonian–Laird 异质性、完整联赛表、P 分数与 SUCRA、Q 分解与连通性检查），导出 SVG / 600 DPI PNG / CSV / JSON，数据不出本地。
- **[Propensity Score & IPTW Love-Plot Workbench (EN)](https://global.jikeyan.cn/en/tools/propensity-score-iptw/)** — browser-local propensity-score estimation with ATE / ATT / overlap weights and stabilized, trimmed IPTW, Kish effective sample size, pre/post absolute standardized mean differences and variance ratios, a weighted treatment effect with robust standard errors, and Love-plot plus propensity-mirror SVGs at 600 DPI, with CSV and JSON export; imported tables stay on the device. / 浏览器本地倾向性评分与 IPTW 平衡工作台（ATE / ATT / 重叠权重、稳定化与截尾权重、有效样本量、ASMD 与方差比、Love 图），数据不出本地。
- **[Multiple Imputation & Rubin's Rules Pooler (EN)](https://global.jikeyan.cn/en/tools/rubin-rules-mice/)** — browser-local Rubin's Rules pooling for `M ≥ 2` imputations with within- and between-imputation variance, Barnard–Rubin degrees of freedom, FMI, RVI, relative efficiency, a pooled 95% CI on difference or log-ratio scales, and forest plus variance-decomposition SVGs; imported tables stay on the device. / 浏览器本地多重插补 Rubin 规则合并（组内 / 组间方差、Barnard–Rubin 自由度、FMI、RVI、相对效率、合并 95% CI 与森林 / 方差分解图），数据不出本地。
- **[Commute & Sleep Window Calculator (EN)](https://jipaiban.junshian.cn/en/tools/commute-sleep-window/)** — browser-local sleep-opportunity planner that subtracts one-way commute and wind-down time between every pair of shifts, flags a sleep pinch under 7 hours of net sleep and a quick return under 11 hours of gross rest, and exports a sleep-budget SVG, CSV and `.ics` wind-down reminders; a personal time-budgeting aid, not medical advice. / 浏览器本地的通勤与睡眠窗口测算，逐对班次扣除通勤与入睡准备时间，净睡眠 <7 小时与总休息 <11 小时预警，导出睡眠预算 SVG、CSV 与 `.ics` 提醒；仅作个人时间规划，非医疗建议。
- **[Shift-Team Skill-Mix & Backup Matrix (EN)](https://jipaiban.junshian.cn/en/tools/skill-mix-matrix/)** — maps 4–16 team members across 2–6 rotating crews, checks every day and night block for a required Charge / Senior / Specialist, lists coverage gaps with off-duty backups, and exports a role-matrix SVG, CSV, RFC 5545 `.ics` or a Slack / WeCom summary; coverage planning only, no payroll and no departmental auto-rostering. / 4–16 人跨 2–6 个轮转班组的技能组合与后备矩阵，逐日逐班核对 Charge / Senior / Specialist 覆盖、列出缺口与后备，导出角色矩阵 SVG、CSV、`.ics` 或 Slack / 企业微信摘要；仅作覆盖规划，不算薪、不做科室自动排班。
- **[Rotating Roster Equity Auditor (EN)](https://jipaiban.junshian.cn/en/tools/roster-equity-audit/)** · **[Multi-Timezone Shift Handover Planner (EN)](https://jipaiban.junshian.cn/en/tools/timezone-handover-planner/)** — a browser-local auditor for a 4–24 person rotating roster over 14–90 days (weekend / public-holiday / night load, consecutive-night streaks, Gini, coefficient of variation, min–max spread and a 0–100 fairness index, with a suggested next block), and a follow-the-sun handover planner for 2–6 IANA hubs on 30-minute UTC slots with coverage gaps, overlap windows and a recommended handover slot; both export SVG / CSV / `.ics` or a Slack / WeCom summary, and neither computes wages nor auto-rosters a department. / 浏览器本地的轮转排班公平审计（周末 / 节假日 / 夜班负荷、连续夜班、Gini、变异系数、极差与 0–100 公平指数）与多时区交接规划（2–6 个 IANA 时区、30 分钟 UTC 时段、覆盖缺口与重叠窗口），导出 SVG / CSV / `.ics` 或 Slack / 企业微信摘要，不算薪、不做科室自动排班。
- **[Night-Shift Sleep Planner (EN)](https://jipaiban.junshian.cn/en/tools/night-shift-sleep-planner/)** — Sleep-window planner around a night-rotation calendar; no wage or roster automation. / 夜班睡眠窗口规划，不算薪、不做科室自动排班。
- **[Printable Shift Calendar (EN)](https://jipaiban.junshian.cn/en/tools/printable-shift-calendar/)** · **[Holiday Shift Checker (EN)](https://jipaiban.junshian.cn/en/tools/holiday-shift-checker/)** · **[Shift Swap Card (EN)](https://jipaiban.junshian.cn/en/tools/shift-swap-card/)** · **[Crew Roster Poster (EN)](https://jipaiban.junshian.cn/en/tools/crew-roster-poster/)** — Printable monthly shift calendars, public-holiday collision checks, a shareable swap card and a printable crew roster poster; no payroll and no departmental auto-rostering. / 可打印月历、节假日冲突检查、换班卡与可打印班组排班海报，不算薪、不做科室自动排班。
- **[Shift Break Planner (EN)](https://jipaiban.junshian.cn/en/tools/shift-break-planner/)** · **[Circadian Shift Planner (EN)](https://jipaiban.junshian.cn/en/tools/circadian-shift-planner/)** · **[PTO Bridge Optimizer (EN)](https://jipaiban.junshian.cn/en/tools/pto-bridge-optimizer/)** · **[Team Fair Draw (EN)](https://jipaiban.junshian.cn/en/tools/team-fair-draw/)** — browser-local staggered-break and meal-coverage planner for 8 / 10 / 12-hour shifts, a circadian light-anchor routine planner for 2026–2027, a PTO bridge optimizer that turns the fewest leave days into the longest breaks, and an auditable team fair draw for holiday duty, PTO order and prize tiers; no payroll and no departmental auto-rostering. / 错峰休息与用餐覆盖、倒班生物钟光照锚点、请假衔接与团队公平抽签工具，不算薪、不做科室自动排班。
- **[Shift Fatigue Score Checker (EN)](https://jipaiban.junshian.cn/en/tools/shift-fatigue-score/)** · **[On-Call & Weekend Call Fairness Allocator (EN)](https://jipaiban.junshian.cn/en/tools/oncall-rotation-fairness/)** — a browser-local 28-day / 56-day / 2026–2027 roster fatigue scorer (consecutive shifts and nights, `<11h` quick returns, `12h+` blocks, weeks above 48 hours, short night-block recovery) with CSV / `.ics` flags and an SVG curve, and a 2–20 person on-call allocator that balances total, weekend and public-holiday calls across US / UK / CA / AU / DE / JP / CN calendars, avoids back-to-back calls and exports a Slack / WeCom table, CSV and per-person `.ics`; both are planning aids only, with no payroll, no departmental auto-rostering and no medical assessment. / 浏览器本地的 28/56 天与 2026–2027 排班疲劳评分（连续班次与夜班、`<11h` 快速返岗、`12h+` 长班、周超 48 小时、夜班恢复）与 2–20 人值班公平分配（跨 7 国节假日平衡总量 / 周末 / 节假日值班、避免连续值班），仅用于排班规划，不算薪、不做科室自动排班、不构成医学评估。
- **[24/7 Shift Staffing & FTE Calculator (EN)](https://jipaiban.junshian.cn/en/tools/shift-staffing-calculator/)** · **[2026–2030 Long-Horizon Shift `.ics` Generator (EN)](https://jipaiban.junshian.cn/en/tools/long-horizon-ics/)** — a browser-local capacity estimator for the shift relief factor, net productive hours per FTE per year, minimum required FTEs and rounded rotating-crew headcount across 8-hour 3/4/5-crew, 12-hour Pitman / DuPont / Panama and 24/48 schedules with PTO / holiday / training shrinkage, plus a 1–5 year (2026–2030) RFC 5545 `.ics` generator with 75-octet folding, CRLF endings, deterministic UIDs, Apple / Google / Outlook compatibility, 8+ rotating patterns or a custom `D/E/N/24/O` sequence, optional rest-day exclusion, `VALARM` reminders and a timeline SVG; both are capacity-planning aids only, with no payroll, no HR automation and no departmental auto-rostering. / 浏览器本地的 24/7 排班人力测算（SRF、每 FTE 净生产工时、最低 FTE 与取整班组人数、PTO / 节假日 / 培训折损，覆盖 8 小时 3/4/5 班组、12 小时 Pitman / DuPont / Panama 与 24/48 班制）与 2026–2030 多年 `.ics` 生成器（RFC 5545、确定性 UID、8+ 班制或自定义 `D/E/N/24/O`、休息日排除、VALARM 提醒），仅用于人力与排班规划，不算薪、不做 HR 或科室自动排班。

---

## 10. Local-First Literature Reading & Browser Helpers / 本地优先文献阅读与浏览器辅助

- **[极阅 (Jiyue)](https://jikeyan.cn/jiyue/)** — Free, ad-free, no-account, local-first literature PDF reader for iPhone (iOS 18+).
  - Import user-owned PDFs or article packages from Files; content, highlights, bookmarks, and reading positions stay on device.
  - Search lawful open-access PDFs across Europe PMC, arXiv, bioRxiv, medRxiv, OpenAlex, Unpaywall, and DOAJ, with user confirmation of source and license before download. Does not bypass publisher access controls.
  - On-device selection translation via Apple's system translation by default; optional user-configured online translation sends only the selected text (PDF bytes, notes, and highlights are not uploaded).
  - Supports bibliographic metadata repair for DOI, PMID, and ISSN. Not a medical diagnostic or clinical decision tool.
- **[极研期刊助手 (JiYan Journal Companion)](https://jikeyan.cn/jiyan-journal-companion/)** — Independent Chrome / Edge browser extension (separate from the 极阅 iOS app).
  - Displays traceable, source-labeled basic journal information with Chinese labels on PubMed, PMC, Google Scholar, CNKI (中国知网), Wanfang (万方), and X-MOL.
  - Focuses on source transparency for basic journal information; does not provide impact factor rankings or submission recommendations.
- **[极阅 for the web (EN)](https://global.jikeyan.cn/en/jiyue/)** — The same local-first reading model in the browser: import a PDF you already own, read it locally, and jump to a lawful open-access copy when one exists. / 浏览器版本地优先阅读，导入自有 PDF，并查找合法开放获取版本。
- **[Paper Reading Card (EN)](https://global.jikeyan.cn/en/tools/paper-reading-card/)** — Structured reading card for one paper: question, design, sample, result, limitation, with the card kept in the browser. / 单篇文献结构化阅读卡生成器，内容留在浏览器本地。

---

## 11. Included Checklists & Reference Guides / 仓库内置实用清单

This repository includes ready-to-use Markdown checklists you can copy directly into your study protocol or manuscript folder:

- [`checklists/prisma-2020-checklist.md`](checklists/prisma-2020-checklist.md) — Practical PRISMA 2020 reporting and flow-diagram reconciliation checklist (EN / 中文).
- [`checklists/sample-size-reporting-checklist.md`](checklists/sample-size-reporting-checklist.md) — Essential parameters to document and report for clinical sample size justification (EN / 中文).
- [`checklists/open-access-licenses-guide.md`](checklists/open-access-licenses-guide.md) — Quick reference for Open Access routes (Gold, Green, Diamond, Bronze, Hybrid) and Creative Commons reuse rights (EN / 中文).

---

## 12. Contributing / 贡献指南

Pull requests are welcome for genuinely free, open-access, or local-first clinical research tools and checklists. Please ensure:
1. Every entry includes a working public URL and an accurate, non-promotional description.
2. Tools with paywalls, mandatory enterprise logins, or unverified clinical claims are not listed.
3. All biomedical and legal boundaries (e.g., open-access license compliance, non-CRF data hygiene) are clearly respected.

## License

Released under the [MIT License](LICENSE).
