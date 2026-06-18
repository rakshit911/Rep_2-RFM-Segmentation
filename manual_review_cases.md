# Manual Review Cases

This document lists 13 customers from the dataset where the rule-based segment assignment is not obvious. For each one, the customer's key feature values are listed and a short explanation walks through what is conflicting and what the recommended action would be.

All 13 are customer IDs pulled from `segments.csv`.


---

## Case 1 - CUST01148

- Segment assigned: at-risk customers
- Recency: 128 days. Frequency (180d): 7. Monetary (180d): 5,448 rupees
- Sessions (30d): 1. Last visit: 26 days ago. Category diversity: 5
- Ticket count (90d): 0. Loyalty tier: Not Enrolled
- Actual churn: 1

The issue here is that this customer has the highest monetary value (5,448 rupees) and bought across 5 categories. Therefore, they look like a champion but they have not visited the site in 26 days and only had a single session in the past month. Their RFM score of R=2, F=5, M=5 puts them in the at-risk bucket because of the recency drop, but the segmentation does not capture how good they were until very recently. They might be a churning champion, not a regular at-risk.

Recommendation: high-touch outreach. A personal email from a customer manager, not an automated campaign. Reference their past ordered items ("we noticed you usually buy from skin care and fragrance...") to make it more personal. Worth a few hundred rupee intervention given the historical value.

---

## Case 2 - CUST00883

- Segment assigned: at-risk customers
- Recency: 126 days. Frequency (180d): 2. Monetary (180d): 4,600 rupees
- Sessions (30d): 1. Last visit: 21 days ago. Category diversity: 2
- Ticket count (90d): 0. Loyalty tier: Not Enrolled
- Actual churn: 0

Similar story to CUST01148 but with lower frequency. The 4,600 rupees in 2 orders means this customer is a bulk or high-ticket buyer (~ 2,300 rupees per order). The recency and web activity both suggest churn although they have not raised support tickets, so dissatisfaction does not seem to be the issue.

Recommendation: this customer is a candidate for the loyalty programme enrolment offer - they would qualify for Gold tier based on past spend, but they are not currently enrolled. A "you have earned Gold status, here is your welcome benefit" email might re-anchor them to the brand.

---

## Case 3 - CUST02350

- Segment assigned: at-risk customers
- Recency: 132 days. Frequency (180d): 3. Monetary (180d): 3,619 rupees
- Sessions (30d): 1. Last visit: 21 days ago. Category diversity: 3
- Ticket count (90d): 0. Loyalty tier: Not Enrolled
- Actual churn: 0

Variant of cases 1 and 2 with moderate frequency. Three orders worth 3,619 rupees means a per-order value of around 1,200 rupees, which is solid mid-tier behaviour. The recency drift is the only red flag. No support issues.

Recommendation: standard at-risk win-back email is appropriate. Discount 10%, free shipping, framed around a recent product launch in one of the 3 categories they bought from. Lower priority than cases 1 and 2 because the per-customer monetary value is smaller.

---

## Case 4 - CUST01430

- Segment assigned: high-value but unhappy customers
- Recency: 5 days. Frequency (180d): 3. Monetary (180d): 2,363 rupees
- Sessions (30d): 11. Last visit: 3 days ago. Category diversity: 3
- Ticket count (90d): 3. Negative ticket rate: 33%. Loyalty tier: Silver
- Actual churn: 0

The customer's RFM scores are R=5, F=4, M=4 - those are champion-level numbers. But they raised 3 support tickets in the last 90 days, one of which was negative-sentiment. The high-value-but-unhappy rule pulled them out of the champion bucket because of the ticket pattern, but the recent activity says they are still very engaged (11 sessions in 30 days, last visit 3 days ago).

Recommendation: this is a customer the brand needs to be careful with. The data suggests someone who is highly engaged with the brand but has had service issues. Resolve their open tickets if any are still open, and consider an apology gesture (free product, loyalty-points top-up). Do not send them a discount as it would look transactional. They can be converted into a champion by proper  follow-through.

---

## Case 5 - CUST00990

