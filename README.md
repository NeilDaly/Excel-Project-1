# Excel Salary Dashboard

![Dashboard Landing Page](/Images/Full%20Dashboard.png)

## Introduction
The idea behind this project was to create a dashboard for data-related jobs and their salaries. It is designed to help and guide job seekers in researching compensation for their desired roles, ensuring they are being adequately paid.

The data used in this project comes from an Excel course I followed. It provides a foundation for analyzing data using this powerful and accessible tool. The dataset includes detailed information on job titles, salaries, locations, and essential skills, all of which are visualized in this dashboard.

### Excel Skills Utilized
The following Excel skills were used for this analysis:
- Charts
- Formulas and Functions
- Data Validation

### Data Jobs Dataset
The dataset used in this project comes from real-world data science job listings from 2023. It provides a foundation for data analysis in Excel and includes the following detailed information:
- Job Titles
- Salaries
- Locations
- Skills

## Dashboard Build

### Charts
The charts used in the dashboard are as follows:
### Data Science Job Salaries – Bar Chart

![Job Title Bar](/Images/Job%20Title%20Bar.png)

- **Excel Features:** Utilized the Bar Chart utility, ensuring salary values were formatted correctly. The layout was kept clear and concise.
- **Design Choice:** Horizontal bar chart for easy visual comparison of median salaries.
- **Data Organization:** Job titles were sorted in descending order by salary. This improved readability.
- **Insights Gained:** Allows for quick identification of salary trends. Shows that senior and engineering roles tend to pay more than analyst positions.

### Country Median Salaries – Map Chart

![Map](/Images/Map%20Chart.png)

- **Excel Features:** Used Excel's Map Chart feature to plot median salaries globally.
- **Design Choice:** A color-coded map provides an intuitive, easy-to-read representation of salary levels across regions.
- **Data Representation:** Displays the median salary for each country with available data.
- **Visual Enhancement:** Improves readability and gives an immediate geographic understanding of salary trends.
- **Insights Gained:** Highlights global salary disparities and identifies regions with higher or lower compensation.

### Formulas and Functions

**Median Salary by Job Titles**

```
=MEDIAN(
  IF(
    (jobs[job_title_short]=A2)*
    (jobs[job_country]=country)*
    (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
  )
)
```

- **Multi-Criteria Filtering:** Filters by Job Title, Country, and Schedule Type, while ignoring blank salary entries.
- **Array Formula:** Uses the `MEDIAN()` function with a nested `IF()` statement to evaluate the data array.
- **Tailored Insights:** Provides specific salary insights by region and schedule type for each job title.
- **Formula Purpose:** This formula populates the table below, returning the median salary based on the selected Job Title, Type, and Country.

**Background Table**

![Background job_title](/Images/job_title_short%20background%20table.png)

**Dashboard Implementation**

*Show a portion of the Dashboard here*
![Job Title + KPI](/Images/job_title%20with%20KPI.png)

**Count of Schedule Type**
```
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```

- **Unique List Generation:** The formula below uses the `FILTER()` function to exclude entries containing "and" or commas. It also removes zero values.
- **Formula Purpose:** Populates a table that displays a unique list of job schedule types.

**Background Table**

![Schedule Type Background](/Images/schedule%20type%20background%20table.png)

**Dashboard Implementation**

![Schedule + KPI](/Images/schedule%20with%20KPI.png)

### Data Validation
**Filtered List**
- **Enhanced Data Validation:** A filtered list is implemented as a data validation rule under the **Job Title**, **Country**, and **Type** options in the Data tab. This ensures:
    - User input is limited to predefined, validated schedule types.
    - Inaccurate or invalid entries are prevented.
    - Overall dashboard functionality is improved.

## Conclusion
This dashboard was created to provide insights into salary trends across various data-related career paths. Using data from the Excel course I completed, this dashboard allows me to make informed decisions about which career direction to pursue. It helps explore how location and job type influence offered salaries through Excel’s analytical capabilities.