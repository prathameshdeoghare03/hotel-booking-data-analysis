# 🏨 Hotel Booking Demand Analysis – Exploratory Data Analysis (EDA)

An individual Data Science portfolio project focused on analyzing hotel booking data using Python. This project explores booking patterns, customer behavior, cancellation trends, seasonal variations, and room pricing through Exploratory Data Analysis (EDA).

## 📌 Problem Statement

The hospitality industry needs to understand customer booking behavior, cancellation patterns, seasonal demand, and pricing trends to improve business planning and occupancy management.

This project analyzes hotel booking data to identify patterns and meaningful insights. It explores factors such as hotel type, customer type, lead time, arrival month, average daily rate (ADR), and booking cancellations.

The project focuses on Exploratory Data Analysis and does not involve machine learning model training or prediction.

## 🎯 Project Objectives

- Understand the structure and characteristics of hotel booking data.
- Identify and handle missing values and duplicate records.
- Inspect and correct data types.
- Perform statistical analysis and summary statistics.
- Analyze numerical and categorical variables.
- Explore booking cancellation patterns.
- Study relationships between hotel type, customer type, pricing, and cancellations.
- Identify and investigate potential outliers.
- Analyze monthly booking trends and seasonal variations.
- Generate meaningful business insights using visualizations and cross-tabulations.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Interactive analysis environment

## 📂 Project Structure

```text
EDA/
│
├── hotel_bookings.csv
├── hotel_booking_analysis.ipynb
└── README.md
```

- `hotel_bookings.csv` – Original hotel booking dataset.
- `hotel_booking_analysis.ipynb` – Jupyter Notebook containing the complete EDA workflow.
- `README.md` – Project documentation.

## 📊 Dataset Information

