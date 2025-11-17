# 🎬 Netflix Content Strategy Analysis (2023)

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.8+-yellow)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-blue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-purple)

This project analyzes Netflix’s 2023 content library and viewership patterns using Python, Pandas, Matplotlib, and Plotly.  
It explores how language, content type, release timing (month, weekday, season), and holidays influence viewership trends.

---

## 📁 Dataset
You need a CSV file such as:

`netflix_content_2023.csv`

With columns:
- **Title**
- **Content Type** (Movie/Series)
- **Language Indicator**
- **Release Date**
- **Hours Viewed**

---

## 📌 Key Features
✔ Data cleaning & preprocessing  
✔ Monthly, weekly & seasonal trend analysis  
✔ Comparison across content types and languages  
✔ Dual-axis charts (releases vs viewership)  
✔ Holiday-based viewership impact  
✔ Visualizations with **Matplotlib** & **Plotly**  

---

## 📊 Visualizations Included
- Viewership by **Content Type**
- Viewership by **Language**
- **Monthly** trends (Jan–Dec)
- Multi-line chart by **Content Type & Month**
- **Seasonal** viewership (Winter–Fall)
- **Top 5 Titles** by hours viewed
- Monthly **Releases vs Viewership** (dual-axis)
- Weekly **Releases vs Viewership** (dual-axis)
- Viewership near major **holidays**

---

## 📦 Installation

```bash
git clone https://github.com/<your-username>/netflix-content-strategy-analysis
cd netflix-content-strategy-analysis

pip install -r requirements.txt
