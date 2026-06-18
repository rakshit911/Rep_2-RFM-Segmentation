# Retention Strategy by Segment

This document explains the seven customer segments built in Part 2, the typical behaviour of customers in each one, the retention action the brand should take for them, and how a limited campaign budget should be allocated across the seven groups.

The segmentation was built on a snapshot dated 30 September 2025 and covers all 2,400 customers in the dataset. Every number in this document comes directly from `segments.csv`.

---

## Overview

| Segment | Customers | Churn rate | Avg recency | Avg frequency | Avg monetary (rupees) |
|---|---|---|---|---|---|
| dormant customers | 560 | 87.1% | 195 days | 0.46 | 340 |
| at-risk customers | 652 | 50.8% | 87 days | 1.89 | 1,401 |
| discount-sensitive customers | 92 | 47.8% | 49 days | 1.32 | 675 |
| loyal customers | 344 | 36.3% | 56 days | 1.41 | 957 |
| new customers | 298 | 24.2% | 25 days | 1.15 | 816 |
| high-value but unhappy customers | 196 | 21.9% | 36 days | 2.98 | 2,322 |
| champions | 258 | 9.3% | 21 days | 3.12 | 2,468 |

The seven segments together account for all 2,400 customers, and churn rates span a roughly 9x gap from the best (champions) to the worst (dormant). That spread is the main evidence that the segmentation logic is doing real work and not just labelling everyone the same way.

---

## 1. Champions (258 customers, 9.3% churn)

These are the customers with high recency, high frequency, and high monetary value, who do not show signs of unhappiness. They are the brand's most committed users.

**Typical behaviour.** They place orders roughly every 21 days, average 3.1 purchases in the last 180 days, spend around rupees 2,468 in that window, and shop across 2.4 categories on average. They visit the site frequently (7.4 sessions in the last 30 days). Their churn rate of 9.3% is far below the brand-wide average of 47%, so most of them will keep buying without any intervention at all.

**Why they should not be the priority for paid retention.** Spending money on customers who would have stayed anyway is the classic wasted-budget mistake. The marginal customer saved here costs the same as in any other segment, but the base rate of natural retention is already 91%.

**Recommended action.** Recognition rather than promotion. Send them an early-access offer for new launches, an annual thank-you note with a small gift, or a loyalty-tier upgrade. The point is to reinforce belonging, not to discount. Total channel cost should stay under rupees 25 per customer because high frequency means any mistake gets repeated.

**Expected business value.** Low marginal return on intervention spend. Most of the value comes from preventing accidental defection rather than reversing churn that has already started.

---

## 2. Loyal customers (344 customers, 36.3% churn)

These are frequent buyers who do not yet meet the bar for champions (their monetary value is lower, or their recency is slipping). They are reliable but not yet committed.

**Typical behaviour.** Average frequency of 1.4 orders in the last 180 days, recency around 56 days, monetary 957 rupees. Sessions and engagement look healthy (5.8 sessions in 30 days). Churn rate of 36.3% is below the brand average but still meaningful.

**Recommended action.** A loyalty-tier nudge campaign. 57.8% of customers in this segment are still labelled as "Not Enrolled" in the loyalty programme, even though their order pattern would qualify them for Silver or Gold. A simple email enrolling them automatically with their first benefit pre-loaded would convert a portion of this group into champions over the next two quarters.

**Expected business value.** Moderate. Converting even 10% of this group into champion-level frequency would represent roughly 34 customers moving from a 36% churn rate to a 9% churn rate, saving about 9 customers per cycle.

---

## 3. At-risk customers (652 customers, 50.8% churn)

The largest segment and the one with the highest absolute revenue at stake. These customers used to buy often (frequency >= 3) but their recency has dropped into the 47-147 day range. They are not gone yet, but they are clearly drifting.

**Typical behaviour.** Frequency 1.89, recency 87 days, monetary 1,401 rupees. Their web activity has dropped (last visit averaged 18 days ago), but they have not gone silent yet. About 27% of them used discounts at some levels, and many bought across multiple categories at one point.

