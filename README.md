# Central Limit Theorem: Making a Non-Normal Dataset Usable for Inference

![Raw data vs sampling distribution](images/clt_raw_vs_sample_means.png)

Many statistical tests assume normality. This project takes a clearly **non-normal** dataset of 10,000 values and shows how the central limit theorem gets around that. The values are flat, bounded between 1 and 100 and heavy at both ends (excess kurtosis −1.3). Repeated sampling with replacement turns them into a near-normal **sampling distribution of the mean**.

## Steps
1. **Detect non-normality.** A histogram and D'Agostino-Pearson `normaltest` reject normality (p ≈ 0).
2. **Write reusable helpers:** `get_sample()` (sampling with replacement), `get_sample_mean()` and `create_sample_distribution()`.
3. **Watch the distribution change** as the number of samples and the sample size grow (10 × n=3 → 30 × n=10 → 1,000 × n=30).
4. **Check it against theory.**

## Results (1,000 samples of n = 30)

| | Raw data | Sample means |
|---|---:|---:|
| Mean | 46.44 | 46.42 |
| Spread | σ = 32.5 | 5.90 (CLT predicts σ/√30 = 5.93) |
| Excess kurtosis | −1.31 | 0.06 |
| Skew | 0.30 | 0.21 |

The sample means centre on the population mean, and their spread matches the CLT prediction. The normality test still picks up a slight skew in the means (p = 0.02). n = 30 is a rule of thumb, not a guarantee.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Originally a Flatiron School / Moringa School data science lab, completed and extended with a theory check.*
