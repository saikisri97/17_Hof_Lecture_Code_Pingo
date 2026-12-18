# Sustainability & Green Logistics — teaching script

Use with the current 23-slide class deck. Planned chapter time: 50 minutes, including the notebook. The core worked sequence is slides 7–12. All case data and policy settings are hypothetical.

## 1. Establish one decision

Say: “We need to deliver 1,000 cartons by day 2. Four complete carrier plans are available. We will compare their emissions and comparable financial cost before choosing one.”

| Plan | Fuel, litres | Carrier quote, EUR | Arrival day |
|---|---:|---:|---:|
| A | 100 | 400 | 1 |
| B | 75 | 430 | 2 |
| C | 50 | 520 | 2 |
| D | 40 | 380 | 3 |

Every plan delivers the same quantity and specification. Fuel, quote and arrival are supplied case inputs, not measured carrier records.

## 2. Connect fuel to emissions

Say: “Fuel is our activity input. To estimate its climate impact, multiply it by an emission factor.”

For this exercise assume **3.20 kg CO2e per litre**. This means we assume producing and using one litre of fuel represents greenhouse-gas emissions equivalent to 3.20 kg of carbon dioxide. CO2e expresses different greenhouse gases using a common warming-impact measure. The factor is hypothetical, not a verified fuel-specific value. A real application requires fuel type, factor source/year and activity boundary.

- A: 100 litres × 3.20 kg CO2e/litre = **320 kg CO2e**.
- B: 75 × 3.20 = **240 kg CO2e**.
- C: 50 × 3.20 = **160 kg CO2e**.
- D: 40 × 3.20 = **128 kg CO2e**.

Ask: “Does the lowest emissions figure mean we should choose D?”

Explain: “D arrives on day 3 and fails the unchanged day-2 promise. Emissions alone cannot decide the booking.”

Bridge: “A, B and C meet the deadline. We now need a comparable financial cost.”

## 3. Connect delivery time to holding cost

Say: “The company owns the goods until delivery. A later delivery keeps their value tied up for longer.”

The assumed goods value is EUR20 per carton:

**1,000 × EUR20 = EUR20,000 of inventory value.**

Assume a 20% annual carrying cost:

**EUR20,000 × 20% = EUR4,000 per year.**

Using a 365-day year:

**EUR4,000 / 365 = EUR10.96 per additional day, displayed.**

Day 1 is the reference. A adds zero days, B/C add one day and D adds two. Purchase value and the common first-day costs cancel from this comparison.

| Plan | Extra days | Extra holding, EUR | Quote plus extra holding, EUR |
|---|---:|---:|---:|
| A | 0 | 0.00 | **400.00** |
| B | 1 | 10.96 | **440.96** |
| C | 1 | 10.96 | **530.96** |
| D | 2 | 21.92 | **401.92** |

Retain unrounded values in calculations; display money to two decimals.

Say: “B’s quote is EUR30 higher than A’s, but its decision cost is EUR40.96 higher because it also takes an extra day. D remains late despite its low cost.”

## 4. Connect extra cost to emissions saved

Say: “We now know both sides of the trade-off. Moving from A to B costs more but reduces emissions.”

1. Saving: **320 − 240 = 80 kg CO2e**.
2. Convert kg to tonnes: **80 / 1,000 = 0.08 tonnes**.
3. Additional cost: **(430 + 4,000/365) − 400 = EUR40.96, displayed**.
4. Cost per tonne avoided: **[(430 + 4,000/365) − 400] / 0.08 = EUR511.99 per tonne CO2e**.

Say: “This order saves 80 kg at EUR40.96 extra cost. EUR511.99 per tonne expresses the trade-off in a standard unit. It does not mean this order saves a whole tonne.”

Bridge: “Management can decide using either a physical emissions limit or an internal financial value for emissions.”

## 5. Apply a hard emissions limit

Keep the day-2 service promise. Each limit below is an alternative assumed management input.

- **250 kg:** B and C qualify; choose B at EUR440.96.
- **200 kg:** only C qualifies, at EUR530.96 and 160 kg.
- **150 kg:** no on-time plan qualifies. D emits 128 kg but is late.

Say: “The limit screens plans before cost ranking. If none qualify, obtain a new plan or explicitly revise the requirement.”

## 6. Compare an internal carbon price

Say: “Now use an alternative policy. Remove the emissions cap and assume an internal value of EUR600 per tonne CO2e. The service promise stays day 2. This price is a hypothetical management value, not a quoted tax or market price.”

**Score = decision cost + emissions in tonnes × EUR600.**

| Plan | Financial decision cost, EUR | Internal emissions value, EUR | Score, EUR |
|---|---:|---:|---:|
| A | 400.00 | 0.320 × 600 = 192.00 | **592.00** |
| B | 440.96 | 0.240 × 600 = 144.00 | **584.96** |
| C | 530.96 | 0.160 × 600 = 96.00 | **626.96** |

Say: “B has the lowest combined score. Its reduction costs EUR511.99 per tonne, below the EUR600 per tonne value assigned to emissions. The internal valuation does not change the carrier quote or physical fuel use.”

Finish: “A hard 200 kg cap chooses C. The EUR600 internal price chooses B. These policies answer different questions.”

## 7. Notebook and handover

Run setup, then the five task cells in order. Change A to B; compare the plans; tighten service from day 3 to day 2; change the emissions budget from 250 to 200 and test 150; remove the cap and change price from 0 to 600. Ask after each task: “What changed? Which result changed? Why did the selection change?”

Handover: “We have compared complete delivery plans. The next chapter uses a separate case to examine how demand, inventory and replenishment decisions interact across stages.”
