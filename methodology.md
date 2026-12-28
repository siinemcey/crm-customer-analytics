# Methodology and validation

## Analysis grain and data checks

The workbook supplied for this individual case study contains 93,868 transaction lines, 15,199 distinct invoice IDs and 3,944 distinct customer IDs. All 93,868 transaction rows in the supplied extract have a populated ID, invoice, product, quantity, date, unit price and customer key; quantity and price are positive. This describes the prepared extract, not the upstream data. The row IDs are distinct. Historical sales value reconciles to the customer summary (1,929,764.07 in dataset monetary units), and distinct-invoice frequencies summed across customers reconcile to the 15,199 invoices.

The survey contains 3,944 valid NPS responses, all with ratings between 0 and 10. There are 3,944 distinct customer IDs in the survey. The aggregate counts are independently recomputed from the source sheets. Raw data and IDs are excluded from the public package.

## Customer experience

- NPS = 100 × (number of promoters − number of detractors) / valid responses. Promoters score 9–10, passives 7–8 and detractors 0–6. The resulting NPS is +5.0456 points; NPS is a score on a −100 to +100 scale, not a percentage.
- The workbook uses a specific 1–5 rating-to-index mapping: 1 → 0, 2 → 20, 3 → 50, 4 → 80, 5 → 100. The index for a criterion is the arithmetic mean of these mapped scores. This weighted index is not a standard CSAT top-box percentage. The criterion labels and 14 index values are shown in `aggregates/satisfaction_criteria.csv`.
- Importance is operationalised as Pearson's correlation between the original 1–5 criterion rating and the overall satisfaction rating. It measures linear association, not causal importance. The strongest r is 0.65855 (Product Variety); the Website / App Performance index is 41.6912 and its r is 0.51958.

## Market basket analysis

- Each invoice is one basket. Mean line count = number of included transaction rows / number of distinct invoices. A line is not the same as a unit of quantity or a distinct product. The full set contains 93,868 lines across 15,199 invoices (mean 6.17593, median 4). Anchor-containing invoices contain 2,536 lines across 217 invoices (mean 11.68664, median 8).
- Relative basket line count = 11.68664 / 6.17593 = 1.89229. The original presentation used the overall median (4) as if it were the overall mean, giving approximately 2.9×. The portfolio uses a mean-to-mean comparison and reports 1.89×. A median-to-median comparison would be 2.00×.
- For each association rule, form a set of distinct product names per invoice, trimming leading/trailing whitespace. Anchor A = Jam Making Set With Jars. For a selected product B:
  - Joint support = number of invoices containing both A and B / 15,199.
  - Confidence(A → B) = number of invoices containing both / 217.
  - Lift(A → B) = confidence / (number of invoices containing B / 15,199).
- The published rule figures are recomputed using unique invoice-product membership rather than counting repeated rows. For example, pink-lid jam jars: 8 joint invoices, 57 invoices containing the consequent, 3.69% confidence and 9.83× lift. Sparse associations require caution. The examples are selected rules, not an exhaustive ranked rule list.

## RF segmentation and monetary profiling

- Recency (R): elapsed days from 22 November 2022 at 12:50 to the most recent invoice timestamp.
- Frequency (F): distinct invoices per customer.
- Monetary value (M): sum of line quantity × line unit price per customer. Monetary value profiles the groups; it does not determine the segment labels in this workbook.
- The workbook assigns 1–5 recency and frequency scores and uses an RF rule mapping to 10 named segments. The segment summary was independently grouped from the workbook's customer-level analysis, and monetary totals and frequency sums were checked against raw invoices and sales values. This is not a predictive churn model. The original customer summary stores its scores and segment labels as saved outputs; this review does not claim to independently reconstruct every original scoring threshold.
- Customer share = segment customer count / 3,944. Historical sales share = segment historical sales value / 1,929,764.07. Rounded recency and invoice-count means are included in the aggregate CSV.

## Campaign evaluation plan

The win-back and cross-sell strategies are proposals. Use eligible contacts and a randomised holdout where feasible; compare gross response, incremental response versus holdout, value net of incentives and incremental contribution margin over the observation window. Do not extrapolate historical revenue into recoverable sales without behavioural or experimental evidence.

## Public data handling

The underlying dataset was provided by Miuul for educational use. This repository draft contains no original workbook, row-level records, customer IDs, invoices or personal data. The aggregate tables and recreated figures document the analysis rather than offering the source data for redistribution. Source-data access and any further redistribution require the provider's applicable permission.
