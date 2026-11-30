# SWYNEX Task 2 - Exploratory Data Analysis

## Dataset
Cleaned Student Depression Detection Dataset from Task 1.
Overall, 26.9% of students are labelled as depressed.

## Tools
Python (pandas, matplotlib, seaborn), VS Code.

## Files
- `data/cleaned_student_depression.csv`: input data from Task 1
- `stats.py`: summary statistics and group wise depression rates
- `charts.py`: generates all charts
- `charts/`: output charts

## Key Insights

1. **Health condition shows an extreme split (anomaly).**
   Depression rate is 100% for Critical (634 students) and 0% for Good (1,162 students).
   A perfect split is unusual for real survey data. It may mean this column is closely
   tied to the depression label or the data is synthetic, so it should be treated
   carefully in any modelling.

2. **Single students have a much higher depression rate.**
   35.9% for Single vs 11.5% for In a Relationship and 13.2% for Complicated.

3. **Not having a friend circle is linked with higher depression.**
   34.3% without a friend circle vs 24.0% with one.

4. **Family background shows a gradient.**
   Upper class 17.6%, Middle class 27.7%, Lower Middle class 30.6%.

5. **Younger students (17-20) have a higher rate than mid-age groups.**
   33.8% for 17-20 vs 24.1% for 24-26. The 27-30 group has only 145 students,
   so its 31.7% is less reliable.

6. **Gender shows almost no difference.**
   Female 26.6% vs Male 27.3%.

7. **Numeric correlations with depression are weak.**
   CGPA (-0.10) and friend_circle (-0.10) are the strongest. Age, current semester
   and cost_without_study are close to zero.

## Note
These findings show association, not causation. Flagged rows from Task 1 (55 rows)
were kept in the analysis.