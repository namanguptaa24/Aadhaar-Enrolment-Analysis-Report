#  Aadhaar Enrolment Analysis Dashboard  
### Historical vs Current Administrative Comparison

---

## Project Overview
This project analyzes **Aadhaar Enrolment data** to identify **societal trends, inclusion gaps, and migration signals** across Indian States and Union Territories.

A major challenge addressed in this project is handling:
- **Duplicate state names**
- **Old vs new state/UT names**
- **Administrative reorganisation**
- **Dirty and inconsistent raw data**

The solution provides a **clean, interactive Streamlit dashboard** with both **historical** and **current administrative views**.

---

## Objectives
- Analyze Aadhaar enrolment trends over time  
- Handle **state renaming and UT reorganisation** correctly  
- Compare **historical (old names)** vs **current administrative names**  
- Detect **district-level enrolment extremes**  
- Identify **potential migration signals**  
- Build a **professional, interactive dashboard**

---

## Key Concepts Used
- Data Cleaning & Normalization  
- Handling Historical vs Current Names  
- Time-aware state reorganisation logic  
- Aggregation & Trend Analysis  
- Interactive visualization using Streamlit  

---

##  Dataset Description
**Aadhaar Enrolment Dataset (Aggregated)**

The dataset includes:
- Date of enrolment  
- State and District  
- Age groups:
  - 0–5 years  
  - 5–17 years  
  - 18+ years  

The data spans **multiple years**, which is why:
- Old and new state names coexist  
- Some Union Territories appear before and after mergers  

---

## Data Challenges Solved
- Duplicate state names  
  - `West Bengal`, `WEST BENGAL`, `Westbengal`
- Symbol variations  
  - `&` vs `And`
- Historical name changes  
  - `Orissa` → `Odisha`  
  - `Pondicherry` → `Puducherry`
- UT reorganisation  
  - `Dadra & Nagar Haveli` + `Daman & Diu`
- Garbage values  
  - Numeric entries like `10000`
- District markers  
  - `Kendrapara *`, `Udupi *`

---

##  Historical vs Current View Logic

### 🔹 Historical View
- Displays **only those states/UTs whose names changed or were reorganised**
- Examples:
  - Orissa  
  - Pondicherry  
  - Daman And Diu  
  - Dadra And Nagar Haveli  
  - Jammu And Kashmir  

### 🔹 Current Administrative View
- Displays **all current states and UTs**
- Uses **time-aware mapping**:
  - Before reorganisation year → old name  
  - After reorganisation year → new official name  

---

##  Dashboard Features

###  Monthly Enrolment Trend
- Time-series view of Aadhaar enrolments  
- Dynamically updates based on filters and view mode  

###  State-wise Enrolment by Age Group
- Horizontal stacked bar chart  
- Clear visualization for long state names  
- Top-N state filtering  

### District-Level Enrolment Extremes
- Lowest and highest enrolment districts  
- Unrealistic low values filtered out  
- Tables indexed from **1 (not 0)**  

###  Potential Migration Signal Districts
- Flags districts with abnormal enrolment spikes  
- Acts as a proxy indicator for migration or population movement  

###  Correlation Heatmap
- Shows correlation between age groups and total enrolment  

---

## 🛠 Technology Stack
- **Python**
- **Pandas** – data processing  
- **Matplotlib & Seaborn** – visualizations  
- **Streamlit** – interactive dashboard  

---

## 📁 Project Structure
