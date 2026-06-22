# Exploratory-Data-Analysis-EDA-of-IPL-Matches-2008-2023-
Exploratory Data Analysis on 700K+ IPL deliveries (2008–2023) -batting, bowling, venue trends &amp; match insights using Python, Pandas &amp; Seaborn

## Overview
Analyzed 700K+ deliveries across 16 IPL seasons...

## 📌 Problem Statement

The IPL is one of the world's most data-rich T20 leagues. This project analyzes ball-by-ball data from 2008 to 2023 to answer real cricket questions:

- Who won the **Orange Cap** and **Purple Cap** each season?
- Which batsmen hit the **most sixes**?
- How often do **chasing teams** win vs batting-first teams?
- Which venues favor **batters or bowlers**?
- Who scored the **fastest fifties** in IPL history?

---

## 📊 EDA Analysis — 10 Key Questions Answered

### 🟠 1. Orange Cap Winners (Highest Runs per Season)
Identified the **top run-scorer for each IPL season** (2008–2023) by aggregating batter runs per year and finding the season leader using `idxmax()`. Visualized as a horizontal bar chart with player names and run totals annotated.

### 6️⃣ 2. Most Sixes Hit per Season
Found the **batsman with the most sixes in each IPL season** using a feature-engineered `is_six` column. Bar chart shows year-wise six-hitting champions with names and counts on each bar.

### 🟣 3. Purple Cap Winners (Highest Wickets per Season)
Tracked the **top wicket-taker per season** using a custom `bowler_wickets` column — counting only genuine dismissals (bowled, caught, LBW, stumped, caught & bowled, hit wicket), excluding run-outs. Visualized with annotated bar chart.

### ⚫ 4. Most Dot Balls Bowled per Season
Analyzed **bowling pressure** by finding the bowler who delivered the highest number of dot balls (0 runs, valid delivery) in each season. A key metric for measuring bowling economy and control.

### 🎯 5. Highest Target Score per Season
Line plot showing the **highest total ever set by a batting team in each IPL season** — tracking how scoring has evolved from 2008 to 2023.

### 📉 6. Lowest Target Score per Season
Complements Q5 by showing the **lowest targets set each season**, highlighting match conditions where teams collapsed or rain curtailed play.

### 🏆 7. IPL Title Winners — All-Time Count
Identified IPL champions by finding the last match (final) of each season and extracting the winner. Bar chart shows the **all-time IPL title tally per franchise**.

### ⚔️ 8. Batting First vs Chasing — Win % per Season
Calculated year-wise **win percentages for teams batting first vs chasing**, answering one of cricket's biggest strategic questions. Grouped bar chart shows the trend across all 16 seasons.

### ⚡ 9. Fastest Fifties per Season
Computed **cumulative runs and balls faced** for each batter per match. Filtered instances where batter reached 50+ runs and found the **minimum balls taken** — identifying the fastest fifty each season.

### 🏟️ 10. Venues with Most IPL Matches
Ranked the **top 10 stadiums** by number of unique matches hosted across all seasons — using `nunique()` on Match IDs per venue. Horizontal bar chart with Blues palette.

---

## 🧹 Data Cleaning Highlights

- **Venue standardization** — Mapped old/renamed stadium names (e.g., Feroz Shah Kotla → Arun Jaitley Stadium, Sardar Patel Stadium → Narendra Modi Stadium)
- **Team name standardization** — Updated franchise renames (Delhi Daredevils → Delhi Capitals, Kings XI Punjab → Punjab Kings)
- **Player name cleaning** — Stripped whitespace and applied `.str.title()` for consistency
- **Missing value handling** — Filled `Method` nulls with `'Not Out'`, numeric nulls with `0` (only valid for non-wicket deliveries)
- **Data type corrections** — Converted `Date` to `datetime`, `Match ID` to `string`, `Ball Rebowled` to `bool`

---

## ⚙️ Feature Engineering

| New Column | Description |
|---|---|
| `Year` | Extracted from `Date` for season-wise grouping |
| `is_six` | 1 if `Batter Runs == 6`, else 0 |
| `bowler_wickets` | 1 if dismissal method is a bowler credit (not run-out) |
| `is_dot_ball` | 1 if runs = 0, extras = 0, valid ball = 1 |
| `Cumulative Runs` | Running total of batter's runs in an innings |
| `Balls Faced` | Cumulative ball count per batter per match |

---

## 🗂️ Dataset

**File:** `ball_by_ball_ipl.csv` — 35 columns, 700,000+ rows

| Column | Description |
|---|---|
| Match ID | Unique match identifier |
| Date | Match date |
| Venue | Stadium name |
| Bat First / Bat Second | Competing teams |
| Batter / Bowler | Player names |
| Batter Runs | Runs scored on that delivery |
| Extra Runs / Extra Type | Wide, no-ball, bye, leg-bye |
| Wicket / Method | Dismissal flag and type |
| Player Out | Name of dismissed batsman |
| Innings Runs / Wickets | Cumulative score at that point |
| Target Score | First innings total (for chases) |
| Winner | Match result |
| Chased Successfully | 1 if chase succeeded, 0 if not |
| Valid Ball | 1 if not a wide/no-ball |

📥 **Dataset Source:** [IPL Ball by Ball Dataset by Nxtwave]

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core language |
| Pandas | Data manipulation, groupby, aggregations |
| NumPy | Numerical operations |
| Matplotlib | Custom bar charts, line plots, annotations |
| Seaborn | Statistical visualizations |
| Jupyter Notebook | Interactive analysis environment |

---

## 📁 Project Structure

```
IPL-EDA-2008-2023/
│
├── Exploratory_Data_Analysis_IPL_Matches_2008_2023.ipynb
├── images/
│   ├── orange_cap.png
│   ├── purple_cap.png
│   ├── most_sixes.png
│   ├── dot_balls.png
│   ├── win_percentage.png
│   ├── fastest_fifties.png
│   ├── ipl_titles.png
│   └── venues.png
└── README.md
```

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/IPL-EDA-2008-2023.git
cd IPL-EDA-2008-2023

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Download the dataset from Kaggle and place it in the folder
# Then launch the notebook
jupyter notebook
```

---

## 📬 Connect

**LinkedIn:** [https://www.linkedin.com/in/karthik-reddy-mancharla]
**Email:** mancharlavamshireddyan@gmail.com

## Tech Stack
Python · Pandas · Matplotlib · Seaborn

Images was stored in images file.
