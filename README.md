# AI Usage Data Analysis

Who uses AI, where, and for what kind of work? This project analyses the public [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex), with a closer look at India.

> The data covers one AI product, Claude.ai (Free and Pro). It does not represent all AI use, and products popular in some countries may be missing.

## Findings

- **Usage is concentrated.** The United States made up 21.6% of sampled conversations and India 7.2%, the second largest. Another 15.7% could not be placed in a country.
- **Per person, India is still low.** Its usage was 0.27 times its share of the world's working-age population, 95th of the 115 places with at least 200 sampled conversations. Israel (7.0) and Singapore (4.6) led.
- **Income explains much of the gap.** GDP per working-age person accounts for about 71% of the variation in usage per person between countries (on log scales).
- **India's use is more technical.** 52% of its conversations were computer and mathematical work, against 36% worldwide.
- **People delegate about as often as they collaborate:** 51% of conversations handed the task over and 49% worked through it together. India leaned further towards delegating (58%).
- **Exposure is uneven across jobs** (December 2026). Computer programmers, data entry keyers and customer service representatives had the highest observed exposure (70% to 75%), while 52% of 756 occupations had none.

![Share of conversations by country](images/usage_share.png)

![Usage per person against income](images/usage_vs_income.png)

![Type of work, World and India](images/work_type.png)

![Occupations with the highest exposure](images/job_exposure.png)

## Data

| File | Contents |
| --- | --- |
| `data/claude_usage_2025_08.csv` | Country, work type and collaboration figures from a sample of conversations, 4 to 11 August 2025 (extract of the September 2025 release) |
| `data/job_exposure_2026_12.csv` | Observed AI exposure for 756 US occupations (December 2026 release) |

Source: Anthropic Economic Index. See the source page for its licence.

## Limits

- The usage figures cover a single week. Newer releases exist, and patterns may have changed.
- Conversations are matched to occupations by the task they resemble, not by the user's actual job.
- The income link is a correlation and does not show cause.

## How to run

```bash
pip install jupyter pandas numpy matplotlib scipy
jupyter notebook AI_Usage_Analysis.ipynb
```

Run the cells in order. The data is in `data/`, and the charts are saved to `images/`.


---

Anshuman Tewary · [GitHub](https://github.com/anshumantewary-pm) · [LinkedIn](https://www.linkedin.com/in/tewary-anshuman/)