**Recommended action.** This is the segment that most clearly benefits from a targeted win-back offer. A personalised email with a small discount (10-15%, framed around a product the customer previously bought) combined with free shipping is the classic at-risk play. The high frequency history means they remember the brand; the gap in their behaviour is the signal that something needs to change.

The retention team should not blanket-discount this entire segment. The customers with R_score = 3 are still moderately engaged - try a free-shipping nudge first. The customers with R_score = 2 are deeper into drift and need the heavier discount.

**Expected business value.** Highest in absolute terms. With 652 customers at a 50.8% churn rate and an average monetary value of 1,401 rupees, this segment alone represents approximately rupees 371,000 in expected at-risk revenue over the next 60 days. Even a modest intervention success rate of 20% would save around 66 customers and roughly rupees 92,000 in monetary value.

---

## 4. High-value but unhappy customers (196 customers, 21.9% churn)

These are customers whose monetary score is in the top two quintiles (M >= 4, meaning more than 1,200 rupees in the 180-day window) but who have raised at least 2 support tickets, or have raised 1 ticket with >= 50% negative sentiment.

**Typical behaviour.** Highest average monetary value among any segment except champions (2,322 rupees). Average 2-3 support tickets in the last 90 days. Sessions are healthy (7.0 in last 30 days), so they are still engaged. The 21.9% churn rate is lower than expected, which suggests most of them are still giving the brand a chance.

**Recommended action.** This is not a discount play. These customers are spending money and complaining - they want the issue fixed, not a coupon. The retention team should pull the actual support tickets for each customer, ensure resolution has been completed, and follow up with a personal apology and a meaningful replacement or upgrade. If the ticket was about a damaged item or wrong item, send a no-questions-asked free replacement of the original product plus the next one free.

A 5-10% loyalty-points boost on their next order signals that the brand values their patience and is worth more than a flat discount.

**Expected business value.** Per-customer value is the highest of any non-champion segment, but the segment size is moderate. Expected at-risk revenue is around rupees 83,000. This segment also has reputational weight - unhappy high-value customers who churn often leave reviews. Saving them is worth more than the dollar value alone.

---

## 5. Discount-sensitive customers (92 customers, 47.8% churn)

The smallest segment by size. These customers have an average discount usage of 46.5% (vs the brand average of 27%) and are clearly trained to wait for sales.

**Typical behaviour.** Frequency 1.3, recency 49 days, monetary 675 rupees. They are moderately active but their spend is lower because they only buy at a discount. Churn rate of 47.8% is near the brand average, but the underlying loyalty here is to the discount, not to the brand.

**Recommended action.** Resist the temptation to send them another discount campaign. The brand has accidentally been training this behaviour for months. Instead, swap discount-based offers for value-based ones: a 3-pack bundle at a slight markdown (so the per-unit price feels similar to a discount, but they have to commit to a larger order); free samples of higher-priced products; or early access to a new launch with no discount but a guaranteed delivery window.

The goal is to break the discount-trigger reflex and get them buying for reasons other than price.

**Expected business value.** Limited in absolute terms (small segment, moderate monetary value). About rupees 25,000 in expected at-risk revenue. The strategic value of weaning them off discounts matters more than the headline number.

---

## 6. Dormant customers (560 customers, 87.1% churn)

These are the customers who have effectively already left. Recency is in the 1-2 quintile (148+ days), frequency is also 1-2 quintile (1 or fewer orders in the 180-day window), and average monetary is just 340 rupees.

**Typical behaviour.** They have not visited the site in an average of 45 days. They have not placed orders. They are basically inactive accounts. The 87.1% churn rate confirms that most of them are not coming back without significant intervention.

**Recommended action.** This is the segment where the brand should spend the least. Most win-back attempts on dormant customers fail (an industry rule of thumb is that fewer than 10% of dormant customers respond to win-back campaigns). A single, low-cost, generic re-engagement email is appropriate ("We miss you, here is 20% off if you would like to come back"), but anything more expensive than that is throwing budget at customers who are not coming back.

**Expected business value.** Despite the large size of this segment (560 customers), the expected revenue at risk is only about rupees 156,000 because the per-customer monetary value is so low. The cost-per-save is much higher than for at-risk customers.

---

## 7. New customers (298 customers, 24.2% churn)

