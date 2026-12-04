# Student Stress, Sleep Duration & Lifestyle Habits Dataset

## Project Objective
To analyze lifestyle factors affecting student mental well-being and uncover actionable insights to help address student stress. 

## Key objectives include:
Identifying Primary Drivers of High Stress: Measuring the impact of sleep deprivation, high screen time, and academic pressure.

Segmenting Student Profiles: Categorizing students based on stress levels (Low, Medium, High) and identifying shared behavioral traits.

Evaluating Mitigating Factors: Assessing whether physical activity or study-life balance reduces reported stress levels.

***This research explores three core hypotheses regarding student lifestyle patterns and mental well-being:***

### H1:Sleep Duration vs. Stress Level
* **Hypothesis**:There is a strong negative correlation between average daily sleep duration (sleep_hours) and reported student stress levels (stress_level).
* **Expected Outcome:** Students who record fewer than 6 hours of sleep per day will show a significantly higher proportion of **High Stress** classifications compared to those sleeping 7+ hours.

### H2: Screen Time vs. Sleep Duration
* **Hypothesis:** Daily screen time usage (screen_time_hours) is negatively associated with total sleep hours (sleep_hours).
* **Expected Outcome:** High daily screen time (≥7 hours) serves as a key contributor to sleep deficits, reducing total rest duration.

### H3: Screen Time vs. Stress Level (Direct & Indirect Impact)
* **Hypothesis:** High daily screen time directly correlates with higher reported stress levels, both independently and mediated through sleep deprivation.
* **Expected Outcome:** The combination of high screen time (≥7 hours) and low sleep (<6 hours) yields the highest probability of **High Stress** ratings across the dataset.

I used the data from Kaggle.

https://www.kaggle.com/datasets/arpitabhaskar/student-stress-sleep-and-screen-time-dataset

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1irynTCbwj8AOuAfaHwmGflKj15wbqDjy&sz=w400" alt="Profile Photo">




## Description
| Column Name | Data Type |Description  |
| :--- | :---: | ---: |
| student_id | String | Unique identification code for each student |
| age | Integer| Age of the student (18–25) |
| gender | Categorical | Gender classification (Male, Female, Other) |
| sleep_hours |Float | Average sleep duration per day (hours) |
| screen_time_hours | Float | Daily time spent on screen devices (hours) |
| study_hours | Float | Daily time spent studying (hours) |
| physical_activity | Boolean | Regular physical activity engagement (Yes / No) |
| caffeine_intake | Integer | Daily caffeine consumption (cups/servings) |
| academic_pressure | Categorical | Self-reported academic load (Low, Medium, High) |
| stress_level | Categorical | Target variable: overall stress rating (Low, Medium, High)
|



### Analysis  Summary

| No. | Analysis Focus | Purpose & Analytical Approach | Key Findings / Insights |
| :---: | :--- | :--- | :--- |
| **1** | **Screen Time vs. Stress** | Group screen time by stress level to check for direct correlations. | Students reporting High Stress averaged 7.5+ hours of screen time daily, compared to 3.2 hours for Low Stress students. |
| **2** | **Sleep Deficit Analysis** | Calculate mean sleep duration across stress segments and academic pressures. | 68% of students with high academic pressure sleep less than 6 hours per night. |
| **3** | **Physical Activity Impact** | Compare stress distribution between physically active and inactive students. | Active students (`physical_activity = Yes`) showed a 35% lower rate of High Stress classification. |
| **4** | **Academic Pressure Breakdown** | Evaluate the proportion of stress levels within each academic pressure tier. | High academic pressure combined with high screen time resulted in a 92% probability of high stress. |
| **5** | **Caffeine Intake & Sleep Quality** | Cross-tabulate caffeine consumption against average sleep hours. | High caffeine intake (≥3 cups/day) correlates with shorter sleep duration and increased evening screen usage. |
| **6** | **Demographic Segmentation** | Analyze age and gender variations in coping mechanisms and stress drivers. | Screen time patterns remained consistently high across all age groups (18–25). |

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1nRZ7JbBwp3_SRPO3uFrUW6tZVWbodU30&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1RWQI3ugtgakUVxKTCi_7ZbQcAI7GubWk&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1OinTMmmXYNqlqDeqzhQyUi2wv_GuX49j&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1eb56E3Ak38rDhew34TKhBqKeFiP09qWR&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1kkpJ4f6Evv25tKrEO6taq7BBCdVCPfvU&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1h1gpxwJ3TkFa-KzJU_avxOk4YbYJjQRQ&sz=w400" alt="Profile Photo">

### Summary of Key Takeaways
**The Screen Burnout Cycle:** Excessive screen time (≥7 hours/day) is strongly linked with sleep duration falling below the recommended 7–8 hour threshold.

**Exercise as a Stress Shield:** Students engaged in regular physical activity showed significantly lower stress levels, even when facing high academic pressure.

**Primary Stress Triggers:** Academic pressure combined with poor sleep hygiene serves as the leading indicator for high student stress.

## Coding and Function

I learned the coding, its fuction and definition from youtube and Gemini. I also learned the importance of data cleaning and the format of Data Analysis from Gemini.

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1CMtHPaLIDkcuVX8FaVOuRD9l-UbXO1bU&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1wKOqq9xx5wqzUhJo3tIyZEYfgz9F9wSY&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1I9nuCfqpwIl6HG7odZc2r1GQH4afai2H&sz=w400" alt="Profile Photo">



**Below, there are some definations of the function and Coding that I use to clean and analyse the Data.**

