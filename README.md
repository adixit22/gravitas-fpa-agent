# QSR FP&A Analysis Agent

A simple but real FP&A analysis agent built in Python and Jupyter. It ingests QSR store sales data, surfaces revenue variances, margin anomalies, and labor cost issues, then calls the Claude API to generate a plain-English executive summary — the kind of output a CFO or PE Operating Partner would actually read.

Built as a portfolio project to demonstrate applied AI thinking in an FP&A and QSR context.

## What It Does

1. Loads a CSV of QSR store-level sales data (actual vs. forecast)
2. Calculates revenue variance, gross margin, and labor cost ratios per store
3. Flags underperforming stores and anomalies against QSR benchmarks
4. Calls the Claude API with the analysis context
5. Outputs a concise executive insight summary with prioritized recommendations

## Project Structure

```
gravitas-fpa-agent/
├── data/
│   └── qsr_sales_data.csv     # Fictional QSR store data (10 stores, 2 months)
├── notebooks/
│   └── fpa_agent.ipynb        # Main Jupyter notebook — run this
├── .env.example               # Template for environment variables
├── .gitignore                 # Excludes .env and other non-committed files
└── README.md
```

## Setup

**1. Clone the repo and navigate into it**

```bash
git clone https://github.com/YOUR_USERNAME/gravitas-fpa-agent.git
cd gravitas-fpa-agent
```

**2. Install dependencies**

```bash
pip install pandas anthropic python-dotenv
```

**3. Set up your API key**

Copy `.env.example` to `.env` and add your Anthropic API key:

```bash
cp .env.example .env
```

Then open `.env` and replace `your-api-key-here` with your actual key from [console.anthropic.com](https://console.anthropic.com). The `.env` file is in `.gitignore` and will never be committed.

**4. Run the notebook**

```bash
jupyter notebook notebooks/fpa_agent.ipynb
```

Run all cells top to bottom. The final cell prints the executive insight summary and saves it to `data/fpa_insight_report.txt`.

## Key Design Decisions

**Why Jupyter?** Easy to walk through step by step in a client or interview setting. Each cell is a discrete, explainable unit of work.

**Why Claude for the summary?** The data analysis tells you what happened. Claude translates it into what it means and what to do about it — which is the part that actually matters to a CFO or PE Operating Partner.

**Why .env + python-dotenv?** API keys should never live in code or notebooks. This is the minimal, industry-standard approach that prevents accidental leaks via GitHub.

## Sample Output

The agent produces output along the lines of:

> Airport Terminal and Highway Junction are persistent underperformers, missing revenue forecast by 25-33% across both months. Labor ratios at several East region stores exceed the 28% benchmark, compressing margins despite adequate gross margin percentages. Recommended actions: (1) investigate demand-side issues at Airport Terminal, (2) review labor scheduling at East region stores, (3) reassess Q2 forecasts for Highway Junction given two consecutive misses.

## About

Built by Ashutosh Dixit (AKD) — Product & Project Manager, MBA (Ivey Business School, 2026).