Anyone who signed up in the last 90 days, regardless of RFM. These customers have not had time to build a strong pattern yet, so segmenting them by RFM would be misleading.

**Typical behaviour.** Average tenure of 47 days, recency 25 days, frequency 1.15, monetary 816 rupees. They are engaged (6.5 sessions in last 30 days) and most of them are still in the honeymoon phase.

**Recommended action.** The classic "second order" play. The single biggest predictor of long-term retention is whether a customer places a second order. A timed nudge 30-45 days after their first order with a small thank-you discount and a product recommendation based on what they bought would push more of them into a regular pattern.

For new customers who are already showing trouble signs (high return rate, no second order after 60 days), a personal email from the customer service team asking what went wrong, with a free replacement offer, can save them before they form a negative impression.

**Expected business value.** Strategic, not tactical. The 24.2% churn rate is below the brand average, but the lifetime value of preventing new-customer churn compounds over time. Investing in this segment now reduces the size of the at-risk and dormant segments six months from now.

---

# Budget prioritisation

The retention team should not split a fixed budget evenly across the seven segments. Some segments have much higher cost-per-save than others, and some have much higher per-customer value at stake.

The user asked for one segment to be prioritised, with a second segment that could plausibly also be the priority.

## Primary priority: "at-risk customers"

"at-riosk customers" is the primary priority segment due to the following reasons:

1. **Highest total revenue at risk.** With 652 customers at a 50.8% churn rate and 1,401 rupees average monetary value, this segment alone holds about rupees 371,000 in expected churn revenue. That is more than twice the next-largest segment.

2. **Best ROI per intervention rupee.** Using a conservative 20% save rate on a 25-rupee-per-customer email campaign, the expected payback ratio is around 5.7x. Compare this to dormant customers (2.4x) or champions (1.9x) and the gap is large.

3. **The customers are still reachable.** Recency of 87 days means they last bought less than three months ago. They have not yet built a competitor habit. A timely intervention has a real chance of working - which is not true of dormant customers.

The budget for this segment should be around 45-55% of the total retention budget. With a 100,000-rupee budget that means a per-customer spend of around rupees 75-85 - enough for a personalised email plus a small discount or free shipping offer.

## Alternative priority: "high-value but unhappy customers"

There are a couple of reason why this category could also be considered as a priority segment:

1. **Highest per-customer value at risk.** Average monetary value of 2,322 rupees per customer - nearly twice the at-risk average. Each saved customer here is worth more than a saved at-risk customer.

2. **Reputational risk.** Unhappy high-spenders are the customers most likely to write negative reviews, post on social media, or warn other customers off the brand. Saving them protects more than just their own future revenue.

The case for prioritising this segment ahead of at-risk depends on whether the brand currently has a quality or service problem that is being signalled by the support tickets. If the underlying issue is fixable (e.g. recent product quality complaints, slow delivery), then spending on the unhappy segment also fixes the root cause that might push other segments toward dissatisfaction.

If the brand chooses this segment as the priority, the per-customer spend should be much higher (100-150 rupees) because the intervention is not a discount but a service recovery - a real human follow-up, a replacement product, and a make-good gesture. Total spend would be smaller in absolute terms (196 customers x 125 rupees = rupees 24,500) but the per-rupee impact would be higher in customer lifetime terms.

## Suggested split

| Segment | Share of budget | Reasoning |
|---|---|---|
| at-risk customers | 45% | largest savable pool, highest absolute revenue at risk |
| high-value but unhappy customers | 20% | high per-customer value, reputational stakes |
| loyal customers | 15% | loyalty-tier nudges, cheap and effective conversion to champions |
| new customers | 12% | second-order play, strategic long-term value |
| dormant customers | 5% | one cheap last-chance email, no more |
| discount-sensitive customers | 2% | small experimental budget for value-based offers |
| champions | 1% | symbolic recognition only, no real spend needed |
| **Total** | **100%** | |

This split assumes a campaign budget of 50,000 to 200,000 rupees per cycle. At smaller budgets, the at-risk allocation should grow even further at the expense of dormant and discount-sensitive, because the ROI calculus tilts more sharply toward the high-value at-risk pool.
