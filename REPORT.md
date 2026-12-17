# Employee sentiment analysis report

The notebook labels message bodies with TextBlob using ±0.05 thresholds. The data-quality table, sentiment bar chart, monthly counts and message length table document the exploratory analysis. Monthly sender scores sum +1 for positive, 0 for neutral and −1 for negative. The ranking tables keep up to three senders in each direction and use alphabetical sender order to break ties.

A second analysis counts negative messages across the current and previous 29 UTC dates. The threshold table gives the earliest date reaching four and the maximum 30-day count for each qualifying sender. The threshold describes message data and does not estimate actual attrition.

The linear regression uses volume and average message length from each employee-month to estimate that month's score. Evaluation holds out the latest months and compares MAE, RMSE and R² against a training-mean baseline. Interpret coefficients as associations. Use a manually reviewed labeled sample to validate sentiment quality before drawing conclusions about language or engagement.

## Results from the supplied CSV

### Input validation

```text
          dtype  missing
Subject  object        0
body     object        0
date     object        0
from     object        0

2,191 source rows, 30 excluded, 10 senders.
Date range: 2010-01-01 to 2011-12-31.
```

### Exploration

```text
           messages
sentiment          
Negative        233
Neutral         776
Positive       1152

<Figure size 640x480 with 1 Axes>

<Figure size 1100x400 with 1 Axes>

Most common label: Positive (53.3%).
Highest message volume: 2011-04.

           median  mean  max
sentiment                   
Negative     29.0  40.0  165
Neutral      15.0  24.7  172
Positive     42.0  54.2  188
```

### Monthly rankings

```text
      month list_name employee  score
0   2010-01  Positive     E006      8
1   2010-01  Positive     E002      5
2   2010-01  Positive     E003      5
3   2010-02  Positive     E001      8
4   2010-02  Positive     E004      8
..      ...       ...      ...    ...
72  2010-07  Negative     E005     -1
73  2010-07  Negative     E010     -1
74  2011-01  Negative     E006     -1
75  2011-03  Negative     E010     -2
76  2011-05  Negative     E008     -1

[77 rows x 4 columns]

<Figure size 640x480 with 1 Axes>
```

### Rolling threshold

```text
  employee first_threshold_date  max_negative_in_30_days
0     E001           2010-11-17                      5.0
1     E003           2010-04-15                      5.0
2     E004           2010-06-18                      5.0
3     E005           2010-02-26                      5.0
4     E007           2010-11-25                      5.0
5     E008           2011-03-22                      4.0
6     E009           2011-01-01                      4.0
7     E010           2010-07-06                      5.0

<Figure size 640x480 with 1 Axes>
```

### Regression evaluation

```text
                 MAE   RMSE     R²
Regression     1.231  1.515  0.676
Training mean  2.310  2.698 -0.028

               coefficient
messages          0.394137
average_words     0.015666

Trained through 2011-07, tested 2011-08 through 2011-12.
Lower MAE: Regression

<Figure size 640x480 with 1 Axes>
```
