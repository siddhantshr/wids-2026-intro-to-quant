# Data Science Meets the Market 📈
### A Beginner's Intro to Quant Trading · WiDS 2026 (Project #3)

Welcome! Over the next four weeks you'll get a first taste of how quant analysts work with market data: pulling real stock prices, finding patterns, testing a trading strategy, and trying some simple machine learning.

**You don't need any finance, statistics or ML background.** Basic Python (variables, loops, functions) is enough, and if you're still learning it, you can keep up. Just bring some curiosity. 🙂

**Mentors:** Bhashkar Kumar and Siddhant Sharma

---

## 🗓️ The four weeks

| Week | Topic | What you'll do |
|---|---|---|
| **1** | Getting comfortable with market data | Pull real stock prices in Python, plot them, learn about returns and volatility |
| **2** | Spotting patterns | Trends, moving averages, a first look at time series, and why predicting prices is harder than it sounds |
| **3** | Your first strategy | Code a moving-average crossover strategy, backtest it on past data, and check whether it really works or just got lucky |
| **4** | A taste of ML and a mini project | Try a simple ML model on price data, then do a small project of your own and share what you found |

Each week's material appears in its own folder (`week1/`, `week2/`, …) as the project goes on.

---

## 🚀 Getting started

You have two options. **Pick one.**

### Option A: Google Colab (easiest, recommended for beginners)
Nothing to install. All you need is a Google account.

1. Download the week's notebook (e.g. `week1/week1_starter.ipynb`).
2. Go to [colab.research.google.com](https://colab.research.google.com), then **File → Upload notebook**.
3. Run the cells top to bottom with **Shift + Enter**.

### Option B: Run it on your own computer
You need **Python 3.10+** installed.

```bash
git clone https://github.com/siddhantshr/wids-2026-intro-to-quant.git
cd wids-2026-intro-to-quant
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install yfinance pandas numpy matplotlib jupyter
jupyter notebook
```

Then open `week1/week1_starter.ipynb` in the browser tab that opens. Next time, just `cd` into the folder, activate the venv, and run `jupyter notebook`.

---

## 📂 What's in this repo

```
wids-2026-intro-to-quant/
├── README.md                  ← you are here
├── resources/
│   └── pandas_matplotlib_guide.pdf   ← beginner's guide, start here if you're new to Python
├── week1/
│   ├── week1_starter.ipynb    ← Week 1 lesson: market data, returns, volatility
│   └── task.md                ← Week 1 task to submit
└── week2/
    ├── week2_starter.ipynb    ← Week 2 lesson: moving averages, trends, predictability
    └── task.md                ← Week 2 task to submit
```

---

## ✅ How each week works

1. **Start of the week:** new material is added here. Work through the starter notebook first. It explains everything step by step.
2. **During the week:** do the week's task (`task.md` in the week's folder) at your own pace (around 4–6 hours a week).
3. **Weekly check-in call:** we go over the week's ideas, a few of you share your work, and we answer questions. The time will be shared in the group.
4. **Submit** your notebook by **Sunday night**. The submission link will be shared in the group.

Missed a week? It happens. Just catch up and let us know, don't vanish. 🙏

---

## 🤖 Using AI

You're welcome to use AI tools like ChatGPT, Claude or Copilot. We use them too. Use them to explain concepts, help you understand an error, or walk you through code you're stuck on.

What you **can't** do is ask AI to write your solution and submit it as your own. The point of this project is for *you* to learn, and copy-pasted answers won't teach you anything.

A simple rule: **if you can't explain a line of your code, don't submit it.** We will be checking submissions with AI detection tools, and we may ask you to walk us through your work on the check-in call.

---

## 🆘 Getting help

- **Stuck?** Ask in the group. **No question is too basic.** If you're confused, someone else probably is too.
- When asking about an error, paste the **full error message** and the code cell that caused it.
- Common fixes:
  - **`yfinance` returns an empty table:** run `pip install -U yfinance` and try again, or wait a minute (Yahoo sometimes rate-limits).
  - **Indian stock not found:** add `.NS` to the ticker, e.g. `RELIANCE.NS`.
  - **Weird errors after editing cells:** restart the kernel and run all cells from the top.

---

## 🏁 By the end of the project

You'll understand at a basic level how quant research works: from raw data, to an idea, to testing whether that idea holds up. We'll also share a list of topics and resources (time series models, portfolio theory, risk, ML for finance) so you can go deeper into whatever you enjoyed most.

> ⚠️ This project is for learning only. Nothing here is investment advice, and strategies that work on past data often fail on real money.

Happy exploring! 🚀
