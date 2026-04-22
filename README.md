# QSR FP&A Analysis Agent

A simple but real FP&A analysis agent built in Python and Jupyter. It ingests QSR store sales data, surfaces revenue variances, margin anomalies, and labor cost issues, then calls the Claude API to generate a plain-English executive summary — the kind of output a CFO or PE Operating Partner would actually read.

Built as a portfolio project to demonstrate applied AI thinking in an FP&A and QSR context.

## What It Does

1. Loads a CSV of QSR store-level sales data (actual vs. forecast)
2. Calculates revenue variance, gross margin, and labor cost ratios per store
3. Flags underperforming stores and anomalies against QSR benchmarks
4. Calls the Claude API with the analysis context
5. Outputs a concise executive insight summary with prioritized recommendations

## Sample Output

**[View the full notebook with live output →](https://nbviewer.org/github/adixit22/gravitas-fpa-agent/blob/main/notebooks/fpa_agent.ipynb)**

**[Read the full executive report →](sample_output/executive_report.txt)**

### Store Performance Summary (Jan–Feb 2025)

| Store | Region | Avg Rev Variance | Avg Gross Margin | Avg Labor Ratio | Total Actual Rev |
|---|---|---|---|---|---|
| Airport Terminal | East | **-28.9%** ⚠️ | 56.0% | 30.0% ⚠️ | $299,000 |
| Industrial Zone | East | **-25.5%** ⚠️ | 52.0% ⚠️ | 30.0% ⚠️ | $210,000 |
| Highway Junction | North | **-25.3%** ⚠️ | 55.0% | 30.0% ⚠️ | $263,000 |
| Riverside Park | North | -9.9% | 55.0% | 30.0% ⚠️ | $299,000 |
| Downtown Core | East | -5.1% | 60.0% | 25.0% | $370,000 |
| University District | West | -0.9% | 58.8% | 25.0% | $359,000 |
| Suburban Plaza | North | +2.0% | 60.0% | 25.0% | $410,000 |
| Lakeside Drive | East | +2.6% | 61.0% | 25.0% | $443,000 |
| Westside Mall | West | +6.7% | 60.0% | 25.0% | $496,000 |
| City Centre | West | **+7.9%** ✅ | 62.0% ✅ | 25.0% | $545,000 |

*QSR benchmarks: Gross Margin ~60% | Labor Ratio 25–28% | Revenue Variance ±5% acceptable*

### Executive Insight (Claude-generated)

> Airport Terminal and Industrial Zone are the most critical concerns — both missed forecast by 25–29% across consecutive months with worsening trends, below-benchmark gross margins (52–56%), and labor ratios running at 30% against a 28% target. Highway Junction mirrors the same pattern. City Centre and Westside Mall are the standouts, running 7–9% ahead of forecast with 60–62% gross margins. **Recommended actions: (1) demand-side diagnostic at Airport Terminal and Highway Junction, (2) COGS and labor structure review at Industrial Zone, (3) Q2 forecast reset for all three underperformers before the trend compounds.**

## Project Structure

```
gravitas-fpa-agent/
├── data/
│   ├── qsr_sales_data.csv          # Fictional QSR store data (10 stores, 2 months)
│   └── fpa_insight_report.docx     # Formatted Word report output
├── notebooks/
│   └── fpa_agent.ipynb             # Main Jupyter notebook — run this
├── sample_output/
│   ├── executive_report.txt        # Full Claude-generated executive summary
│   └── store_metrics.md            # Store-level metrics table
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

## About

Built by Ashutosh Dixit (AKD) — Product & Project Manager, MBA (Ivey Business School, 2026).
