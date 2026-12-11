# PRISMA 2020 Practical Reporting & Flow-Diagram Checklist

> Bilingual quick-check reference for systematic reviews and meta-analyses.
>
> 系统评价与 Meta 分析 PRISMA 2020 实用报告与流程图对账清单。
>
> Online Flow Diagram Builder / 在线流程图工具:
> - EN: [https://global.jikeyan.cn/en/tools/prisma-2020-flow-diagram/](https://global.jikeyan.cn/en/tools/prisma-2020-flow-diagram/)
> - 中文: [https://jikeyan.cn/tools/prisma-flow-builder/](https://jikeyan.cn/tools/prisma-flow-builder/)

---

## 1. Protocol & Search Strategy / 方案注册与检索策略

- [ ] **Protocol registered / 方案预注册**: Registered in PROSPERO, OSF, or INPLASY before formal screening; registration ID reported in Methods.
- [ ] **Eligibility criteria (PICO/PECO) / 纳排标准**: Population, Intervention/Exposure, Comparator, Outcome, and Study Design explicitly defined.
- [ ] **Information sources / 检索数据库**: Exact names and last search dates reported for every database (e.g., PubMed, Embase, Cochrane Library, Web of Science, CNKI, Wanfang) and trial registry.
- [ ] **Full search string / 完整检索式**: Complete, reproducible search strategy for at least one primary database (ideally all databases) included in the appendix.

## 2. Flow Diagram Arithmetic Reconciliation / 流程图数字严格对账

Before exporting your PRISMA 2020 diagram, verify every equation:

1. **Identification / 文献识别**
   - `Records identified from databases (n1)` + `Records identified from registers (n2)` = `Total identified`
   - `Records removed before screening` = `Duplicate records removed` + `Marked as ineligible by automation tools` + `Removed for other reasons`
   - `Records screened` = `Total identified` - `Records removed before screening`

2. **Screening / 初筛与全文评估**
   - `Reports sought for retrieval` = `Records screened` - `Records excluded`
   - `Reports assessed for eligibility` = `Reports sought for retrieval` - `Reports not retrieved`
   - `Reports excluded` must list **specific mutually exclusive reasons** with counts (e.g., wrong population, wrong outcome, duplicate cohort, conference abstract only).

3. **Included / 最终纳入**
   - `Studies included in review` = number of unique studies (note: multiple reports/papers from one trial count as 1 study with multiple reports).
   - `Reports of included studies` = total articles/reports corresponding to those studies.
   - If you also ran a quantitative synthesis (meta-analysis), state clearly how many of the included studies entered the meta-analysis.

## 3. Risk of Bias & Synthesis / 偏倚风险与数据合并

- [ ] **Dual independent screening & extraction / 双人独立筛选与提取**: State how disagreements were resolved (discussion or third reviewer).
- [ ] **Risk-of-bias tool matches study design / 偏倚工具与设计匹配**:
  - Randomized trials -> RoB 2
  - Non-randomized intervention studies -> ROBINS-I
  - Cohort / case-control -> Newcastle-Ottawa Scale (NOS) or ROBINS-E
  - Diagnostic accuracy -> QUADAS-2
- [ ] **Effect measures & model choice / 效应量与模型选择**: Specify RR/OR/HR or MD/SMD, fixed vs. random-effects model (e.g., DerSimonian-Laird or REML with Hartung-Knapp), and heterogeneity metrics (`I^2`, `tau^2`, prediction interval).
- [ ] **Sensitivity & publication bias / 敏感性与发表偏倚**: Pre-specified subgroup analyses, leave-one-out sensitivity checks, and funnel plot / Egger's test (generally when `k >= 10` studies).
- [ ] **Certainty of evidence / 证据质量分级**: GRADE summary of findings table if applicable.

## 4. Transparency & Data Availability / 透明度与数据共享

- [ ] **Funding & conflicts of interest / 资助与利益冲突**: Declared for all review authors.
- [ ] **Data & code availability / 数据与代码可用性**: Extracted data table and analysis script (R/Stata/Python) archived or available upon request.