- Segment assigned: loyal customers
- Recency: 167 days. Frequency (180d): 3. Monetary (180d): 3,332 rupees
- Sessions (30d): 6. Last visit: 37 days ago. Category diversity: 2
- Ticket count (90d): 0. Loyalty tier: Not Enrolled
- Actual churn: 0

The segment label "loyal customers" does not fit the behaviour. With recency at 167 days (R_score = 1, lowest quintile), they should be in dormant or at-risk customers. The frequency of 3 in 180 days pushed them through the F >= 4 rule (because F_score = 5 is anyone with frequency >= 2), and recent web activity (last visit 37 days ago, 6 sessions in 30 days) confirmed loyalty-customer status. But the recency points towards highly dormant behaviour.

Recommendation: treat as dormant for outreach purposes. The segmentation rules are technically correct but the underlying behaviour is bordering on lost. A win-back email with a moderate discount would be appropriate. If this customer does not respond, accept that they may be gone. This is also a flag that the rule for "loyal customers" might need to add a maximum recency check (e.g. R_score >= 3).

---

## Case 6 - CUST01028

- Segment assigned: dormant customers
- Recency: 173 days. Frequency (180d): 1. Monetary (180d): 2,809 rupees
- Sessions (30d): 6. Last visit: 45 days ago. Category diversity: 1
- Ticket count (90d): 0. Loyalty tier: Silver
- Actual churn: 1

This customer made a single very large order around 6 months ago (2,809 rupees in one purchase, 1 category, no further activity since). The dormant label is technically right, but the historical value is so high that a generic dormant-customer email feels wrong.

Recommendation: targeted re-engagement. Reference the specific category they bought from before. A small discount (15%) plus a recommendation of complementary products. Worth a slightly higher intervention spend than typical dormants because the one purchase they did make was substantial.

---

## Case 7 - CUST00108

- Segment assigned: new customers
- Days since signup: 68. Frequency (180d): 1. Monetary (180d): 1,074 rupees
- Return rate (180d): 100%. Ticket count (90d): 1 (negative). Loyalty tier: Not Enrolled
- Actual churn: 1

A new customer (signed up 68 days ago) who placed one order, returned the entire thing, and raised a negative ticket about it. The segment label is "new customers" because of the tenure rule, but this customer is clearly leaving.

Recommendation: Their first impression was bad. The customer care team should review the return reason directly (was it product quality? wrong item? misleading description?) and reach out personally. Offer a different product they might like, with free shipping and no further questions about the return. If they do not respond, no further spend.

---

## Case 8 - CUST00251

- Segment assigned: new customers
- Days since signup: 56. Frequency (180d): 1. Monetary (180d): 967 rupees
- Return rate (180d): 100%. Ticket count (90d): 1 (negative). Loyalty tier: Not Enrolled
- Actual churn: 1

Almost identical to CUST00108 but worth less intervention spend because the monetary value is slightly lower.

Recommendation: same as case 7 but lower priority. Send a friendly checkup email or even a call from a customer care agent, not an automated campaign. If no response, accept the churn.

---

## Case 9 - CUST00652

- Segment assigned: at-risk customers
- Recency: 75 days. Frequency (180d): 2. Monetary (180d): 2,138 rupees
- Sessions (30d): 13. Last visit: 13 days ago. Category diversity: 2
- Avg discount used: 50.5%. Loyalty tier: Gold
- Actual churn: 0

The customer is highly active on the website (13 sessions in 30 days) but only buys when there is a big discount available (50.5% average discount). They are a Gold loyalty member with decent monetary value. The at-risk label is because recency dropped to 75 days, but the web activity contradicts that.

Recommendation: this customer is engaged but waiting for the next sale. Do not send another discount - it confirms the wait-for-sale pattern. Instead, send a "Gold member exclusive" non-discount offer like early access to a new launch or a free gift with their next order, therefore breaking the price trigger.

---

## Case 10 - CUST00691

- Segment assigned: at-risk customers
- Recency: 61 days. Frequency (180d): 2. Monetary (180d): 1,223 rupees
- Sessions (30d): 14. Last visit: 18 days ago. Category diversity: 1
- Avg discount used: 52.0%. Loyalty tier: Not Enrolled
- Actual churn: 0

