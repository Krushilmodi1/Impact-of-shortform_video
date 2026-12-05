# Impact of Short-Form Video Usage on Academic Performance

> **Live Interactive Research Dashboard:** [https://krushilmodi.netlify.app/demos/shortform-video/](https://krushilmodi.netlify.app/demos/shortform-video/)  
> **Portfolio Case Study:** [https://krushilmodi.netlify.app/projects/shortform-video](https://krushilmodi.netlify.app/projects/shortform-video)

## Project Overview

Statistical and machine learning research study analyzing **207 college student survey responses** (`29` columns structured into five psychometric subscales plus self-reported GPA) to examine how daily short-form video consumption habits relate to attention fragmentation, mental fatigue, and academic performance.

<p align="center">
  <a href="https://krushilmodi.netlify.app/demos/shortform-video/">
    <img src="https://raw.githubusercontent.com/Krushilmodi1/krushilmodi1/main/assets/projects/shortform-corr-heatmap.png" alt="Correlation Heatmap — Behavioral Subscales vs Student GPA" width="96%" />
  </a>
</p>

## Main Features & Methodology

1. **Survey Preprocessing & Reliability Checks**: Reverse-coded positively framed items (`Q10`, `Q18`, `Q19`) and evaluated internal consistency using Cronbach's alpha (`0.734` to `0.902` across four core scales; `Sleep & Self-Regulation` measured `-0.003`).
2. **Exploratory Correlation Analysis**: Measured relationships between five subscales and student GPA.
3. **Group & Variance Testing (ANOVA)**: Tested mean GPA differences across daily viewing duration bands (`< 30 min`, `30–60 min`, `1–2 hours`, `> 2 hours`) with Levene variance checks.
4. **Student Grouping (K-Means & LDA)**: Clustered respondents into three behavioral cohorts (`Low Usage: 41`, `Moderate Usage: 102`, `High Usage: 64`) and visualized cohort separation using Linear Discriminant Analysis.
5. **Leakage-Audited Machine Learning**: Benchmarked holdout regression and 3-tier GPA band classification (`n_train = 165`, `n_test = 42`), explicitly separating clean out-of-sample behavioral performance from circular cluster-label leakage.

<details>
<summary>Inspect LDA student cohort separation visual</summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/Krushilmodi1/krushilmodi1/main/assets/projects/shortform-lda-clusters.png" alt="Behavioral Cohort Separation using K-Means and LDA Projection" width="94%" />
</p>

</details>

## Verified Results

| Analysis Stage | Verified Outcome |
|---|---|
| **Strongest Inverse Links with GPA** | Academic Impact `r = -0.720`, Cognitive Load `r = -0.681`, Attention Fragmentation `r = -0.669`, Usage Behaviour `r = -0.622` |
| **Daily Duration ANOVA** | `F = 11.75` (`p < 0.001`, `η² = 14.8%`; `< 30 min` mean GPA `7.27` vs `> 2 hrs` mean GPA `6.11`) |
| **Demographics Check (ANOVA)** | No significant GPA gap across gender (`p = 0.075`), age band (`p = 0.062`), or field of study (`p = 0.922`) |
| **Random Forest Regression (Clean)** | **Leakage-free holdout `R² = 0.7192`** (`RMSE = 0.5015`) vs `R² = 0.7942` when circular pre-split cluster labels were included |
| **3-Band GPA Classification** | Random Forest **`69.05%`** holdout accuracy · Logistic Regression `66.67%` (`n_test = 42`) |

## Technologies Used

- **Language & Analytics**: Python, Pandas, NumPy, SciPy
- **Machine Learning & Statistics**: Scikit-learn (`KMeans`, `LinearDiscriminantAnalysis`, `RandomForestRegressor`, `RandomForestClassifier`, `LogisticRegression`), One-Way ANOVA, Cronbach's alpha
- **Visualization & Dashboard**: Matplotlib, Seaborn, Chart.js (interactive web research explorer)

## Repository Structure

```text
Impact-of-shortform_video/
├── impact_of_shortform_video.ipynb     # Full data cleaning, statistics, clustering & ML notebook
├── student_data_with_gpa_FIXED (4).csv  # Survey dataset
└── README.md
```

## Limitations & Research Notes

- **Correlation vs. Causation**: Because the survey captures cross-sectional self-reported responses at a single point in time, strong inverse correlations do not prove direct cause and effect. Confounding variables (academic workload, stress, or existing study habits) may influence both viewing time and GPA.
- **Privacy Note**: The interactive web explorer publishes only aggregated subgroup statistics (`n >= 30`) and does not expose individual respondent records.

## License

- **Original Source Code**: Krushil Modi's original analysis code (`impact_of_shortform_video.ipynb`) is licensed under the **MIT License** ([LICENSE](./LICENSE)).
- **Datasets & Third-Party Materials**: The survey dataset (`student_data_with_gpa_FIXED (4).csv`) and third-party libraries or referenced materials are **excluded** from the MIT code license and are not automatically relicensed under MIT.
