# Control Tower & Integration — analytical notes

## Weekly supply-chain replay

Weeks 1–24 contain customer demand 10, except 12 in weeks 6–8. Every stage begins with physical stock 20, zero backlog, and ten goods due in each of the next L weeks. Prehistory orders are ten. The order-information delay is one week between stages. Goods/production lead time is L weeks. The factory has unlimited raw supply but not immediate production.

Weekly sequence: receive scheduled goods; add new demand to old backlog; serve oldest backlog first; ship available stock; calculate supply position; place a nonnegative rounded replenishment order; charge ending-state and processing costs. New retailer orders become distributor demand next week; new distributor orders become factory demand next week. Goods shipped upstream reach downstream after L weeks. Unfilled orders remain confirmed incoming obligations, so the supply position includes upstream backlog without duplicating replacement orders.

Supply position P = ending stock + goods in transit + confirmed upstream unshipped obligations − own backlog. Target T = 20 + F × h, where F is next-demand estimate. For local planning, F is the latest incoming order (customer purchases at retailer). h = L + order interval − 1 + one week at retailer/distributor. The factory omits that extra information week. Local order Q = max(0, round(T−P)) on review weeks, zero otherwise. For two-week batching, reviews occur in weeks 1,3,5 and so on.

Visibility-only uses actual current customer demand for F everywhere and retains the same order rule. Coordinated mode uses F_new = 0.5 × customer demand + 0.5 × F_old. Its order is max(0, round(F × interval + 0.4 × (T−P−F × interval))). Thus it replenishes expected demand and corrects part of the remaining target gap. The comparison separates information from a combined smoothing/response intervention. It does not isolate each response parameter individually.

Included weekly cost is EUR 0.20 × sum ending physical stock + EUR 0.80 × sum ending backlog + EUR 5 × count of positive replenishment orders. Customer immediate fill counts cartons served in their requested week after prioritising older backlog. Chain cost excludes purchasing transfers, regular freight, labour, revenue and emissions; terminal stock has no salvage valuation. The CSV provides every stage's orders, receipts, shipments, stocks, backlogs and positions for independent reconciliation.

Bullwhip ratio at a stage = population variance of its 24 weekly orders / population variance of the 24 customer demands. The mean is recomputed for each series. Customer variance in the pulse sequence is 0.4375 cartons squared. A constant-demand run has zero denominator and undefined ratio. A large finite-replay ratio is not a calibrated forecast of real-world instability or a statistical estimate of stationary bullwhip behaviour. Use it with the time-series chart and service/cost outcomes.


## Sources

- [GHG Protocol calculation tools FAQ](https://ghgprotocol.org/calculation-tools-faq): corporate scopes and activity/factor accounting.
- [GHG Protocol transportation calculation guidance](https://ghgptechassistance.zendesk.com/hc/en-us/articles/37791078550420-How-do-I-calculate-emissions-from-transportation): calculation-method choices.
- [Lee, Padmanabhan and Whang, The Bullwhip Effect in Supply Chains](https://shop.sloanreview.mit.edu/store/the-bullwhip-effect-in-supply-chains): background on upstream amplification.
- [The effect of information sharing on supply chain stability and the bullwhip effect](https://www.sciencedirect.com/science/article/pii/S037722170600960X): dependence on information and replenishment policy.

These sources support concepts and methods. Every numerical case in this release is a constructed teaching example.

## Reading the HTML snapshots

Stock and backlog are measured after receipts and service. The incoming-supply figure and supply position are measured before placing the displayed new order. This avoids counting a proposed replenishment as supply already available for the same decision. Comparison rows and CSV export unlock only after the selected scenario reaches week 24.
