# 🍽️ Zomato Data Analysis | Exploratory Data Analysis Using Python

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on a Zomato restaurant dataset using Python. The objective is to analyze restaurant categories, customer votes, ratings, online ordering availability, table booking, and approximate dining costs.

Using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn, the project explores patterns and trends in restaurant data through data cleaning, statistical analysis, and data visualization.

## 🎯 Project Objectives

- Understand the structure and characteristics of the Zomato dataset.
- Perform data cleaning and preprocessing.
- Identify and handle missing values and duplicate records.
- Analyze customer votes across different restaurant categories.
- Compare average restaurant ratings by category.
- Explore the relationship between restaurant ratings and customer votes.
- Analyze online ordering and table booking availability.
- Compare average restaurant costs across different categories.
- Create meaningful visualizations to communicate insights.

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| Python | Data Analysis |
| Jupyter Notebook | Development Environment |
| Pandas | Data Manipulation and Cleaning |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |

## 📂 Dataset Information

The project uses a Zomato restaurant dataset containing **148 records and 7 columns**.

| Column Name | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating out of 5 |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## 🔍 Project Workflow

### 1. Data Loading & Exploration
- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Examined the first five records.
- Checked dataset dimensions and data types.
- Generated descriptive statistics.

### 2. Data Cleaning & Preprocessing
- Converted restaurant ratings from text format (e.g., 4.1/5) into numerical values.
- Standardized column names into lowercase.
- Renamed the approximate cost column.
- Checked missing values.
- Identified duplicate records.

**Data Quality Results:**
- Total Records: 148
- Total Columns: 7
- Missing Values: 0
- Duplicate Records: 0

### 3. Exploratory Data Analysis (EDA)

The project answers the following 10 analytical questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## 📊 Key Insights & Findings

The analysis revealed the following insights:

**1. Restaurant Category Analysis**
- Dining is the most common restaurant category.
- It represents 110 out of 148 records (74.3%).
- Dining restaurants received the highest total customer votes (20,363).

**2. Table Booking Analysis**
- Only 8 restaurants (5.4%) offer table booking.
- 140 restaurants (94.6%) do not provide table booking.

**3. Top Restaurants by Votes**
- Empire Restaurant received the highest votes (4,884).
- Meghana Foods ranked second with 4,401 votes.
- Onesta appeared twice among the top five records.

**4. Ratings & Customer Votes**
- Restaurant ratings and customer votes show a moderate positive correlation of approximately 0.49.

**5. Average Ratings by Restaurant Type**

| Restaurant Type | Average Rating |
|---|---:|
| Other | 3.91 |
| Buffet | 3.84 |
| Cafes | 3.77 |
| Dining | 3.57 |

**6. Rating Distribution**
- Overall Average Rating: 3.63
- Median Rating: 3.7
- Most Frequent Rating: 3.8
- Rating Range: 2.6–4.6

**7. Average Cost Analysis**

| Restaurant Type | Average Cost for Two |
|---|---:|
| Buffet | 671.43 |
| Other | 668.75 |
| Cafes | 545.65 |
| Dining | 357.27 |

**8. Online Ordering Analysis**
- Restaurants offering online ordering have an average rating of 3.86.
- Restaurants without online ordering have an average rating of 3.49.

**9. Online Ordering by Restaurant Type**
- Dining has the highest number of records without online ordering (77).
- Only 33 Dining records offer online ordering.

## 📈 Visualizations

The project includes the following visualizations:

- Pie Chart – Table Booking Availability
- Horizontal Bar Chart – Top 5 Restaurants by Votes
- Scatter Plot – Relationship Between Ratings and Votes
- Bar Chart – Restaurant Count by Category
- Histogram – Restaurant Rating Distribution
- Box Plot – Online Ordering vs Restaurant Ratings
- Heatmap – Restaurant Category vs Online Ordering Availability

## 💡 Business Insights

- Dining restaurants dominate the dataset and attract the highest customer engagement in terms of votes.
- Table booking adoption is relatively low across the analyzed records.
- Buffet restaurants have the highest average approximate cost for two people.
- Restaurants offering online ordering show higher average ratings in this dataset.
- Restaurant ratings and customer votes have a moderate positive association.

These insights describe the supplied dataset and should not be generalized to all Zomato restaurants.

## 🚀 How to Run This Project

Follow these steps to run the project on your local machine.

**Step 1: Clone the Repository**

```bash
git clone https://github.com/your-username/your-repository-name.git
```

**Step 2: Navigate to the Project Folder**

```bash
cd your-repository-name
```

**Step 3: Install Required Libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Open the Notebook**

Open the Zomato EDA notebook and execute the cells sequentially.

Make sure the dataset CSV file is available in the correct project directory.

## 📁 Project Structure

```text
Zomato-Data-Analysis/
│
├── Zomato_Data_Analysis.ipynb
│
├── zomato_data(1).csv
│
├── Zomato_EDA_Project_Report.pdf
│
└── README.md
```

*Note: Update the filenames in this structure if your actual GitHub files have different names.*

## 🎓 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning & Preprocessing
- Data Manipulation with Pandas
- Numerical Analysis with NumPy
- Statistical Analysis
- Data Visualization
- Correlation Analysis
- Business Insights Generation
- Python Programming

## 👨‍💻 Author

**Akshay Besekar**

Aspiring Data & Business Analyst | Data Science Enthusiast | MBA in Business Analytics

- GitHub: https://github.com/Akshay01-B
- LinkedIn: https://www.linkedin.com/in/akshaybesekardataanalyst

---

⭐ If you find this project useful, feel free to explore the repository and give it a star!
