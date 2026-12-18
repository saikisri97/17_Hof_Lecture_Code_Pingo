# Control Tower & Integration — teaching script

Use with the current 25-slide class deck. Planned chapter time: 65 minutes, including the HTML activity. The central causal trace is slides 8–11; the complete cost comparison is slide 17. This is a separate case from the sustainability delivery order.

## 1. Establish the model

Say: “There is one product, measured in cartons, and three stages: retailer, distributor and factory. Customers normally buy 10 cartons/week. In weeks 6–8 they buy 12.”

The settings are hypothetical teaching assumptions:

- Each stage starts with **20 available cartons** and **zero backlog**.
- Goods transport/production takes **two weeks**.
- An order takes **one week** to reach the next stage.
- Initially 10 cartons are scheduled to arrive in each of the next two weeks.
- A separate **20-carton buffer** forms part of the target supply.

Explain: “Stock is available goods. Incoming supply is confirmed goods not yet received. Backlog is requested goods still owed. Supply position = stock + incoming − backlog. The starting stock and target buffer are separate assumed settings.”

## 2. Why demand 12 creates retailer order 18

Week 6, after receiving and serving customers:

**20 previous stock + 10 received − 12 supplied = 18 ending stock.**

Position before the new order:

**18 stock + 20 confirmed incoming − 0 backlog = 38 cartons.**

Say: “Position includes goods already ordered, so we do not order replacements for them again.”

Target coverage is two weeks for goods plus one week for order information:

**2 + 1 = 3 weeks.**

The local rule treats the latest demand, 12, as the demand estimate:

**Target = 20 buffer + 12/week × 3 weeks = 56 cartons.**

**Order = 56 target − 38 position = 18 cartons.**

Say: “The order contains both replenishment and a stock correction. That is why it differs from the 12 cartons customers bought.”

## 3. Follow the same correction upstream

In week 7 the distributor receives the retailer’s order of **18**. It treats this incoming order as its new demand estimate.

- Ending stock: **20 + 10 received − 18 supplied = 12**.
- Position: **12 stock + 20 incoming = 32**.
- Target: **20 buffer + 18 × 3 weeks = 74**.
- New order: **74 − 32 = 42 cartons**.

Say: “The retailer’s 18 becomes the distributor’s demand signal. The distributor adds its own correction and orders 42.”

In week 8 the factory receives that **42**:

- Available goods: **20 previous stock + 10 received = 30**.
- It supplies 30 against 42 requested, leaving **0 stock and 12 backlog**.
- Position: **0 stock + 10 incoming − 12 owed = −2**.
- Factory target: **20 buffer + 42 × 2 production weeks = 104**.
- Order: **104 − (−2) = 106 cartons**.

The factory target covers two production weeks in this model; retailer/distributor targets also include the one-week upstream order-information delay. Factory raw supply is unlimited.

Pause: “Customers still buy 12 in weeks 6–8. Internal orders become 18, then 42, then 106 because each stage treats the previous stock correction as demand and adds another correction.”

## 4. Measure amplification

Say: “The chain shows the mechanism. To measure fluctuation across several weeks, use variance.”

For a small three-week illustration:

| Series | Values | Mean | Squared differences from the mean |
|---|---|---:|---|
| Customer demand | 8, 10, 12 | 10 | 4, 0, 4 |
| Orders | 6, 10, 14 | 10 | 16, 0, 16 |

Variance averages the squared differences. Demand variance = **8/3**; order variance = **32/3**.

**Bullwhip ratio = (32/3) / (8/3) = 4.**

Say: “Orders have four times the variance of demand. They do not have four times the total quantity.”

The HTML uses the same method over all 24 weeks. Constant customer demand gives zero variance, so the ratio is undefined.

If asked about the actual factory ratio: experiment 2 demand and factory orders both sum to 246 and average 10.25/week. Squared deviations sum to 10.50 and 10,114.50. **(10,114.50/24)/(10.50/24) = 963.29**. Use unrounded values; see class appendix slide 25. This describes the finite replay, not long-run performance.

## 5. Price the same week-8 response

Use the replay snapshot after receiving and serving:

| Stage | Ending stock | Backlog | New order |
|---|---:|---:|---:|
| Retailer | 14 | 0 | 12 |
| Distributor | 10 | 0 | 0 |
| Factory | 0 | 12 | 106 |

For the physical stock trace: retailer stock goes 18 in week 6, then 16, then 14. Distributor ends week 7 with 12; in week 8, 12 + 10 received − 12 supplied = 10. The factory supplies its 30 available against 42 requested, leaving 12 owed.

Apply the hypothetical weekly rates:

1. Holding: **(14 + 10 + 0) × EUR0.20 = EUR4.80**.
2. Backlog: **(0 + 0 + 12) × EUR0.80 = EUR9.60**.
3. Processing: orders are 12, 0 and 106; **two positive orders × EUR5 = EUR10.00**.
4. Total: **4.80 + 9.60 + 10.00 = EUR24.40 for week 8**.

Emphasise: “The factory order of 106 creates one processing charge. The fee is per positive order, not per carton.”

The factory backlog is an internal obligation; it does not automatically mean final customers were short that week. Downstream stock can protect final customer service.

## 6. Connect one week to 24 weeks

Say: “Conditions change, so do not multiply week 8 by 24. Calculate each week separately and add its costs.”

In the steady run, each stage ends every week with 20 cartons and places one positive order:

- Holding: **3 × 20 × EUR0.20 = EUR12/week**.
- Backlog: **EUR0/week**.
- Processing: **3 × EUR5 = EUR15/week**.
- Weekly total: **12 + 0 + 15 = EUR27**.
- Steady total: **27 × 24 = EUR648**.

The pulse replay totals **EUR685.80**, or **EUR37.80 more**.

| Component | Steady, EUR | Pulse, EUR | Change, EUR |
|---|---:|---:|---:|
| Holding | 288.00 | 369.60 | +81.60 |
| Backlog | 0.00 | 11.20 | +11.20 |
| Processing | 360.00 | 305.00 | −55.00 |
| Total | 648.00 | 685.80 | **+37.80** |

Say: “Fewer orders saved processing cost, but those savings did not offset the additional inventory and backlog costs.”

These are included model costs across all three stages. Purchase value, regular freight, revenue and emissions are outside the cost measure.

## 7. Test the response with the HTML

Open Control_Tower_Bullwhip.html directly. It runs offline with no installation. Run the five experiments in order: steady baseline, demand pulse, batching, longer lead time, shared information and coordination. Complete 24 weeks to reveal each comparison. Reset restarts the selected run while retaining completed comparisons.

Say: “Shared information changes the demand signal: every stage sees final customer purchases. Coordination also changes how sharply stages correct their stock.”

The half-and-half forecast gives equal weight to current demand and the previous forecast. The 40% correction spreads the remaining target adjustment. Both are assumed rules, not estimated optimal settings.

For each experiment ask:

1. What changed in information or the ordering rule?
2. What happened to the orders?
3. What happened to cost and final customer service?

**Customer fill = cartons supplied in their requested week / requested cartons × 100.** Older backlog receives priority. The pulse requests 21 × 10 + 3 × 12 = 246 cartons; batching supplies 178 in their requested week: 178/246 × 100 = 72.36%.

Close: “A smoother order pattern is useful evidence. Check cost, customer service and ending stock before choosing a response. An emissions claim additionally needs physical shipment and fuel data.”
