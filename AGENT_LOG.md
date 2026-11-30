# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-11-11: Building the first College-Town Home Sales Explorer

- **Asked:** "Read AGENTS.md and docs/data_description_sheet.md first.\n\nReplace the placeholder page with a simple, polished English-language website titled “College-Town Home Sales Explorer,” using data/college_town_home_sales.csv.\n\nFor this first version:\n- Show a horizontal bar chart comparing median sale prices by city and state.\n- Include a table with each city/state, its eligible sale count, and median sale price.\n- For all price statistics and sale counts, include only sales from $10,000 through $5,000,000, inclusive. Clearly explain this filtering rule on the page.\n- Compute every displayed statistic from the dataset. Do not invent numbers or deduplicate by street address.\n- Use plain HTML, CSS, and JavaScript, with relative file paths compatible with the existing GitHub Pages workflow.\n- Do not modify any of the five original dataset files.\n- Include the dataset citation from the data description sheet.\n- Make the page readable on desktop and mobile.\n- Record this task and the work performed in AGENT_LOG.md.\n\nImplement only this first version. Explain your plan before making changes, and afterward tell me how to check the result."
- **Agent produced:** Replaced the placeholder with a responsive single-page explorer that fetches the CSV, parses quoted fields, filters eligible prices, computes city/state counts and medians, and renders an SVG chart and accessible table. Added the filtering explanation, dataset citation, and relative documentation link.
- **Checked or changed:** The first implementation draft used a simple comma split for CSV rows, which would have broken quoted values such as university names containing commas. I caught that during review of the CSV sample and replaced it with a quote-aware parser before finalizing. The five original files in `data/` were left untouched.

## 2026-11-20: Improving the Q1–Q5 charts and methodology

- **Asked:** "Please improve the existing Q1–Q5 sections of my College-Town Home Sales website.\n\nKeep the existing Q1 horizontal bar chart and display all 18 cities sorted highest to lowest, highlighting Davis, CA. Add a Q2 horizontal bar chart for the mean-versus-median percentage gap for every city using all rows, highlight Athens, GA, and preserve the table and explanation. Add a Q3 dumbbell chart comparing all-row and valid-price mean-price ranks, highlight rank changes, and preserve the table and explanation. Preserve Q4 and make all 11 campus areas visible with highlights for the largest increase and decreases. Preserve Q5 and make all 11 campus areas visible, highlighting the slowest area and all fastest ties while keeping sales counts. Correct the introductory methodology to list each question's filter rules explicitly. Keep Q1–Q5 independent of interactive filters, verify every chart, and do not change calculations unless an actual error is found."
- **Agent produced:** Updated `index.html` with the corrected per-question methodology, the Davis-highlighted Q1 chart, a complete all-row Q2 gap chart, a rank dumbbell chart for Q3, stronger Q4 increase/decrease highlights, and slowest/fastest highlights for Q5. Verified the displayed 18-city, 18-city, 18-city, 11-campus, and 11-campus results and preserved the existing tables.
- **Checked or changed:** Independently recomputed all five sections from the CSV with Python and checked the live page in a browser. The browser showed 18 Q1 rows, 18 Q2 rows, 18 Q3 rows, 11 Q4 rows, and 11 Q5 rows. It found no calculation error, so no numerical results were changed. I also confirmed the largest Q2 gap is Athens, GA at 32.8%, the Q3 rank changes affect Athens, Madison, and State College, the largest Q4 increase is Urbana-Champaign, and the four Q5 fastest ties are Illinois, Michigan, Virginia, and Wisconsin-Madison.

## 2026-11-20: Implementing Q1-Q5

- **Asked:** "Implement the plan: 将现有首页扩展为包含 Q1 至 Q5 的完整分析页面……"
- **Agent produced:** Replaced the existing page with five independent Q1–Q5 sections. Added dynamic CSV loading, valid-price filtering, all-row calculations for Q2–Q3, 2024–2025 campus median comparisons, and date-based days-on-market medians. Added horizontal bar, diverging bar, and slope charts, plus written answers and data tables.
- **Checked or changed:** Read `docs/data_description_sheet.md` before coding and kept `listing_id` as the row key. Verified the inline JavaScript parses without syntax errors and independently calculated Q2 and Q3 in Python. The independent check found that Athens, GA, Madison, WI, and State College, PA are the only cities with ranking changes. No original dataset file was modified.

## 2026-11-20: Implementing Q6-Q10

- **Asked:** "我现在已经打开了一新的窗口修改Q1-5 你先搞Q6-10"
- **Agent produced:** Added Q6-Q10 sections and dynamic controls to the existing page. Added Q6 campus tax-burden totals, Q7 exact-bedroom city medians, Q8 price-range days-on-market medians, Q9 city-and-year monthly counts, and Q10 campus-budget-bedroom distance counts and medians. Added bar, line, and summary chart elements for the new sections.
- **Checked or changed:** Independently calculated sample Q6-Q10 results in Python and tested Q7 with 3 bedrooms, Q9 with Davis and 2025, and Q10 with Urbana-Champaign, a $400,000 budget, and 3 bedrooms in the browser. Browser results matched the independent calculations. JavaScript syntax and secret scanning passed, and no dataset file was modified.

## 2026-11-23: Completing Part 3 interaction checks

- **Asked:** "part3还有哪些没做完 继续"
- **Agent produced:** Completed the remaining Part 3 browser checks for location, feature, living-area, comparison, reset, and table-sort interactions, and checked the page at mobile width.
- **Checked or changed:** Found and fixed mobile horizontal overflow caused by the filtered chart's minimum width inside the dashboard grid by allowing the grid child to shrink. The local browser now reports no horizontal overflow at 390px, loads 19 locations and 35,371 default matching sales, and all tested controls update the dashboard.

## 2026-11-30: Fixing submission and mobile review findings

- **Asked:** "解决下面的问题"
- **Agent produced:** Rewrote the README for repository visitors, changed mobile charts and tables to fit the viewport, switched map points to median city coordinates and added a contiguous-U.S. outline with coordinate guides, clarified dashboard matching-row versus valid-price counts, and corrected the fixed Q6 methodology text.
- **Checked or changed:** Kept all changes on a separate feature branch. Verified the P1 figures still match the CSV, checked for leftover README placeholders and horizontal-scroll chart rules, and ran whitespace and browser-layout checks.
