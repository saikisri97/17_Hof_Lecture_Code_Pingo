# Sustainability & Green Logistics — analytical notes

## Delivery-plan selection

For each candidate plan p, emissions E_p = allocated fuel L_p × factor f_p in kg CO2e. All factors use the same fuel-production-and-use boundary. Each plan serves 1,000 cartons; fixed demand makes total emissions and kg/carton rankings identical. The factor and plans are constructed assumptions, not certified data.

Extra holding H_p = 1,000 × EUR 20 × 0.20 × max(arrival_day − 1, 0) / 365. The extra inventory cost is EUR 10.95890410958904 for one day. Decision cost C_p = carrier quote + H_p. The candidate results are:

| Plan | E_p kg CO2e | C_p EUR | Arrival day |
|---|---:|---:|---:|
| A | 320.00 | 400.00 | 1 |
| B | 240.00 | 440.96 | 2 |
| C | 160.00 | 530.96 | 2 |
| D | 128.00 | 401.92 | 3 |

For a hard budget B and deadline D, minimise C_p over candidates satisfying E_p ≤ B and arrival_day ≤ D. Exactly one complete plan serves the order. The notebook exhaustively screens four candidates, so its selected plan is least cost within that candidate set. Empty eligibility is infeasibility, not a request to return the least expensive rejected plan.

For a price λ in EUR/tonne, minimise C_p + λ E_p/1,000 subject to service, without a cap unless explicitly supplied. At λ = 600, A/B/C scores are EUR 592.00, EUR 584.958904 and EUR 626.958904. B is selected with 240 kg. At a 200 kg hard cap, C is selected with 160 kg. Prices and caps need not produce the same result.

A-to-B additional cost per tonne avoided = (440.958904 − 400) / ((320−240)/1,000) = EUR 511.986301. B-to-C marginal cost of a further 80 kg reduction = (530.958904−440.958904)/0.08 = EUR 1,125/tonne. A baseline-to-option ratio is not the marginal cost of the next step. Do not claim a unique economic optimum beyond the stated candidate set or treat an internal valuation as a carrier invoice.

A ±10% fuel sensitivity gives B 216–264 kg and C 144–176 kg. C remains under 200 throughout that assumed interval. At 175 kg, nominal C passes but the assumed upper value does not. The range is a sensitivity assumption, not a confidence interval.


## Sources

- [GHG Protocol calculation tools FAQ](https://ghgprotocol.org/calculation-tools-faq): corporate scopes and activity/factor accounting.
- [GHG Protocol transportation calculation guidance](https://ghgptechassistance.zendesk.com/hc/en-us/articles/37791078550420-How-do-I-calculate-emissions-from-transportation): calculation-method choices.
- [Lee, Padmanabhan and Whang, The Bullwhip Effect in Supply Chains](https://shop.sloanreview.mit.edu/store/the-bullwhip-effect-in-supply-chains): background on upstream amplification.
- [The effect of information sharing on supply chain stability and the bullwhip effect](https://www.sciencedirect.com/science/article/pii/S037722170600960X): dependence on information and replenishment policy.

These sources support concepts and methods. Every numerical case in this release is a constructed teaching example.
