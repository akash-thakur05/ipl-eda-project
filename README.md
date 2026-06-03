# 🏏 IPL Match Outcome EDA (2008–2024)

**Author:** Akash Kumar  
**Tech Stack:** Python, Pandas, NumPy, Matplotlib, Seaborn, SQL (SQLite)  
**Dataset:** IPL Complete Dataset 2008–2024 (Kaggle)

---

## 📌 Project Overview

An exploratory data analysis (EDA) of 16 years of Indian Premier League (IPL) cricket data — covering 1,095 matches and 260,920 ball-by-ball deliveries. The goal is to uncover patterns in team performance, player statistics, venue behaviour, and match outcomes using Python and SQL.

---

## 📁 Project Structure

```
ipl-eda-project/
├── data/
│   ├── matches.csv            # Raw matches data (1095 rows)
│   ├── deliveries.csv         # Raw ball-by-ball data (260,920 rows)
│   └── matches_clean.csv      # Cleaned matches data
│
├── notebooks/
│   ├── 01_data_loading.ipynb      # Load & explore raw data
│   ├── 02_data_cleaning.ipynb     # Fix team names, missing values
│   ├── 03_eda_matches.ipynb       # Match & venue analysis
│   ├── 04_eda_players.ipynb       # Batsmen, bowlers, awards
│   └── 05_sql_analysis.ipynb      # SQL queries on IPL database
│
├── outputs/
│   └── charts/                # All saved chart images
│
└── README.md
```

---

## 🔍 Key Findings

### 🏆 Team Performance
- **Mumbai Indians** lead all-time wins with **144 wins** across all seasons
- **Chennai Super Kings** are second with 138 wins
- **Gujarat Titans** have the highest win percentage despite being a new franchise (2022 onwards)
- **Royal Challengers Bengaluru** and **Delhi Capitals** are below the 50% win rate line

### 🎯 Toss Analysis
- Toss winner wins the match only **50.6% of the time** — barely better than a coin flip
- Teams choosing to **field first win 53%** of the time vs **48%** when batting first
- Chasing is clearly the preferred and more successful strategy in IPL

### 🏟️ Venue Insights
- **Eden Gardens (Kolkata)** hosted the most IPL matches (~78)
- **MA Chidambaram Stadium, Chepauk** heavily favours batting first (~60%+ win rate)
- **Sawai Mansingh Stadium (Jaipur)** strongly favours chasing teams (~35% bat first win rate)
- Dubai International Cricket Stadium appears due to 2020 UAE season (COVID)

### 🏏 Batting Records
| Rank | Batsman | Total Runs |
|------|---------|------------|
| 1 | V Kohli | 8,014 |
| 2 | S Dhawan | 6,769 |
| 3 | RG Sharma | 6,630 |
| 4 | DA Warner | 6,567 |
| 5 | SK Raina | 5,536 |

### 🎳 Bowling Records
- **YS Chahal** leads all-time wickets with ~187 dismissals
- Top bowlers are predominantly spinners and medium-pacers
- Fast bowlers are underrepresented in the top 10 — IPL pitches favour slower bowling

### 🌟 Player of the Match
- **AB de Villiers** leads with **25 awards** — highest match-winning impact
- **CH Gayle** second with 22 awards
- de Villiers ranks higher in awards than in total runs, proving his match-winning ability

---

## 🧹 Data Cleaning Steps

The raw dataset had several issues that were fixed in `02_data_cleaning.ipynb`:

| Problem | Fix Applied |
|---------|-------------|
| `Delhi Daredevils` ≠ `Delhi Capitals` | Renamed to `Delhi Capitals` |
| `Kings XI Punjab` ≠ `Punjab Kings` | Renamed to `Punjab Kings` |
| `Rising Pune Supergiant` ≠ `Rising Pune Supergiants` | Fixed typo |
| `Royal Challengers Bangalore` ≠ `Royal Challengers Bengaluru` | Standardised spelling |
| 51 missing `city` values | Filled using venue name mapping |

---

## 🗄️ SQL Analysis

Used SQLite via SQLAlchemy to run 5 queries including:
- Top 10 teams by total wins
- Matches played per season
- Toss decision win rates (bat vs field)
- Top Player of the Match award winners

---

## 🚀 How to Run

1. Clone this repository
2. Install dependencies:
   ```
   pip install pandas numpy matplotlib seaborn jupyter sqlalchemy
   ```
3. Download the dataset from Kaggle and place CSVs in the `data/` folder
4. Open Jupyter Notebook:
   ```
   jupyter notebook
   ```
5. Run notebooks in order: `01` → `02` → `03` → `04` → `05`

---

## 📊 Charts Generated

| Chart | Notebook | Description |
|-------|----------|-------------|
| Top 10 teams by wins | 03 | Bar chart of all-time wins |
| Matches per season | 03 | Line chart 2008–2024 |
| Toss decision by season | 03 | Grouped bar chart |
| Bat first win % by venue | 03 | Horizontal bar with 50% reference line |
| Top 10 batsmen by runs | 04 | Horizontal bar chart |
| Top 10 bowlers by wickets | 04 | Horizontal bar chart |
| Player of the Match awards | 04 | Horizontal bar chart |
| Team win percentage | 04 | Horizontal bar with 50% reference line |

---

*Project completed as part of self-directed data analysis learning.*
