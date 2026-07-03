<div align="center">

#  Prime Trade.AI

### Trader Performance vs. Bitcoin Market Sentiment

**Hyperliquid Historical Trades × Bitcoin Fear & Greed Index**



![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-2ECC71?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

</div>

---

## 🎯 Objective

Explore whether Bitcoin market sentiment — the daily **Fear & Greed Index** — is associated with how a cohort of Hyperliquid traders actually performed. Uncover hidden patterns, test whether they're statistically real, and turn them into strategy implications.




## 🚀 Headline Finding

</div>

> Trades closed on **Fear** days post an **86.3%** win rate — vs. **80.8%** on **Greed** days — and the gap is statistically significant (p < 0.001, three independent tests). But it's not a straight line: performance follows a **"smile" curve**, peaking at the emotional extremes (Fear & Extreme Greed) and dipping in plain Greed.

---


## 📁 Dataset

| Source | Contents |
|---|---|
| 🔄 `historical_data.csv` | Hyperliquid trade executions — Account, Coin, Price, Size, Side, Direction, Timestamp, Closed PnL, Fee |
| 😨😎 `fear_greed_index.csv` | Daily Bitcoin sentiment — 5-class label (Extreme Fear → Extreme Greed) + 0–100 score |

<div align="center">

| Metric | Value |
|:---:|:---:|
| **Trade records** | 211,224 |
| **Accounts** | 32 |
| **Symbols traded** | 246 |
| **Time span** | May 2023 – May 2025 |
| **Sentiment match rate** | 99.997% |
| **Closing trades analyzed** | 84,685 |

</div>

*Win := `Closed PnL > 0` on a position-closing trade.*

---

## 📈 Results at a Glance

| Sentiment | Win Rate | Total PnL | Mean PnL/trade |
|---|:---:|:---:|:---:|
| 😱 Extreme Fear | 80.0% | $891.4K | $95.25 |
| 😨 **Fear** | **88.6%** | **$3.35M** | **$126.41** |
| 😐 Neutral | 83.0% | $1.08M | $68.32 |
| 🤑 Greed | 76.1% | $1.34M | $69.17 |
| 🚀 Extreme Greed | 87.4% | $632.5K | $46.23 |

### 🧪 Statistical Significance

| Test | Statistic | p-value | Result |
|---|:---:|:---:|:---:|
| Mann-Whitney U (PnL distribution) | U = 635,881,467 | 2.2 × 10⁻⁶⁵ | ✅ Significant |
| Welch t-test (mean PnL) | t = 5.51 | 3.6 × 10⁻⁸ | ✅ Significant |
| Chi-square (win rate) | χ² = 390.16 | 7.6 × 10⁻⁸⁷ | ✅ Significant |

---

## 🔍 Analysis Workflow

```
1️⃣  Load & inspect data
2️⃣  Clean & merge trades with daily sentiment
3️⃣  Trading activity by sentiment (volume, count, avg size)
4️⃣  Performance: closed PnL & win rate by sentiment
5️⃣  Statistical significance testing
6️⃣  Trade size & PnL magnitude (mean vs. median, fat tails)
7️⃣  Directional bias — long vs. short by sentiment
8️⃣  Whale vs. retail behavior
9️⃣  Sentiment score vs. daily aggregate PnL over time
🔟  Top & bottom performing accounts
```

---

## 💡 Key Insights

- 🏆 **Fear beats Greed** — 86.3% vs. 80.8% win rate, statistically significant across three tests
- 〰️ **Non-linear "smile" pattern** — both sentiment extremes outperform plain Greed; raw score correlates weakly with PnL (r ≈ -0.25)
- 🔄 **Contrarian cohort** — more long positions opened in Fear (64%) than Greed (43%)
- 📊 **Fat-tailed returns** — mean PnL >> median in every regime; a few big wins drive most profit, especially in Fear
- 🐋 **Whales vs. retail diverge** — retail wins more in Fear/Neutral; whales hold the edge (and size up most) in Greed
- ⚠️ **Scope caveat** — 32 accounts, ~2 years: a small, non-random, likely sophisticated cohort. Findings describe this population, not the broader market

---

## 🧭 Strategy Implications

- ✅ Lean into **Fear-day setups**, especially long-biased entries — the highest win-rate, highest-PnL regime
- ⚖️ Be more selective during **plain Greed** — win rate drops 6–10pp vs. the extremes
- 👀 Watch position sizing during Greed for large accounts — that's where whale activity and the whale/retail gap concentrate
- 🚫 Don't treat the raw Fear-Greed score as a linear signal — build features around the **categorical extremes**, not the 0–100 value alone

---

## 🗂️ Repository Structure

```
prime-trade-ai/
├── README.md
├── notebooks/
│   └── Trader_Sentiment_Analysis.ipynb   # full analysis: load, clean, merge, stats, charts
└── reports/
    └── Trader_Sentiment_Report.pdf       # final written report with figures & insights
```

## ⚙️ How to Run

```bash
git clone https://github.com/<your-username>/prime-trade-ai.git
cd prime-trade-ai
pip install pandas numpy scipy matplotlib
jupyter notebook notebooks/Trader_Sentiment_Analysis.ipynb
```

> 📌 The notebook expects `historical_data.csv` and `fear_greed_index.csv` in the working directory — drop them in a `data/` folder and update the read paths, or place them alongside the notebook.

---

<div align="center">

**🛠️ Built with** Python · Pandas · SciPy · Matplotlib

*Data Science Assignment for Primetrade.ai*

</div>
