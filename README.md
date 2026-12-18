# Choice Equity Broking: AI-Powered Competitive Analysis Tool

A browser-based competitive intelligence dashboard that compares **Choice Equity Broking** with **Zerodha, Groww, Angel One and Upstox** on business performance, products, technology, pricing, market positioning and customer experience, then ranks competitive gaps and recommends actions.

Built by **Yash Raj Singh** (Yash Co & Global Solutions) for the Choice Equity Broking Data Analyst assignment.
Contact: [LinkedIn](https://www.linkedin.com/in/contactyashrajsingh/) · yashrajthakur280@gmail.com

**Live demo:** `https://<your-username>.github.io/<repo-name>/` (see *Deploy*)

> Independent analysis, not an official Choice product or investment advice. Public data collected 17 December 2026; verify before relying on it.

## Features
| Tab | What it does |
|---|---|
| Dashboard | KPI cards and eight charts, filtered by the broker checkboxes |
| Why choose Choice | Benefits against rivals, with a guide by investor type (including where a rival fits better) |
| Performance, Market share | Active clients, revenue, profit, share pie chart |
| Products and position | Product, technology and positioning comparison |
| Pricing | Published charges and a yearly cost calculator that updates live |
| Scorecard and gaps | Adjustable weights, radar chart, ranked gaps and actions |
| Customer reviews | Play ratings and a review analyser (sentiment and complaint themes) |
| AI analyst | Chat with 14 ready questions, a chart with each answer, and source citations |
| Sources | Every data source with links |
| Export | Formatted Excel report (styled sheets, charts, hyperlinks) and a structured CSV |

## AI analyst
It tries three engines in order:
1. **Google Gemini**, with your own API key (Gemini settings in the AI analyst tab).
2. **Open-source Llama 3.2 1B in your browser** through [WebLLM](https://github.com/mlc-ai/web-llm), with no key. It needs a WebGPU browser (recent Chrome or Edge) and a first-time download of about 1 GB.
3. A **built-in rule-based analyst** that answers from the tool's own data, so the feature always works. It is not a language model.

The page shows which engine answered. When Gemini is used, your question, the tool's data and any pasted reviews are sent to Google.

## Data
- Files in `data/`: `brokers.csv`, `pricing.csv`, `scorecard.csv`, `sources.csv`.
- **Size:** 5 brokers, about 30 fields (clients, revenue, profit, charges, ratings, scores) plus 11 sources.
- **Preparation:** common units (lakh, ₹ crore); GST added to brokerage in cost estimates; unavailable values shown as *Not verified*, never estimated; dates noted for each figure.
- **Cost model:** brokerage with 18% GST, plus DP charge on each sell and AMC after year one. Statutory taxes are excluded because they are the same for every broker.

## Limitations
- Scores (1 to 10) and weights are analyst judgement, not measured data.
- Choice financials are for the listed group (Choice International). Reporting bases differ between companies.
- The Choice website shows 15 lakh+ active customers, while FY26 reporting shows 2.55 lakh active clients. Definitions may differ.
- Choice's pricing page lists options at ₹25 per lot in its table and ₹20 in one section; ₹25 is used.
- Review sentiment uses keyword matching. The starting reviews are paraphrased examples, not a statistical sample. Paste real reviews for a real analysis.
- Upstox FY26 financials were not verified.

## Run locally
Open `index.html` in Chrome. No build step. Excel export and Llama load libraries from a CDN, so internet is needed for those.

## Deploy on GitHub Pages
1. Create a repository and upload the contents of this folder.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Your site appears at `https://<username>.github.io/<repo>/`.

**Never commit an API key.** To use Gemini, enter your key in the tool's Gemini settings.

## Tech stack
HTML, CSS and JavaScript (no framework), inline SVG charts, [ExcelJS](https://github.com/exceljs/exceljs) for Excel export, Google Gemini API, [WebLLM](https://github.com/mlc-ai/web-llm) (open source), PptxGenJS for the presentation in `docs/`. Developed with AI assistance (Claude).

## Repository
```
index.html        the complete tool
data/             datasets and sources (CSV)
docs/             project presentation (PPTX)
README.md
```
