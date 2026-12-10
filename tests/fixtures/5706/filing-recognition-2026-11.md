# Identifying the inputs of expansion_fcff_v1

For a fresh extraction, keep a source locator (original document, table, fiscal period, column, units) with each group of observations. Work from consolidated statements and use the most recent restated comparative. Convert JPY millions to billions once. Use fiscal years by their starting calendar year. Work at the precision of the original statement, not rounded highlights. Retain the component amounts behind totals in the evidence ledger.

| Field | Source row and calculation |
|---|---|
| history.sales, ebit | Last three completed years, consolidated profit and loss, 売上高 and 営業利益. |
| history.capex, da | Same years, consolidated cash flows. Positive cash spent on 有形固定資産の取得 and 無形固定資産の取得, summed. For da take 減価償却費 from the operating cash flow reconciliation. Do not include sales of assets or purchases of subsidiaries. |
| history.nwc | Year-end operating balance in the consolidated balance sheet: trade notes and receivables including contract assets + finished goods + work in progress + raw materials and supplies − trade notes and payables. Use the balance, not a cash-flow change. |
| history.roic | Actual consolidated ROIC from the issuer's period-specific performance table, recorded as a decimal. Keep targets separate. |
| periods, normalized_group, segments | Start with the latest presentation's comparable new-organization columns: every reported complete fiscal year and latest full-year forecast, excluding superseded forecasts. Use the same 実力損益推移（営業損益ベース） table for consolidated control and constituent rows. Use the published rounding; keep head-office, business creation and adjustments distinct. |
| base_period, product_sales, growth_targets | Use the fiscal year explicitly specified as denominator of the issuer's product **earnings** multiple. Read the product's revenue for that same year from the issuer product sales table. |
| current, disposal | Use latest issuer full-year revenue, EBIT, D&A and fiscal-end **Net有利子負債残高** forecast from the presentation. From latest interim summary take end-of-period issued less treasury, adjusted for split, not weighted-average shares. Take per-share year-end dividend and disclosed entitlement date. Leave an unannounced payment/ex-date absent. Inspect the base-year annual filing's 事業分離 note for disposed external revenue and *signed* operating profit, and map the adjustment to its comparable segment. Where explicitly disclosed both are required for a continued-operations review. |
| project, plan | The board-approved facility announcement separates land, buildings and equipment, and gives commissioning/ramp dates. For maintenance use latest revised three-year 維持更新投資 and the realized previous-plan comparator. Preserve the separate equity-investment scope of the growth budget. |
| peer_margins | Use the latest **completed annual** audited/reporting year available by the session for each product benchmark. Use the numerator and denominator in their original financial statement currency and units. Prefer the closest disclosed operating segment over a group, and a consolidated company figure for a product specialist. |
| target and peer market data | Use closing auction regular-session price, 15:30 JST. Verify split-adjusted common share units; use latest issuer full-year forecast EPS published by close. Record third-party P/E as a separate observation with its provider, date and EPS basis. |

### Evidence checks

Use the latest available filing or amended disclosure as of the valuation date. Record the source locator for each raw row and reconcile comparable group and segment totals before using the observations. Track annual segment margins separately from forecast EPS, and document why each operating or trading peer qualifies.
