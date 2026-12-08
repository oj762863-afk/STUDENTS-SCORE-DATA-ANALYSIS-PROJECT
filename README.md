# STUDENTS-SCORE-DATA-ANALYSIS-PROJECT
Student Performance Data Analysis
Project Overview
An exploratory data analysis (EDA) of student assessment performance
using demographic, household, study-habit, and test-preparation
variables. The analysis examines score distributions, relationships
between subjects, missing data, and differences across selected student
groups.
Objectives
- Summarize performance in Mathematics, Reading, and Writing.
- Explore relationships between the three subject scores.
- Compare average scores across selected demographic and background
  categories.
- Examine study-hour and test-preparation patterns.
- Review missing values and other data-quality considerations.
Tools & Libraries
- Python
- pandas
- NumPy
- Matplotlib
- Seaborn (used in the supplied notebook)
- Jupyter Notebook
Dataset
- File: Expanded_data_with_more_features.csv
- Records: 30,641
- Analytical variables: 15, after excluding the exported
  Unnamed: 0 index column
- Assessment subjects: Mathematics, Reading, and Writing
The dataset includes fields such as Gender, EthnicGroup, ParentEduc,
LunchType, TestPrep, ParentMaritalStatus, PracticeSport, IsFirstChild,
NrSiblings, TransportMeans, and WklyStudyHours, along with the three
subject scores.
Data Cleaning
- Excluded Unnamed: 0, which behaves like an exported row/index
  column rather than a student attribute.
- Trimmed whitespace in WklyStudyHours.
- Retained missing values for transparent reporting; no records were
  imputed.
- Did not delete outliers.
- The supplied CSV already used the study-hour categories < 5,
  5 - 10, and > 10, so no category replacement was needed.
The report records 13,901 missing cells (3.02% of analytical cells). The
highest missing-value rates were in TransportMeans (10.23%),
ParentEduc (6.02%), and EthnicGroup (6.01%). All three subject-score
columns were complete.
EDA Questions
- How do the average scores compare across Mathematics, Reading, and
  Writing?
- What do the score distributions and summary statistics show?
- How strongly are the three subject scores correlated?
- How do average scores vary across gender and parental-education
  categories?
- How do scores compare across weekly study-hour categories and
  test-preparation status?
- What patterns appear across lunch, sports-practice, and transport
  categories?
- Which variables contain missing values, and how extensive is the
  missingness?
Key Findings
- Subject averages: Reading had the highest mean score (69.38),
  followed by Writing (68.42) and Mathematics (66.56). The overall
  mean of the three subject scores per student was 68.12.
- Score relationships: Reading and Writing had the strongest
  correlation (Pearson r = 0.953). Mathematics correlated with Reading
  at 0.818 and Writing at 0.807.
- Weekly study hours: The reported > 10 study-hour category had
  the highest composite average (69.61), compared with 68.39 for
  5 - 10 and 66.62 for < 5.
- Test preparation: Students in the completed category had a
  composite average of 72.66, compared with 65.70 for none.
- Parental education: The master's-degree category had the highest
  subject averages among the parental-education categories shown in
  the report.
- Missing data: Missingness was concentrated in several
  explanatory variables; the three subject scores had no missing
  values.
These are descriptive findings. The analysis does not establish that
study time, test preparation, parental education, or other background
characteristics cause differences in scores.
Conclusion
The analysis describes student performance across three subjects and
identifies a strong relationship between Reading and Writing scores. It
also highlights score differences across study and preparation
categories, alongside missing data in several background variables. The
results are exploratory and associational, not causal. Group comparisons
should be interpreted with their sample sizes, missing-data handling,
and the report's stated limitations in mind.
Limitations
The source report notes that the dataset has no data dictionary,
sampling design, school identifiers, time dimension, or assessment
metadata. Some categorical variables contain missing values, and the
analysis does not use a causal identification strategy.