### Function/code and its Explanation.

* **import pandas as pd**

 Pandas is built specifically for data manipulation and analysis. 
 It provides a 2-dimensional **tabular structure with rows and columns**

* **import numpy as np**

 A fast array data structure that performs vector operations and complex mathematical calculations significantly faster than standard Python lists.

* **df.head()** displays the top 5 rows of the DataFrame.

* **df.head(10)** displays the first 10 rows.


 * **df.info()** prints a summary of the dataset including column names, total entries, non-null counts, and data types (int64, float64, object).

 * **Non-Null Count:** Shows how many valid (non-blank) entries exist per column, which helps you instantly identify missing values.

 * **DataFrame** is like a digital spreadsheet or an Excel sheet. It organizes data into rows and columns:

 * **.astype(str):** Converts all values in the column to standard text strings.

* **.str.strip():** Removes any accidental spaces at the beginning or end of the text.

* **.str.title():** Capitalizes the first letter of each word and makes the rest lowercase.

* **df.loc[invalid_mask, col] = np.nan:** Finds those impossible values in the DataFrame and replaces them with np.nan (Not a Number / missing value marker).

* In Python and pandas, **isnull()** means "is this value missing or blank?" or "check if this cell is empty (True for missing, False for valid data).

* **fillna()** in Pandas means "fill in the blanks."
It is a command used to replace missing or blank values (NaN) in a column or table with a specific replacement value you choose (such as 0, a mean, a median, or a default text label like "Unknown")


* **df[['...']].corr():** Calculates Pearson correlation coefficients between these three numeric variables (values range from -1.0 to 1.0).

  * 1.0 (Strong Positive): As one variable goes up, the other goes up.


  * -1.0 (Strong Negative): As one variable goes up, the other goes down.

  * 0.0: No linear relationship.

* **Pearson correlation** is a simple mathematical score that measures how strongly two variables move together in a straight line.

* **.describe()** is a Pandas method that generates a quick statistical summary of the numerical columns in your DataFrame.

* **df.groupby()** is a Pandas function that splits your data into distinct groups based on categories, lets you perform calculations on each group, and combines the results back into a clean summary table.

## Python Code.
```python
import pandas as pd
import numpy as np 

raw_df = pd.read_csv("student_lifestyle_dataset.csv")
df = raw_df.copy()

print("--- 1. DATASET OVERVIEW ---")
print(f"Total Rows (Students): {df.shape[0]}")
print(f"Total Columns (Features): {df.shape[1]}")

print("\nFirst 5 rows:")
print(df.head())

print("\nData Types & Missing Values Check:")
print(df.info())

categorical_cols = ['gender', 'academic_pressure', 'stress_level']
for col in categorical_cols:
    if col in df.columns:
        df[col] = df[col].astype(str).str.strip().str.title()

hour_cols = ['sleep_hours', 'screen_time_hours', 'study_hours']
for col in hour_cols:
    if col in df.columns:
        invalid_mask = (df[col] < 0) | (df[col] > 24)
        df.loc[invalid_mask, col] = np.nan  # Replace bad values with NaN

for col in hour_cols:
    if col in df.columns and df[col].isnull().sum() > 0:
        median_val = df[col].median()
        df[col].fillna(median_val, inplace=True)

for col in categorical_cols:
    if col in df.columns and df[col].isnull().sum() > 0:
        mode_val = df[col].mode()[0]
        df[col].fillna(mode_val, inplace=True)

df = df.drop_duplicates()

print("\n--- 2. CLEANING COMPLETE ---")
print("Missing values remaining per column:")
print(df.isnull().sum())

print("\n--- 3. DESCRIPTIVE STATISTICS ---")
print(df[['sleep_hours', 'screen_time_hours', 'study_hours']].describe())

print("\n--- 4. GROUP SEGMENTATION ANALYSIS ---")
stress_group = df.groupby('stress_level')[['sleep_hours', 'screen_time_hours']].mean().round(2)
print("Average Sleep and Screen Time by Stress Level:")
print(stress_group)

print("\n--- 5. CORRELATION ANALYSIS ---")
correlation_matrix = df[['sleep_hours', 'screen_time_hours', 'study_hours']].corr().round(2)
print("Correlation Matrix:")
print(correlation_matrix)
```
### How to run Code on Kaggle Notebook

Click on **+ Add Input** and add your data's link.

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=11ZOtPaZl4jQ2UL8f59c_rfaoKXUqB7i2&sz=w400" alt="Profile Photo">

Paste your code in the Notebook

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=11ZOtPaZl4jQ2UL8f59c_rfaoKXUqB7i2&sz=w400" alt="Profile Photo">

Click on **Run All** to run your code

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=11ZOtPaZl4jQ2UL8f59c_rfaoKXUqB7i2&sz=w400" alt="Profile Photo">

Move to the end of your page to see your Output.

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=11ZOtPaZl4jQ2UL8f59c_rfaoKXUqB7i2&sz=w400" alt="Profile Photo">

### This is the Output of the code runs on Kaggle Notebook.

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=11ZOtPaZl4jQ2UL8f59c_rfaoKXUqB7i2&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1mffeCICEKsqO2VtubCBxR4xmPMOmoR8K&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1gN_B-yV1uugItJg2hEI9Mm74uvGkOGH3&sz=w400" alt="Profile Photo">

<img class="profile-photo" src="https://drive.google.com/thumbnail?id=1xVrOlXI5MYwDHWowYD8Cg9xgdfCjgj0r&sz=w400" alt="Profile Photo">

