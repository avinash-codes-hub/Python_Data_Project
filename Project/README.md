# Data Job Market Analysis: India

An exploratory data analysis of the data job market in India, with a focus on **Data Analyst** roles. The project looks at where the jobs are, which companies are hiring, what skills employers ask for, how skills relate to pay, and how skill demand moved month to month through 2023.

## Table of Contents

- [Objectives](#objectives)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Analysis and Key Findings](#analysis-and-key-findings)
- [Getting Started](#getting-started)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [Author](#author)

## Objectives

1. Find which Indian cities and companies post the most Data Analyst jobs.
2. Identify the most in-demand skills for Data Analysts, Data Engineers and Data Scientists in India.
3. Compare salary distributions across data-related job titles.
4. Understand the relationship between a skill's popularity and the salary attached to it.
5. Track how demand for the top skills changed across 2023.

## Dataset

- **Source:** [`lukebarousse/data_jobs`](https://huggingface.co/datasets/lukebarousse/data_jobs) on Hugging Face (job postings scraped from Google, 2023).
- **Scope:** Most notebooks filter to `job_country == 'India'`, and several narrow further to `job_title_short == 'Data Analyst'`.

## Tech Stack

| Purpose | Library |
| --- | --- |
| Data loading | `datasets` (Hugging Face) |
| Data wrangling | `pandas` |
| Visualisation | `matplotlib`, `seaborn`, `adjustText` |
| Environment | Jupyter Notebook |

## Project Structure

```
.
├── notebooks/
│   ├── EDA_Intro.ipynb                 # Locations, companies, work-from-home / degree / insurance
│   ├── Skills_Demand.ipynb             # Top skills per job title
│   ├── Salary_Analysis.ipynb           # Salary distribution by job title
│   ├── Job_Postings_Vs_Salary.ipynb    # Skill popularity vs median salary
│   └── Skill_trend.ipynb               # Monthly skill trends in 2023
├── images/                             # Chart images used in this README
└── README.md
```

## Analysis and Key Findings

### 1. Where is Data Analyst demand?

![Job demand by location](Images/Job%20Demand%20in%20Data%20Analyst%20%28India%29%20-%20barchart.png)

- Among named cities, **Hyderabad (Telangana) leads with 1,289 postings**, well ahead of **Bengaluru (355)**, Mumbai (133), Pune (119), Gurugram (108) and Chennai (106).
- Many postings use broad locations such as "India" (2,056) and "Anywhere" (1,052), so city-level counts are a lower bound.

```python
plt.figure(figsize=(12, 8))
sns.barplot(data=df_loc_count, x='count', y='job_location', hue='count', legend=False)
plt.title("Job Demand in Data Analyst (India)", fontsize=13, fontweight='bold')
plt.ylabel('Job Location')
plt.xlabel('Job Count')
for i, value in enumerate(df_loc_count['count']):
    plt.text(value, i, f'{value: ,.0f}')
sns.despine()
plt.show()
```

### 2. Who is hiring?

![Top hiring companies](Images/Count%20of%20Data%20Analyst%20jobs%20in%20India%20-%20barchart.png)

- Top posters: **SAZ India (100)**, **S&P Global (93)**, Prometrics Solutions (72), PepsiCo (58) and Maxgen Technologies (57).
- "JPMorgan Chase & Co." (53) and "JP Morgan Chase" (51) are the same employer under two spellings, so the combined total is higher.
- "Confidential" (82) is an undisclosed employer, not a single company.

```python
plt.figure(figsize=(12, 8))
sns.barplot(data=job_demand, x='count', y='company_name', hue='count', legend=False)
plt.title('Count of Data Analyst Job Postings in India', fontsize=14, fontweight='bold')
for i, value in enumerate(job_demand['count']):
    plt.text(value, i, f'{value: ,.0f}')
plt.xlabel('Number of Job Postings')
plt.ylabel('')
sns.despine()
plt.tight_layout()
plt.show()
```

### 3. Job benefits and requirements

![Work from home, degree and health insurance](Images/Pie%20Chart%20-%20piechart.png)

Across the full dataset (not filtered to India):

- **8.9%** of postings are work-from-home.
- **30.6%** do not mention a degree requirement.
- **11.0%** mention health insurance.

```python
df_dict = {
    'job_work_from_home': 'Job Work From Home',
    'job_no_degree_mention': 'No Degree Mention Required',
    'job_health_insurance': 'Health Insurance Provided'
}

fig, ax = plt.subplots(1, 3, figsize=(15, 5))
for i, (column, job_title) in enumerate(df_dict.items()):
    df[column].value_counts().plot(
        kind='pie', startangle=90, autopct='%1.1f%%',
        ax=ax[i], title=job_title, fontsize='15', labels=['False', 'True']
    )
    ax[i].set_title(job_title, fontweight='bold', fontsize=15)
    ax[i].set_ylabel("")
plt.tight_layout()
plt.show()
```

### 4. Most in-demand skills by role

![Top 5 skills by job title in India](Images/Top%205%20Demand%20Skills%20by%20Job%20Title%20in%20India%20-%20bar%20chart.png)

| Role | Top 5 skills (share of skill mentions) |
| --- | --- |
| Data Analyst | SQL (13.4%), Python (9.4%), Excel (9.0%), Tableau (7.1%), Power BI (5.5%) |
| Data Engineer | SQL (10.1%), Python (9.0%), Spark (5.6%), AWS (5.5%), Azure (5.3%) |
| Data Scientist | Python (13.1%), SQL (9.0%), R (6.1%), AWS (3.7%), Tableau (3.4%) |

- **SQL and Python** appear in the top two for every role.
- Analysts lean on **BI and spreadsheet tools**, engineers on **big-data and cloud tools**, and scientists on **Python and R**.

```python
fig, ax = plt.subplots(len(job_titles), 1, figsize=(10, 8))

for i, job_title in enumerate(job_titles):
    plot = df_merged[df_merged['job_title_short'] == job_title].head(5)

    sns.barplot(data=plot, x='tot_pct', y='job_skills', hue='tot_pct', ax=ax[i], legend=False)

    for j, value in enumerate(plot['tot_pct']):
        ax[i].text(value + 0.1, j, f'{value:.1f}%', va='center')

    ax[i].set_title(job_title, fontsize=12, fontweight='bold')
    ax[i].set_ylabel('')

    if i != len(job_titles) - 1:
        ax[i].set_xticks([])
        ax[i].set_xlabel('')
    else:
        ax[i].set_xlabel('Percentage of Job Postings (%)', fontsize=12)

    ax[i].tick_params(axis='both', labelsize=10)
    ax[i].set_xlim(0, 15)

plt.suptitle('Top 5 Demand Skills by Job Title in India', fontsize=14, fontweight='bold')
sns.despine()
plt.tight_layout()
plt.show()
```

### 5. Salary by job title

![Salary distribution by job title](Images/Job%20title%20salary%20analysis%20-%20box%20plot.png)

- Compares annual average salary (USD) for the six most common titles in India that report salary.
- **Data Scientist, Data Engineer and Machine Learning Engineer** roles show higher and wider salary ranges than **Data Analyst** and **Software Engineer** roles.
- Data Analyst salaries cluster around roughly $70k to $110k, with one extreme outlier near $650k.

```python
plt.figure(figsize=(10, 8))
sns.boxplot(data=df_DA_IN_top6, y='job_title_short', x='salary_year_avg', order=job_order)

ax = plt.gca()
ax.xaxis.set_major_formatter(FuncFormatter(lambda x, pos: f'${x / 1000:.0f}k'))

plt.ylabel('')
plt.xlabel('Median Salary')
plt.title('Job Title Salary Analysis', fontsize=15, fontweight='bold')
plt.show()
```

### 6. Skill popularity vs median salary for Data Analysts

![Median salary vs skill share](Images/Salary%20Vs%20Job%20Postings.png)

- **SQL, Excel and Python** are the most common skills but sit mid-range on pay (about $96k to $98k).
- **Spark, Power BI and Tableau** are less common but pay more (about $108k to $111k).
- **R, Oracle and AWS** sit at the bottom (about $79k) among the top 10 skills.

```python
plt.figure(figsize=(10, 8))
sns.scatterplot(data=df_DA_IN_Pivot, x='skills_pct', y='median_salary', legend=False)

texts = []
for i, skill in enumerate(df_DA_IN_Pivot.index):
    texts.append(
        plt.text(df_DA_IN_Pivot['skills_pct'].iloc[i],
                 df_DA_IN_Pivot['median_salary'].iloc[i], skill)
    )
adjust_text(texts, arrowprops=dict(arrowstyle='->', color='gray'))

ax = plt.gca()
ax.yaxis.set_major_formatter(FuncFormatter(lambda y, pos: f'${int(y / 1000)}k'))
ax.xaxis.set_major_formatter(PercentFormatter(decimals=0))

sns.despine()
plt.ylabel("Medium Salary", fontsize=10)
plt.xlabel("Skills Percentage(%)", fontsize=10)
plt.title("Medium Salary Vs Job Postings Percentage", fontsize=12, fontweight='bold')
plt.tick_params(axis='both', labelsize=10)
plt.show()
```

### 7. Skill trends through 2023

![Monthly skill trends in 2023](Images/Skills%20Trend%20in%202023%20-%20line%20plot.png)

- **SQL leads every month**, peaking in November at roughly 360 postings.
- All top skills (SQL, Python, Excel, Tableau, Power BI) dip in **May** and climb through the second half of the year.
- There is a shared dip in **October** followed by a strong November.

```python
plt.figure(figsize=(10, 8))
df_top_skills = df_skills_pivot.iloc[:, :5]

sns.lineplot(data=df_top_skills, marker='o', linewidth=2, dashes=False, legend=False)

for i in range(5):
    plt.text(11.2, df_top_skills.iloc[-1, i], df_top_skills.columns[i])

sns.despine()
plt.tick_params(axis='both', labelsize=12)
plt.title('Treanding Skills in 2023', fontsize=15, fontweight='bold')
plt.xlabel("2023", fontsize=12)
plt.ylabel('No of Job Postings', fontsize=12)
plt.show()
```

### Takeaways

- Learn **SQL first**. It is the most requested skill for analysts, engineers and scientists in India.
- Add **Python** and a **BI tool**. Power BI and Tableau are associated with higher median pay than Excel for analysts.
- Hyderabad and Bengaluru are the strongest city-level markets, and hiring volume picks up in the second half of the year.

## Getting Started

```bash
git clone <your-repo-url>
cd <your-repo-name>
pip install datasets pandas matplotlib seaborn adjustText jupyter
jupyter notebook
```

Open any notebook in `notebooks/` and run all cells. The dataset downloads automatically through `load_dataset('lukebarousse/data_jobs')`. The full data preparation code for each chart is in its notebook.

## Limitations

- **Sparse salary data.** Only a fraction of postings report `salary_year_avg`, so salary charts rest on small samples and are sensitive to outliers.
- **Percentages are shares of skill mentions.** Skills are expanded with `explode()`, so denominators count skill mentions rather than unique postings.
- **Salary currency.** Salary values are annual averages in USD, not converted to INR.
- **Location granularity.** Many postings are tagged only as "India" or "Anywhere", and company names are not deduplicated.
- **Single year.** The trend analysis covers 2023 only.

## Future Work

- Normalise company names and merge duplicate spellings.
- Convert salaries to INR and compare India against other countries.
- Break down skill demand by city.
- Build an interactive dashboard (Power BI, Tableau or Streamlit).

## Author

**<Your Name>**
[LinkedIn](<https://www.linkedin.com/in/avinashreddysadda/>) · [GitHub](<https://github.com/avinash-codes-hub>)

Dataset credit: [Luke Barousse](https://huggingface.co/datasets/lukebarousse/data_jobs).
