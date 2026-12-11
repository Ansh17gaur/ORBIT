# ORBIT (working name)
 
**Cross-border M&A screening and first-pass diligence for India and the US.**
 
> Status: planning. Last updated December 2026. B.Tech major project, 6 members, about 12 months.
> The name is not final. Proposed full form: *Ownership, Risk and Benchmarking Intelligence for Transactions*.
 
---
 
## 1. What this is, in plain words
 
When a company wants to buy another company, someone must find candidates, judge the price, check the buyer can afford it, and spot legal or financial risks. Large banks do this by hand, over weeks, with expensive databases.
 
ORBIT does the **first round** of that homework: it ranks plausible targets, shows **why** they fit (with the source sentence from the filing), gives a valuation range against peers, checks affordability, and raises red flags early.
 
It is a **screening and decision-support tool**. It does not predict deals and it is not investment advice.
 
## 2. Why it is different (honest version)
 
Capital IQ, PitchBook, Bloomberg and others already sell parts of this (target search, comps, deal data). We do **not** claim that nobody does this. Our defensible wedge is the combination of:
 
- **Evidence-cited similarity**: every "fit" reason links to the filing text it came from.
- **Cross-border comparison**: Ind AS and US GAAP figures mapped into one schema.
- **Deal-risk checks in the same screen**: promoter pledging, SAST open-offer trigger, distress stress test, HHI overlap where data exists.
- **Open and explainable**: no black-box score.
 
Check current competitor features and prices before quoting anything about them.
 
## 3. Decisions so far
 
| Topic | Status |
|---|---|
| Markets | India and US (decided) |
| Company size | Mid-market, listed companies only (decided). Very large deals and very small or private deals are out of scope for now |
| Output claim | "Ranks plausible targets for screening." Never "predicts mergers" (decided) |
| LLM use | Only summarises retrieved, cited text. Never invents synergies (decided) |
| Team size and time | 6 people, about 12 months (decided) |
| Two starting sectors | **Open.** Suggested: pharma/healthcare and IT services |
| Definition of "mid-market" | **Open.** Pick one: deal size range or market-cap range |
| Product direction | **Open.** Option A: acquirer in, ranked targets out. Option B (likely more payable): first-pass diligence report on a specific target, where the user supplies documents |
| Final project name | **Open** |
| GNN | Experiment only, after a baseline. Keep only if it earns its place |
 
## 4. Who might pay (to be validated)
 
- Boutique M&A advisors
- CA and CS firms
- Small PE funds
- Mid-cap corporate development teams
 
**Rule:** interview 10 to 15 people from these groups before building further. If three or four say they would pay, we have a product. If not, it is still a strong B.Tech project.
 
## 5. Data sources
 
**United States**
- SEC EDGAR: 10-K, 10-Q, 8-K filings, XBRL financial data
- yfinance: prices and market caps (unofficial, verify numbers)
- FRED: interest rates and economic series
- 8-K and proxy statements: deal terms and prices
 
**India**
- BSE and NSE: annual reports, results, announcements
- Shareholding patterns: promoter holding and pledged shares
- Annual report PDFs (parsed for suppliers, rivals, risks)
- MCA and IBBI: only openly available data
 
**Deals and rules**
- Past deals: SEC filings, exchange disclosures, news, hand-checked
- Competition rules: CCI thresholds, US HHI guidelines (official sources)
- Takeover rules: SEBI SAST open-offer trigger (official source)
- All thresholds live in a **dated, versioned config file**, never hard-coded
 
**Data rules**
- Use only information public before the announcement date (avoid leakage).
- Stay with public exchange filings. Scraping and licence limits are the biggest India risk. Document them.
 
## 6. Architecture
 
```
Sources -> DuckDB -> Normalise (40 metrics, Ind AS to GAAP) -> Knowledge graph
        -> Models (comps, affordability, fit) -> Guardrails -> Web app and PDF report
```
 
Planned stack (suggestions, not locked): Python, DuckDB, PostgreSQL (users and saved reports), Neo4j (graph), Docling or Marker (PDF parsing), scikit-learn or gradient boosting, FastAPI, Streamlit or React, WeasyPrint (PDF), Docker.
 
## 7. Modules
 
1. **Data layer**: ingestion for SEC, exchanges, FRED into DuckDB.
2. **Normalisation**: 40-metric schema, Ind AS to US GAAP mapping with a log of ignored adjustments.
3. **Comps engine**: peers by sector and size, median and quartile multiples, implied valuation range.
4. **Filing extraction and graph**: fixed-schema extraction of suppliers, rivals, technology, products, risks, with citations, loaded into the graph.
5. **Fit model**: baselines first (sector and size rule, logistic regression, gradient boosting), then a GNN experiment. Time-based validation.
6. **Guardrails**: pledging, SAST trigger, HHI overlap, distress stress test (rates up, earnings down).
7. **Affordability score**: pro-forma Debt/EBITDA, interest cover, deal size against buyer value. Write the exact formula down.
8. **Product**: ranked targets, evidence cards, graph explorer, one-page PDF, accounts and payments.
 
