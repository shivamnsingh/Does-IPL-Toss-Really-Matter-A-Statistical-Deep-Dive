# 🏏 Does IPL Toss Really Matter? — A Statistical Deep Dive

## 📌 Overview
Winning the toss in cricket is often believed to give teams a significant advantage.

This project tests that assumption using statistical hypothesis testing on IPL match data (2008–2024).

---

## 🎯 Objective
To determine whether:
> Winning the toss significantly increases the probability of winning an IPL match

And more importantly:
> Does this effect vary across different stadiums?

---

## 📊 Dataset
- Source: IPL Matches Dataset (2008–2024)
- Total Matches Analyzed: 700+

Key features used:
- `toss_winner`
- `winner`
- `venue`
- `season`
- `toss_decision`

---

## 🧠 Methodology

### 1. Data Cleaning
- Removed matches with no result or tie
- Excluded rain-affected matches (DL method)
- Dropped missing values

---

### 2. Feature Engineering
Created a binary variable:

`toss_win_match_win`
- 1 → Toss winner also won the match  
- 0 → Toss winner lost the match  

---

### 3. Hypothesis Testing

#### 🧪 Test 1: Overall Toss Impact
- **H0:** Toss has no effect (50-50 win probability)
- **H1:** Toss has an effect

**Test Used:** Chi-Square Test

---

#### 🧪 Test 2: Stadium-wise Analysis
- Performed hypothesis testing for each stadium
- Considered only stadiums with ≥ 30 matches

---

## 📈 Results

### ❌ Overall Impact
- Toss win rate: ~52%
- p-value: **0.23**
- 👉 Not statistically significant

---

### 🏟️ Stadium Insights

Most stadiums showed no significant toss advantage, including:

- Wankhede Stadium
- Eden Gardens

---

### 🔥 Key Finding

At Rajiv Gandhi International Stadium (Hyderabad):

- Toss win rate: **~34%**
- p-value: **0.019**
- 👉 Statistically significant

**Insight:**
> Teams winning the toss are actually LESS likely to win at this venue.

---

## 💡 Key Takeaways

- Toss advantage is largely a **myth overall**
- Context matters more than assumptions
- Statistical testing is crucial to validate sports narratives

---

## 🛠️ Tech Stack
- Python
- Pandas
- NumPy
- SciPy

---

## 🚀 Future Improvements
- Day vs Night match analysis
- Chasing vs defending advantage
- Interactive dashboard using Streamlit

---

## 📬 Connect With Me
If you found this interesting, feel free to connect!
