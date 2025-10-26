Dashboard Summary 
This workspace contains utilities and output to help convert your Power BI report into a short stakeholder PowerPoint summary.

## What I inspected
- Power BI report: `Global_Furniture_Dashboard.pbix`
- Dataset: `Big_Shop_Sales.xlsx` (sheet: `Raw_Data`, 909 rows, columns: Salesperson, Product, Region, Customer, Date, Item Cost, No.Items)

## Key findings (from the dataset)
- Total Sales (computed as Item Cost * No.Items): 2,361,789.32
- Total Items sold: 8,516
- YoY growth (last two years in data): 5.44% (computed from yearly sales)

Note: The dataset does not include an explicit Profit column, so Profit could not be computed directly.
- `ts_sales.png`, `region_sales.png`, `top_products.png` — generated chart images.


## Assumptions & notes
- Assumed `Item Cost` is the unit sale price. If `Item Cost` is a cost value rather than price, Sales calculation will be incorrect and we should locate the actual sale price column.
- Growth % is computed using total sales for the last two full years present in the data.

## Suggested next steps
- If you want a more polished deck, I can: update slide layouts, add consistent color theme, increase chart resolution, and add annotations/insights per chart.
- If you want Power BI screenshots instead of these matplotlib charts, export 3–5 report pages as PNG and I will insert them into the deck and finalize the narrative.

## Contact / Usage
Open the generated PPT in PowerPoint and edit content as needed. If you'd like, tell me which option above you'd like me to take next and I will prepare the final deck.

## PPT slide-by-slide summary (ready to paste)

Slide 1 — Title
- Title: Global Furniture — Dashboard Summary
- Subtitle: Sales & Performance Overview
- Footer: Prepared for: Business Stakeholders | Date: 26 Oct 2025
- Speaker note: One-line purpose: present topline sales performance, trends, and recommended actions.

Slide 2 — Executive Summary (1 slide)
- Bullets:
	- Total Sales (period): 2,361,789.32
	- Total Items sold: 8,516
	- Recent YoY growth (latest two years): +5.4%
	- Quick takeaway: Overall growth is positive but modest — investigate region/product variance to prioritize actions.
- Speaker note: Highlight topline metrics in 30–45 secs; segue to trend slide.

Slide 3 — Key KPIs (1 slide)
- Visual placeholders (left-to-right or three cards): 
	- Card 1: Total Sales — 2,361,789.32
	- Card 2: Total Items — 8,516
	- Card 3: Growth % (YoY) — 5.44%
- Optional small KPIs (below cards): Avg order value, Top salesperson, Top product (if desired)
- Speaker note: Call out the meaning behind each KPI and whether they meet expectations.

Slide 4 — Trend Analysis (Time-series) (1 slide)
- Title: Monthly Sales Trend
- Placeholder: Full-width time-series chart of monthly sales (insert `ts_sales.png` or Power BI line chart)
- Bullets (right or below):
	- Recent pattern: seasonality / peaks months (call out top months)
	- Comment on trend slope and any notable spikes/dips
- Speaker note: Explain the trend and link any spikes to promotions or events if known (30–60s).

Slide 5 — Regional Performance (1 slide)
- Title: Sales by Region
- Visuals: bar chart of sales by region (insert `region_sales.png` or Power BI visual)
- Bullets:
	- Highest performing region: [Region name — top of chart]
	- Underperforming region(s): [region names]
	- Suggested action: allocate marketing/support to underperforming but high-potential regions
- Speaker note: Point out where growth is concentrated and where to focus improvements.

Slide 6 — Product Performance (1 slide)
- Title: Top Products & Category Insights
- Visuals: top 5 products by sales (insert `top_products.png` or Power BI visuals)
- Bullets:
	- Top 3 products contribute X% of sales (estimate from chart)
	- Consider increasing inventory or promotions for high-margin top sellers
- Speaker note: Use this slide to recommend product-level actions for revenue optimization.

Slide 7 — Customer & Sales Channel Notes (optional / 1 slide)
- Bullets:
	- If available: repeat purchase patterns, key customers, channel performance (online vs offline)
	- Suggested action: prioritize retention promos for high-value customers
- Speaker note: Use if dashboard contains customer segmentation; otherwise omit.

Slide 8 — Recommendations (1 slide)
- Bulleted recommendations (clear, prioritized):
	1. Investigate underperforming regions — run targeted promotions and sales support.
	2. Promote top-selling and high-margin products — ensure inventory & targeted marketing.
	3. Run campaign in months before seasonal dip to smooth sales volatility.
	4. Add profit metrics into dashboard (if cost data available) to move from Revenue -> Margin focus.
- Speaker note: Present top 3 recommendations and expected impact.

Slide 9 — Next steps & Ask (1 slide)
- Bullets:
	- Action owners and timing (e.g., Sales lead: region reviews — within 2 weeks)
	- Data needs: include profit/cost data, more granular channel metrics, or customer lifetime metrics
	- Request: Approve focused campaign for top 2 regions/products
- Speaker note: Close with a clear ask and owners.

Slide 10 — Appendix / Data sources (1 slide)
- Bullets:
	- Dataset: `Big_Shop_Sales.xlsx` (sheet: Raw_Data)
	- Key columns used: Salesperson, Product, Region, Customer, Date, Item Cost, No.Items
	- Notes: Sales computed as Item Cost * No.Items. Profit not available in dataset.
- Speaker note: Mention any calculation assumptions and how to get more detailed analyses.

## One-paragraph executive blurb (use on Title or Executive Summary slide)
Overall sales for the period totaled $2.36M with 8,516 items sold and modest YoY growth of 5.4%. Monthly trends show seasonal peaks and steady growth; however, regional and product-level variance suggests opportunities to lift overall performance through targeted promotions in underperforming regions and inventory prioritization for top-selling items. We recommend immediate regional reviews, product-focused promotions, and adding margin metrics to the dashboard to shift focus from revenue to profitability.


