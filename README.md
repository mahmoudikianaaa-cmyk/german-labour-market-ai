# The German Labour Market in the Age of AI

### A Data-Driven Career Decision Analysis | 2021–2025

**Author:** Kiana Mahmoudi  
**Program:** Data Analytics Bootcamp — WBS Coding School  
**Project:** Final Capstone Project | December 2026

---

## Project Overview

Artificial intelligence is transforming the way people work, making career decisions increasingly complex.

This project explores the German labour market between 2021 and 2025, combining historical employment data, salary information, job market competition and generative AI exposure.

The objective is to support students, graduates and career changers in making informed, data-driven career decisions.

## Project Deliverables

- [Interactive Tableau Dashboards](https://public.tableau.com/app/profile/kiana.mahmoudi/viz/TheGermanLabourMarketintheAgeofAI20212025/LabourMarketOverview)
- [Final Project Presentation](./presentation/)
- [Python and SQL Analysis Notebooks](./notebooks/)

## Research Questions

- How have employment and reported vacancies changed between 2021 and 2025?
- Which occupational groups offer higher salaries?
- Which occupational groups have lower job market competition?
- How does generative AI exposure differ across occupations?
- Is AI exposure associated with labour market indicators?

## Occupational Groups

| KldB Code | Occupational Group |
|---|---|
| 434 | Software Development and Programming |
| 713 | Business Organisation and Strategy |
| 722 | Accounting and Controlling |
| 813 | Nursing and Healthcare |
| 921 | Advertising and Marketing |

## Data Sources

### Federal Employment Agency (BA)

Official German labour market statistics covering 2021–2025.

- Employment
- Gross monthly median salaries
- Reported vacancies
- Unemployment
- Job seekers
- Vacancy duration

[BA Occupational Statistics](https://statistik.arbeitsagentur.de/DE/Navigation/Statistiken/Interaktive-Statistiken/Berufe-auf-einen-Blick/Berufe-auf-einen-Blick-Anwendung-Nav.html)

### International Labour Organization (ILO)

Generative AI occupational exposure data published in 2025 by Gmyrek et al.

[ILO GenAI Exposure Dataset](https://github.com/pgmyrek/2025_GenAI_scores_ISCO08)

### Occupational Classification Mapping

Official KldB–ISCO mapping was used to connect German occupational groups with international AI exposure classifications.

[Official Classification Mapping](https://statistik.arbeitsagentur.de/DE/Navigation/Grundlagen/Klassifikationen/Klassifikation-der-Berufe/KldB2010-Fassung2020/Arbeitsmittel/Arbeitsmittel-Nav.html)

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Data cleaning, transformation and analysis |
| Pandas | Data manipulation and integration |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| SQL | Database queries and analytical validation |
| SQLite | Relational database management |
| Google Colab | Notebook development |
| Tableau Public | Interactive dashboards |
| GitHub | Documentation and version control |

## Methodology

1. Data collection from official sources
2. Data inspection and quality validation
3. Data cleaning and transformation
4. Occupational classification mapping
5. Data integration
6. Feature engineering
7. Exploratory data analysis
8. Pearson and Spearman correlation analysis
9. SQL analysis and cross-validation
10. Career comparison
11. Interactive dashboard development

The final integrated dataset contains 25 observations across five occupational groups and five years.

High AI exposure is defined as the percentage of distinct mapped ISCO occupations classified in ILO exposure gradients 3 and 4, with equal weighting.

## Repository Structure

```text
german-labour-market-ai/
│
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   └── 04_sql_analysis.ipynb
│
├── presentation/
│   └── Final presentation PDF
│
├── .gitignore
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the notebooks in Google Colab or Jupyter Notebook.
3. Obtain the required datasets from the official sources listed above.
4. Configure the dataset paths for your environment.
5. Install the required Python libraries.
6. Run the notebooks in numerical order.

### Required Python Libraries

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

SQLite is available through Python's built-in `sqlite3` module.

### Data Availability

The original datasets and exported analytical files are not included in this public repository pending confirmation of redistribution permissions.

The notebooks were developed using Google Colab and Google Drive. Local execution requires adapting the file paths and recreating the original data folder structure.

The published notebooks have not been independently rerun in a fresh environment.

## Key Findings

### Career Comparison — 2025

| Occupational Group | Median Monthly Salary | Job Seekers per 100 Vacancies* | High AI Exposure Share |
|---|---:|---:|---:|
| Software Development | €6,232 | 1,423 | 66.67% |
| Business Organisation | €5,898 | 876 | 25.00% |
| Accounting and Controlling | €5,289 | 485 | 60.00% |
| Advertising and Marketing | €5,030 | 1,391 | 71.43% |
| Nursing and Healthcare | €4,521 | 283 | 0.00% |

*Vacancies exclude temporary agency work in the competition indicator. Salaries are gross monthly medians.

### Employment and Vacancies

Between 2021 and 2025, software development employment increased by approximately 24%, while reported vacancies decreased by almost 50%.

Employment growth does not necessarily translate into increasing job opportunities.

### Salary and Job Market Competition

Software development offers the highest median salary among the selected occupational groups, but also has the highest job seeker-to-vacancy ratio.

Nursing and healthcare has the lowest job market competition among the five groups.

### AI Exposure and Competition

Advertising and marketing has the highest share of mapped occupations with high AI exposure.

The exploratory Pearson correlation between high AI exposure share and job market competition is **+0.725**.

This positive association is based on five occupational groups and does not establish causation.

AI exposure should not be interpreted as the probability of job loss.

## SQL Analysis

SQLite and SQL were used to complement the Python analysis.

The SQL analysis includes:

- Occupational group comparisons
- Historical growth calculations
- Career indicator rankings
- Cross-validation of Python results

The Python and SQL historical growth calculations matched within rounding tolerance across all five occupational groups.

## Interactive Tableau Dashboards

Three interactive dashboards were developed to make the analytical findings accessible.

### 1. Labour Market Overview

- Salary trends
- Employment trends
- Reported vacancy trends
- Unemployment trends
- Interactive occupational filtering

### 2. AI Exposure & Labour Market Impact

- AI exposure distribution
- High AI exposure comparison
- Relationship between AI exposure and job market competition

### 3. Career Decision Support

- Occupational comparison
- Salary versus job market competition
- Interactive career indicators
- Key career insights

### [Explore the Live Tableau Dashboards](https://public.tableau.com/app/profile/kiana.mahmoudi/viz/TheGermanLabourMarketintheAgeofAI20212025/LabourMarketOverview)

## Limitations

- The analysis covers only five occupational groups.
- AI exposure data represents a 2025 snapshot.
- Correlation does not imply causation.
- Reported vacancies do not represent the entire labour market.
- AI exposure shares are not weighted by employment size.
- AI exposure measures potential exposure to generative AI, not actual job displacement.

## Future Research

- Expand the analysis to additional occupational groups.
- Investigate demand for specific professional skills.
- Include regional labour market differences.
- Explore future changes in AI exposure when comparable data becomes available.

## Conclusion

Higher salaries do not necessarily mean better job opportunities, and employment growth does not always mean increasing vacancies.

AI exposure varies considerably across occupational groups and does not necessarily mean job loss.

Career decisions should consider salary, job opportunities, competition and AI exposure together.

**The best career decisions are informed by multiple factors, not a single indicator.**

## Author

**Kiana Mahmoudi**

Data Analytics Bootcamp — WBS Coding School

December 2026

---

*This project was developed as a final capstone project at WBS Coding School using official labour market and occupational AI exposure data.*
