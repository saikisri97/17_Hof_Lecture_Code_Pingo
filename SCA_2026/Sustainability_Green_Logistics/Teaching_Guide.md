# Sustainability & Green Logistics — teaching guide

Planned time: **50 minutes** within the shared two-hour session. Use this chapter's own class master, student deck and guided activity. Five tasks; no Challenge. Optional calculation appendices follow the closing.

## Sustainability & Green Logistics

The central decision is which complete delivery quote to book for the same 1,000-carton order under a day-2 promise. Four candidates have an illustrative common fuel-production-and-use factor. Routes are already quoted. This adds environmental accounting and a carbon condition rather than repeating the transportation routing problem.

Slides 4–6 define the decision, corporate scopes and calculation methods. Emphasise that outsourcing changes reporting scope without necessarily changing physical emissions. Do not mix fuel-use-only and fuel-production-and-use boundaries or add duplicate estimates. Scope depends on the reporting company's boundary, so avoid treating every contracted or leased arrangement identically.

Slides 7–9 explain the complete records and work the calculation. One row is one full-order plan. The company owns EUR 20,000 of goods until delivery. An extra day costs EUR 20,000 × 0.20 / 365 = EUR 10.96. The carrier quote covers transport/handling, not this extra holding. Purchase value and the common first day cancel from the comparison. Decision cost is therefore not the firm's full accounting cost.

Slides 10–13 introduce incremental EUR/tonne avoided, a hard emissions budget, an internal carbon price and evidence quality. The main slide uses a short units illustration before students calculate the actual A-to-B value. The optional binary model is an exact formulation over four complete candidates, not an optimisation of every possible logistics plan.

### Five notebook tasks, about four minutes each

1. **Audit the baseline:** change `audit(plan='A')` to B. B has 240.00 kg CO2e and EUR 440.96 decision cost, including EUR 10.96 extra holding. Read the arithmetic rather than only the printed total.
2. **Compare cost and emissions:** run `compare()`. Moving A to B avoids 80.00 kg = 0.08 tonnes for EUR 40.958904 additional cost. The ratio is EUR 511.99 per tonne. The supporting cell uses full precision, so students need not write a formula from scratch.
3. **Apply the service promise:** change latest arrival from day 3 to day 2. A/B/C qualify; D does not. Its low 128.00 kg estimate does not waive the promise.
4. **Apply an emissions budget:** change 250 to 200 kg at day 2. B qualifies at 250; C is chosen at 200. The supporting 150 kg run correctly returns no feasible plan. Do not recommend D or silently relax the requirement.
5. **Compare a carbon price with a budget:** without a cap, change price from zero to EUR 600/tonne. A's score is EUR 592.00, B's EUR 584.96 and C's EUR 626.96. B wins but emits 240.00 kg, so the price does not enforce a 200 kg budget. The internal charge is not a carrier payment.

The notebook functions rebuild their results from the unchanged candidate data. Every task has BEFORE, CHANGE, AFTER and THINK guidance. The significance slide immediately follows the hands-on in both decks. The class-only scatter plot then explains the feasible cost/emissions comparison. The recommendation must name the condition, selected plan, included cost, emissions and assumptions requiring confirmation.


## Pingo and closing

Use this chapter’s five-question XML and answer key with original session 951420. Choose a few questions live to fit the closing block; retain the others as review questions. Finish with this chapter’s own summary and contact slide. Portal import remains pending.

## Reviewed transitions and notebook entry

After the theory and evidence checks (slides 4–13), use slide 14 to explain each function’s input, displayed evidence and returned result. The five tasks stay together on slide 15, with significance immediately after on slide 16. Results/discussion follow on slides 17–18. Pingo is slide 19; the visible handover summary is slide 20. In the shared session, skip contact slide 21 during the deck switch; use it when teaching this chapter alone. Optional references are slides 22–23.

The unit illustration on slide 10 demonstrates the conversion only; Task 2 applies the same formula to the actual carrier quotes. This is not a second business case. The final handover transfers the type of planning information, not the numerical 1,000-carton order, into the next chapter’s separate example.


## Measurement explanation revision

The 18 December class revision explains the purpose of each measure beside its calculation. Sustainability slides 6–12 identify the physical activity, assumed factor/rate, comparable cost, emissions reduction, limit and internal valuation. Control Tower slides 8–11 explain supply position, why replenishment differs from sales, how variance is calculated, and how chain cost and customer fill complement one another. Class slide 25 reproduces experiment 2's factory ratio from actual records. Student appendices keep the illustrative arithmetic without the actual scenario solution. Both workbooks and HTML have matching conceptual explanations. No task, model or result changed. All four final files passed package, geometry and import checks; modified slides were rendered and reviewed. Native PowerPoint slideshow/browser appearance remains unverified.