## 8. Team
 
| Track | People | Work |
|---|---|---|
| Build | Ansh, Aditi | All coding: frontend, backend, database, data pipeline, deployment |
| Strength | Ankit, Aashita | Scalability, payment gateway, testing, security (including private handling of uploaded documents) |
| Research | Arpit | Research paper: literature review, method, results, writing |
| Real world | Anant | Real-world deployment, real-world assets, adapting to real requirements, buyer interviews |
 
Note: the data and model work all sits with Ansh and Aditi. Consider sharing it. Rotate code reviews, and everyone must be able to explain their own module in the viva.
 
## 9. Timeline (12 months)
 
| Months | Work |
|---|---|
| 1-2 | Freeze sectors and schema, start the deal list, ingest data, start buyer interviews |
| 3-4 | Normalisation, Ind AS mapping, comps engine |
| 4-6 | Filing extraction and knowledge graph |
| 5-8 | Deal dataset, baselines, GNN experiment |
| 8-9 | Guardrails |
| 9-11 | Product, payments, security and load testing |
| 12 | Evaluation, paper, real-world pilot |
 
The research paper runs alongside every stage.
 
## 10. How we prove it works
 
- **Ranking:** true target appears in the top 10 or 20, using a time-based split.
- **Baselines:** always compare against random and simple rules. If the GNN loses, say so.
- **Valuation:** gap between our range and the actual deal multiple.
- **Extraction:** precision and recall on hand-labelled filings.
- **Guardrails:** do flags fire on known problem deals?
- **Reproducibility:** one command rebuilds the pipeline.
 
## 11. Known risks
 
- **Deal data is the bottleneck.** Most mid-market deals involve private companies, and we can only read listed ones. The usable deal count may be a few hundred. Count it first. If it is small, put the weight on valuation, affordability, cross-border comparison and guardrails, and report the fit model as an experiment with honest error bars.
- **Data leakage** (using information from after the announcement) gives fake high accuracy.
- **Rules go stale** (CCI, SAST, HHI guidelines). Pull from primary sources and version them.
- **Licensing** of Indian data.
- **Legal:** recommending targets or valuations for money may fall under financial regulation. Get advice before charging.
- **Confidentiality:** if users upload deal documents, security is a first-class feature.
- **One wrong cited "red flag" in a paid report** costs the customer. Evidence only.
 
## 12. What it is not
 
- Not a deal predictor
- No synergy value estimates
- Public data only, so not full due diligence
- Not investment advice
 
## 13. Market context (as of December 2026, verify before quoting)
 
- Trackers disagree on India deal counts because of scope (PE/VC and small deals included or not).
- PitchBook estimated the US PE middle market was on pace for nearly 3,800 deals in 2026.
- Pharma/healthcare and IT/technology are active sectors in both countries.
 
## 14. Reading
 
- Li, Shou, Treleaven, Wang (2021). *Graph Neural Network for Merger and Acquisition Prediction.* ACM International Conference on AI in Finance. (Confirm the DOI and page numbers before citing.)
- Venuti (2021). *Predicting Mergers and Acquisitions using Graph-based Deep Learning.* arXiv:2104.01757.
 
## 15. Next 30 days checklist
 
- [ ] Interview 10 to 15 possible buyers (advisors, CA firms, small PE, corporate teams)
- [ ] Count usable listed-company deals (SEC 8-K and Indian exchange disclosures)
- [ ] Decide the two sectors and the "mid-market" definition
- [ ] Decide the product direction (screener vs first-pass diligence on a target)
- [ ] Freeze the 40-metric schema and write the affordability formula
- [ ] Choose the final project name
- [ ] Set up the repo, branch rules and code-review rotation
- [ ] Read the two papers above and write a half-page summary each
 
## 16. Proposed repo layout
 
```
orbit/
  data/            raw and processed data (gitignored, with a data dictionary)
  ingestion/       SEC, exchange and FRED loaders
  normalise/       40-metric schema, Ind AS to GAAP mapping, adjustment log
  comps/           peer sets, multiples, valuation range
  graph/           parsing, extraction, citations, graph loading
  models/          baselines, GNN experiment, validation
  guardrails/      pledging, SAST, HHI, stress test
  config/          dated regulatory thresholds
  app/             API and front end
  reports/         PDF templates
  eval/            backtests and labelled evaluation sets
  docs/            data dictionary, decisions log, paper drafts
  tests/
```
 
## 17. Setup
 
To be filled in once the repo exists: Python version, environment, how to load data, how to run the pipeline with one command, how to start the app.
 
## 18. Disclaimer
 
For education and screening only. Not investment, legal or financial advice. Verify all regulatory thresholds against the primary source before relying on them.
 
