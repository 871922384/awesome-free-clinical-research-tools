# Clinical Research Sample Size Reporting Checklist

> Essential parameters to document in your study protocol, ethics submission, and manuscript Methods section.
>
> 临床研究样本量估算与方法学报告核对清单（适用于方案撰写、伦理申报与论文 Methods 撰写）。
>
> Online Sample Size Calculator / 在线样本量估算器:
> - EN: [https://global.jikeyan.cn/en/tools/sample-size-calculator/](https://global.jikeyan.cn/en/tools/sample-size-calculator/)
> - 中文: [https://jikeyan.cn/tools/sample-size-estimator/](https://jikeyan.cn/tools/sample-size-estimator/)

---

## 1. Core Statistical Parameters (Must Always Report) / 必须报告的核心参数

- [ ] **Primary endpoint / 主要终点**: Clearly state the single primary outcome used for sample size calculation (continuous, binary, or time-to-event).
- [ ] **Hypothesis framework / 检验类型**: Superiority (优效), Non-inferiority (非劣效), or Equivalence (等效), plus one-sided vs. two-sided test.
- [ ] **Type I error (`alpha`) / 一类错误水平**: Typically two-sided `alpha = 0.05` (or Bonferroni-adjusted if multiple primary endpoints).
- [ ] **Statistical power (`1 - beta`) / 检验效能**: Typically `80%` (`beta = 0.20`) or `90%` (`beta = 0.10`).
- [ ] **Allocation ratio / 分组比例**: e.g., `1:1` or `2:1` (control vs. intervention).
- [ ] **Attrition / dropout adjustment / 脱落率校正**: State the expected loss-to-follow-up rate (e.g., 10%–20%) and verify the adjustment formula `N_adjusted = ceil(N / (1 - dropout_rate))`.

## 2. Design-Specific Assumptions / 不同研究设计的必要假设

### A. Two-Group Continuous Outcome (Mean Comparison / 两组均数比较)
- [ ] Expected mean difference (`delta`) or minimal clinically important difference (MCID).
- [ ] Expected standard deviation (`SD`) in each group, citing a pilot study or published literature.

### B. Two-Group Binary Outcome (Proportion Comparison / 两组率比较)
- [ ] Baseline event rate in the control group (`p0`) with literature citation.
- [ ] Expected event rate in the intervention group (`p1`) or target relative risk / odds ratio.

### C. Time-to-Event / Survival Outcome (生存分析)
- [ ] Median survival or event rate at a fixed time point in the control group.
- [ ] Target Hazard Ratio (`HR`).
- [ ] Accrual period, follow-up duration, and required **number of events** (not just total patients).

### D. Observational / Multivariable Regression (观察性与多因素回归)
- [ ] Events Per Variable (EPV) rule or Riley et al. criteria for clinical prediction models.
- [ ] For matched case-control studies, state the matching ratio and assumed correlation/exposure prevalence.

### E. Diagnostic Accuracy Studies (诊断试验)
- [ ] Target sensitivity and specificity with desired 95% confidence interval half-width (precision).
- [ ] Expected disease prevalence in the target clinical population.

## 3. Reproducibility Check / 可复现性自查

- [ ] Name the software/tool and version or exact formula used (e.g., G*Power, R `pwr`, PASS, or browser calculator).
- [ ] Confirm that another statistician can reproduce your exact `N` from the paragraph written in Methods alone.
- [ ] If the final sample size is fixed by feasibility (e.g., retrospective cohort), report the **minimum detectable effect size** or **precision (95% CI width)** rather than post-hoc observed power.