- **Dataset Name:** Hotel Booking Demand
- **Source:** [Kaggle – Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Original Records:** 119,390
- **Number of Columns:** 32
- **Cleaned Records:** 87,396
- **Target Variable:** `is_canceled`

The dataset contains hotel booking information for two types of hotels:

- City Hotel
- Resort Hotel

It includes information about arrival dates, length of stay, customer details, booking channels, room types, pricing, and reservation status.

### Target Variable

The `is_canceled` column represents booking cancellation status:

- `0` – Booking not canceled
- `1` – Booking canceled

## 🔍 EDA Workflow

The notebook is organized into 10 major parts.

### 1. Dataset Loading and Understanding
- Import required Python libraries.
- Load the dataset using Pandas.
- Inspect the first and last records.
- Check dataset dimensions and column names.
- Understand data types and descriptive statistics.

### 2. Data Exploration
- Examine column names and data types.
- Identify missing values.
- Check duplicate records.
- Explore unique values in categorical columns.

### 3. Data Cleaning
- Standardize column names to lowercase.
- Handle missing values.
- Remove duplicate records.
- Convert `reservation_status_date` into datetime format.
- Convert `children` into integer format.
- Verify the cleaned dataset.

### 4. Statistical Analysis
- Generate descriptive statistics.
- Examine numerical variables.
- Analyze cancellation counts and percentages.
- Understand the distribution of the target variable.
- Create a correlation heatmap.

### 5. Univariate Analysis
- Hotel type distribution.
- Customer type distribution.
- Lead time distribution.
- Average Daily Rate (ADR) distribution.
- Monthly booking distribution.

### 6. Bivariate Analysis
- Hotel type versus cancellation.
- Customer type versus cancellation.
- Lead time versus cancellation.
- ADR versus hotel type.
- Arrival month versus cancellation.

### 7. Multivariate Analysis
- Customer type, cancellation, and hotel type.
- Monthly average ADR by hotel type.
- Correlation between numerical variables.
- Special requests versus booking cancellation.

### 8. Outlier Analysis
- Identify potential outliers using boxplots.
- Apply the Interquartile Range (IQR) method.
- Investigate unusual ADR values.
- Examine unusually high adult counts.
- Decide whether potential outliers should be retained or treated.

Potentially valid records are retained rather than automatically removed.

### 9. Cross-tabulation and Business Insights
- Hotel type versus cancellation.
- Customer type versus cancellation.
- Cancellation percentages.
- Average ADR by hotel type.
- Average ADR by customer type.
- Monthly bookings by hotel type.
- Monthly cancellation rates.

### 10. Final Conclusion

Summarize the important findings from the analysis and explain how EDA can help hotels understand booking behavior, cancellation patterns, pricing, and seasonal demand.

## 🧹 Data Cleaning Summary

The dataset initially contained:

- 119,390 rows
- 32 columns
- Missing values in `children`, `country`, `agent`, and `company`
- 31,994 duplicate rows

The following cleaning operations were performed:

- Missing `company` values were replaced with `0`.
- Missing `agent` values were replaced with `0`.
- Missing `country` values were replaced with `'Unknown'`.
- Missing `children` values were replaced with `0`.
- Duplicate records were removed.
- Column names were standardized.
- Selected columns were converted to appropriate data types.

### Final Dataset

- **Rows:** 87,396
- **Columns:** 32
- **Missing Values:** 0
- **Duplicate Rows:** 0

The original CSV file remains unchanged. Cleaning operations are performed on the DataFrame inside the notebook.

## 📈 Key Business Insights

- The overall booking cancellation rate is **27.49%**.
- Approximately **72.51%** of bookings were not canceled.
- City Hotels have a cancellation rate of **30.04%**.
- Resort Hotels have a cancellation rate of **23.48%**.
- Transient customers have the highest cancellation rate at **30.11%**.
- Group customers have the lowest cancellation rate at **9.93%**.
- August has the highest booking volume for both hotel types.
- August has the highest monthly cancellation rate at **32.18%**.
- November has the lowest monthly cancellation rate at **21.10%**.
- City Hotels have a higher average ADR (**110.99**) than Resort Hotels (**99.03**).

These findings describe patterns in the dataset and do not establish cause-and-effect relationships.

## 📦 Outlier Handling

Potential outliers were identified using boxplots and the IQR method.

Unusual ADR values and high adult counts were investigated. Some extreme values may represent valid group bookings or unusual reservations.

Therefore, potentially valid records were retained instead of automatically deleting or clipping all outliers.

## 🚀 How to Run the Project

### 1. Download the Dataset

Download the dataset from:

[Hotel Booking Demand – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

### 2. Set Up the Project Folder

Keep the following files in the same folder:

```text
EDA/
├── hotel_bookings.csv
├── hotel_booking_analysis.ipynb
└── README.md
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `hotel_booking_analysis.ipynb` and execute the cells from top to bottom.

**Note:** Ensure that the CSV filename in the notebook matches the actual dataset filename. The current loading statement is:

```python
df = pd.read_csv('Hotel_bookings.csv')
```

If your CSV has a different filename, update the code accordingly.

## 🧠 Key Learning Outcomes

Through this project, I practiced:

- Loading and understanding real-world datasets.
- Data cleaning and preprocessing using Pandas.
- Handling missing values and duplicate records.
- Working with numerical and categorical variables.
- Performing descriptive statistical analysis.
- Creating visualizations using Matplotlib and Seaborn.
- Conducting univariate, bivariate, and multivariate analysis.
- Detecting and investigating potential outliers.
- Using cross-tabulations and groupby operations.
- Interpreting data and communicating business insights.

## 🔮 Future Improvements

- More detailed analysis of customer booking behavior.
- Deeper analysis of seasonal demand.
- Analysis of cancellation patterns across booking channels.
- Additional pricing and revenue-related analysis.
- An interactive dashboard using Streamlit or Power BI.

## ⚠️ Disclaimer

This project is developed for educational and portfolio purposes. The analysis is descriptive and is intended to demonstrate Exploratory Data Analysis techniques using Python.

## 👨‍💻 Author

**Prathamesh Deoghare**

- **GitHub:** [prathameshdeoghare03](https://github.com/prathameshdeoghare03)
- **LinkedIn:** [Prathamesh Deoghare](https://www.linkedin.com/in/prathamesh-deoghare-2524632b8/)

**Project Type:** Individual Data Science Portfolio Project  
**Domain:** Data Science  
**Project Focus:** Exploratory Data Analysis (EDA)

---

*Developed as an individual Data Science portfolio project using Python.*