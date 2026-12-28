# CRM Analytics: From Customer Insights to Business Strategy

An individual Excel case study by **Sinem Ceylan**, completed during the Miuul Data Analytics Bootcamp.

## Business question

How can an e-commerce business use customer experience, purchase behaviour and customer value to prioritise retention and cross-selling initiatives?

I combined three analyses in a single CRM strategy: customer satisfaction and Net Promoter Score (NPS), invoice-level market basket analysis, and rule-based customer segmentation using recency and frequency (RF), with monetary value used to profile each segment.

![Customer and sales shares for Champions and Loyal Customers](figures/customer_value_concentration.png)

## Dataset and scope

| Metric | Verified result |
|---|---:|
| Transaction line records | 93,868 |
| Distinct invoices | 15,199 |
| Distinct purchasing customers | 3,944 |
| Survey responses with NPS scores | 3,944 |
| RF segments | 10 |

The transaction extract covers 13 November 2021–21 November 2022. The workbook uses 22 November 2022 as the recency reference date. The educational data was supplied by Miuul. Its original provenance and redistribution licence were not established in the materials available for this case study; **the original workbook, record-level transaction data and customer identifiers are not included**. All published tables are aggregate summaries. The source workbook was prepared for an educational exercise and is not represented as a live production dataset.

## Methods and findings

### 1. Customer experience and NPS

I classified 3,944 survey responses as detractors (0–6), passives (7–8) and promoters (9–10). I compared 14 experience criteria using a weighted rating index and Pearson correlations with overall satisfaction.

| NPS group | Responses | Share |
|---|---:|---:|
| Detractors | 587 | 14.9% |
| Passives | 2,571 | 65.2% |
| Promoters | 786 | 19.9% |
| **NPS** | | **+5.0 points** |

Website / App Performance had the lowest weighted satisfaction index (41.7 out of 100) and a positive correlation with overall satisfaction (r = 0.520). Product variety had the strongest observed correlation (r = 0.659). These findings suggest where further investigation and controlled improvements may be useful.

![NPS category distribution](figures/nps_distribution.png)
![Weighted satisfaction index and correlation with overall satisfaction](figures/satisfaction_priority_map.png)

### 2. Market basket analysis

The anchor product, *Jam Making Set With Jars*, appeared in 217 of 15,199 invoices. The mean number of line items was **11.69** for anchor-product invoices versus **6.18** for all invoices (1.89× the overall mean). This is a difference in invoice composition, not evidence of higher revenue or a causal effect of the anchor product.

I calculated support, confidence and lift using distinct invoice-level product sets. Selected associations include:

| Associated product | Joint invoices | Confidence | Lift |
|---|---:|---:|---:|
| Jam jar with pink lid | 8 | 3.7% | 9.83× |
| Jam jar with green lid | 7 | 3.2% | 8.31× |
| Jam making set printed | 21 | 9.7% | 7.87× |
| Set of 3 cake tins (pantry design) | 26 | 12.0% | 6.70× |
| Recipe box (pantry yellow design) | 14 | 6.5% | 4.90× |

High lift can occur for uncommon products. I would prioritise candidates using joint counts and confidence alongside lift, then validate them with a controlled cross-sell test.

![Mean invoice line counts](figures/basket_size_comparison.png)
![Selected association rules ranked by lift and joint invoice counts](figures/basket_association_lift.png)

### 3. RF customer segmentation and value profiling

I used the elapsed time since the most recent purchase and distinct invoice count to classify 3,944 customers into 10 rule-based segments. I compared their historical sales value using quantity × unit price.

- **Champions and Loyal Customers:** 675 customers (17.1%) accounted for 62.6% of historical sales value.
- **At Risk:** 146 customers (3.7%) had completed an average of 4.84 invoices and had gone an average of 126.83 days without purchasing as of the reference date. Their combined historical sales value was 74,797.72 in the dataset's monetary units (3.9% of the total). This is historical sales, not a forecast of recoverable revenue.
- **Hibernating:** 1,422 customers (36.1%) accounted for 10.4% of historical sales value.

![Customer share and sales share by RF segment](figures/rf_segment_profile.png)

## Recommended business actions

| Area | Proposed action | How to evaluate |
|---|---|---|
| Customer experience | Investigate website/app performance and checkout friction; test targeted improvements. | NPS, experience index, checkout completion; compare against a control or prior comparable period. |
| Cross-selling | Test relevant product recommendations or bundles on anchor-product pages. | Attach rate, incremental order value and contribution margin; compare against a randomised holdout. |
| Retention | Prioritise the 146 At Risk customers for a staged win-back campaign; maintain a holdout group. | Incremental reactivation, repeat orders, incremental contribution margin and unsubscribe rate. |

The original proposal suggested a 60-day win-back campaign with a 15–20% gross reactivation target. This is a proposed benchmark, not a measured uplift or campaign result. Its feasibility depends on margins, offer costs, contact permissions and the holdout response.

## Tools and skills demonstrated

- Microsoft Excel: pivot tables, lookup/mapping logic, statistical summaries, customer-level aggregation and charts
- Customer experience analytics: NPS, weighted rating index, correlation-based prioritisation
- Market basket analysis: invoice grouping, support, confidence and lift
- RF segmentation and monetary-value profiling
- Executive communication: translating analytical findings into testable business recommendations

## Reproducibility and limitations

See [methodology and validation notes](methodology.md) for definitions and checks. The aggregate CSVs in [`aggregates/`](aggregates/) contain the figures used for this version of the portfolio; they do not contain source records or personal identifiers. The English figures were recreated from the validated aggregate results for portfolio presentation.

No recommendation was implemented or experimentally validated as part of the educational exercise. Correlations and basket associations do not establish causality; RF categories are not trained churn predictions. Survey selection, sampling, data preparation and the provenance of the classroom extract can limit generalisation.

## Acknowledgement

I completed this project individually as part of the Miuul Data Analytics Bootcamp. I thank Miuul for providing the educational datasets and learning environment.
