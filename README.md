# KYC for DNA synthesis: QALY impact model

A back-of-the-envelope model estimating the biosecurity benefit — in quality-adjusted life years (QALYs) — of a startup providing customer screening (know-your-customer, KYC) to DNA synthesis providers.

All working lives in [`kyc_dna_synthesis_impact.ipynb`](kyc_dna_synthesis_impact.ipynb).

## The question

Researchers can order custom synthetic DNA online. Most providers screen the *sequences* ordered for dangerous pathogens, but few systematically verify *who* is ordering. If a startup captures X% of the synthesis market and provides robust KYC, how many QALYs does it save per year?

## Methodology

We chain a small number of probabilistic factors:

```
QALYs saved = QALYs at risk from pandemics
            × fraction of attacks using commercial synthesis
            × marginal screening effectiveness
            × KYC's contribution to screening
            × startup market penetration
```

Every input is a distribution, not a point estimate. We sample each with a triangular distribution (min, mode, max) and run 10,000 Monte Carlo iterations, so results carry a 90% confidence interval rather than a single number.

Most parameters come from the [CLTR Cost-Benefit Analysis of Synthetic Nucleic Acid Screening for the UK (2025)](https://www.longtermresilience.org/reports/cost-benefit-analysis-of-synthetic-nucleic-acid-screening-for-the-uk/), which itself follows HM Treasury "Green Book" guidance and draws on expert elicitation from the Forecasting Research Institute, stakeholder interviews, and published literature.

### Calculation chain (mean values)

| Step | Calculation | Result |
|------|-------------|--------|
| 1. QALYs per pandemic | 16M deaths × 12 years lost × 1.3 morbidity | 237M QALYs |
| 2. Annual QALYs at risk | 237M × 1.5% pandemic probability/year | 3.6M QALYs/year |
| 3. Synthesis-related | 3.6M × 32% of attacks use synthesis | 1,123k QALYs/year |
| 4. Marginal screening effectiveness | compliance 35% → 90%, weighted by deterrence | 22.4% |
| 5. Saved by screening | 1,123k × 22.4% | 252k QALYs/year |
| 6. Saved by KYC globally | 252k × 37% KYC contribution | 92k QALYs/year |

## Findings

The startup captures a share of the *global* KYC benefit in proportion to its market penetration:

| Penetration | QALYs/year (mean) | 90% CI | Lives/year |
|-------------|-------------------|--------|------------|
| 1% | 924 | 288 – 1,939 | 23 |
| 5% | 4,621 | 1,439 – 9,697 | 116 |
| **10%** | **9,241** | **2,879 – 19,393** | **231** |
| 20% | 18,482 | 5,758 – 38,786 | 462 |

**Headline:** at 10% market penetration the model estimates roughly **9,000 QALYs (≈230 statistical lives) saved per year**, with wide uncertainty. We have chosen conservative inputs and excluded several sources of upside (see [Caveats](#caveats)), so treat this as a lower bound.

### What drives the result

Sensitivity analysis (at 10% penetration) ranks the parameters by how much they move the answer:

1. **Pandemic probability** (0.5% → 3%): ±~100%
2. **Synthesis involvement** (5% → 60%): +90% / −84%
3. **Deaths per pandemic** (7M → 25M): ±~55%
4. **KYC contribution** (25% → 50%): ±~35%

The estimate is dominated by deep uncertainty about pandemic frequency and severity — the biosecurity inputs, not the KYC-specific ones.

## Caveats

We have deliberately chosen conservative estimates throughout, so the headline figure should be read as a lower bound rather than a central guess. Several benefits are omitted entirely, each of which would push the estimate up:

- **Existential and long-term risk.** We count only near-term QALYs from deaths and morbidity. We do *not* value the tail where an exceptionally severe biothreat causes civilisational collapse or extinction, permanently destroying the value of the entire far future. If that tail carries any weight, it likely dominates every figure here.
- **Unmodelled upside.** The model captures only direct screening impact. It ignores potentially larger indirect benefits — accelerating policy change, demonstrating feasibility, and setting industry standards — which could be the most substantial path to impact.

Other caveats cut in both directions:

- **Parameter uncertainty.** Many CLTR inputs rest on expert judgment rather than empirical data.
- **Counterfactual.** The model assumes the KYC is *additional*; if competitors would provide equivalent screening, the marginal benefit falls.
- **Market dynamics.** Penetration is assumed independent of screening quality, though customers may prefer lighter verification.

## Running it

```bash
pip install numpy matplotlib scipy
jupyter notebook kyc_dna_synthesis_impact.ipynb
```

The random seed is fixed, so results reproduce exactly.

## Source

CLTR analysis and its [public spreadsheet](https://docs.google.com/spreadsheets/d/1oBzXTGxIRHLTF9CSiLRV6kk7EyetcX-xF1Y4ekWn5Z0/edit?gid=250699100#gid=250699100). See the notebook for per-parameter source links.