Similar pattern to 00652 but smaller monetary value and not enrolled in loyalty. Heavy discount user with active web behaviour. Single category buyer.

Recommendation: try enrolling them in the loyalty programme as a status nudge, paired with a non-discount benefit (free sample, points multiplier on next order). Lower spend than 00652 because the historical monetary value is much lower.

---

## Case 11 - CUST00006

- Segment assigned: high-value but unhappy customers
- Recency: 51 days. Frequency (180d): 4. Monetary (180d): 2,989 rupees
- Sessions (30d): 2. Last visit: 1 day ago. Category diversity: 3
- Ticket count (90d): 2. Negative ticket rate: 100%. Loyalty tier: Silver
- Actual churn: 0

A high-spending customer (2,989 rupees across 4 orders, 3 categories) who raised 2 support tickets in 90 days, both with negative sentiment. They visited the site yesterday. They have not churned despite this - probably because their basic engagement is high.

Recommendation: same playbook as case 4 (CUST01430). The two tickets need follow-up. If the issues have been resolved, a personal apology and a real make-good gesture. If not yet resolved, escalate operationally. The fact that they visited yesterday means the customer still engages but needs immediate attention.

---

## Case 12 - CUST00726

- Segment assigned: at-risk customers
- Recency: 98 days. Frequency (180d): unknown (no orders in 180d). Monetary (180d): 4,850 rupees
- Sessions (30d): low. Last visit: a while ago. Category diversity: 4
- Ticket count (90d): 0. Loyalty tier: not enrolled
- Actual churn: 0

A multi-category buyer (4 categories) with very high monetary value (4,850 rupees) who has gone quiet for 98 days. They have not churned yet but the segmentation rule put them in at-risk because R_score is 2.

Recommendation: similar to case 1 (CUST01148) - high-touch personal outreach. Multi-category buyers are particularly valuable because they are not easily replaced by a competitor that only does skin care. Reference their breadth of past purchases. Worth a few hundred rupee per-customer spend.

---

## Case 13 - CUST01189

- Segment assigned: loyal customers
- Recency: 161 days. Frequency (180d): 2. Monetary (180d): 2,721 rupees
- Sessions (30d): low. Last visit: distant. Category diversity: 2
- Ticket count (90d): 0. Loyalty tier: enrolled
- Actual churn: 1

Another case where the "loyal customers" label conflicts with the underlying behaviour. With 161 days since last order and only 2 orders in the 180-day window (one of which was probably right at the edge), this looks more like at-risk or dormant than loyal. The actual churn label confirms this is a customer who is leaving.

Recommendation: same as case 5 (CUST00990) - treat as dormant for outreach. This type of cases can be abvoided by tightening the recency threshold.

---

# Summary

| Customer | Segment | Why ambiguous | Suggested action level |
|---|---|---|---|
| CUST01148 | at-risk | champion-grade history but going dark | high (personal outreach, rupees 200+) |
| CUST00883 | at-risk | high monetary, dropped activity | high (loyalty enrolment offer) |
| CUST02350 | at-risk | moderate spend, recency drift | medium (standard win-back) |
| CUST01430 | high-value unhappy | champion-grade RFM + complaints | high (service recovery) |
| CUST00990 | loyal | label disagrees with high recency | medium (treat as at-risk) |
| CUST01028 | dormant | high single-order value | medium (targeted winback) |
| CUST00108 | new | new + 100% returns | low-medium (one personal email) |
| CUST00251 | new | same pattern as CUST00108 | low (one personal email) |
| CUST00652 | at-risk | active site visits, discount waiter | medium (non-discount benefit) |
| CUST00691 | at-risk | discount waiter, lower value | low (loyalty enrolment) |
| CUST00006 | high-value unhappy | all-negative tickets, still visiting | high (service recovery) |
| CUST00726 | at-risk | multi-category, high value, going quiet | high (personal outreach) |
| CUST01189 | loyal | label disagrees with high recency | low (treat as at-risk) |

The cases marked "high" or "high-medium" priority should get hand-touched outreach. The "low" ones can be handled by standard segment campaigns.
