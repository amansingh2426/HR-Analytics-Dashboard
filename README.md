# HR Analytics Dashboard (Power BI + Excel)

## 📌 Overview
This project focuses on analyzing employee data to generate actionable insights for HR teams. The goal is to monitor attendance, performance, and workforce trends using interactive dashboards built with Power BI.

The dashboard helps HR professionals track employee productivity, leave patterns, and overall workforce efficiency to support better decision-making.

---

## 🎯 Objectives
- Analyze employee attendance and working patterns  
- Track leave trends (Sick Leave, Work From Home, etc.)  
- Measure workforce productivity and presence  
- Identify patterns affecting employee performance  
- Build a dynamic and interactive HR dashboard  

---

## 📊 Dataset
The dataset consists of employee attendance records stored in Excel files, including:
- Daily attendance status (Present, Absent, WFH, Leave)  
- Monthly records across multiple sheets  
- Employee-wise tracking of working days and non-working days  

---

## 🛠️ Tools & Technologies
- **Microsoft Excel** – Data cleaning and preprocessing  
- **Power BI** – Dashboard creation and data visualization  
- **DAX (Data Analysis Expressions)** – Custom measures and KPIs  

---

## 📈 Key Features / Metrics
- Total Working Days  
- Attendance %  
- Leave Distribution (SL, CL, WFH, etc.)  
- Employee Presence Overview  
- Department-wise Performance Insights  

---

## 📐 Sample DAX Calculations

### Total Working Days
```DAX
Total Working Days =
VAR totalDays = COUNT('Employee Data'[Status])
VAR nonWorkingDays =
    CALCULATE(
        COUNT('Employee Data'[Status]),
        'Employee Data'[Status] IN {"WO", "HO"}
    )
RETURN totalDays - nonWorkingDays
