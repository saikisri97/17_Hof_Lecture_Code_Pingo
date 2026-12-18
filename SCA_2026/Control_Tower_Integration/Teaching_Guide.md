# Control Tower & Integration — teaching guide

Planned time: **65 minutes** within the shared two-hour session. Use this chapter's own class master, student deck and guided activity. Five tasks; no Challenge. Optional calculation appendices follow the closing.

## Control Tower & Integration

Start with the decision loop, not a software architecture tour. Define a record's grain and joining keys. Explain that product alone is not enough to join every sales, inventory and shipment row: it can duplicate records and costs. The HTML has one product and stage-week aggregation; it illustrates connected decisions, not a live operational system.

The local rule now uses the latest incoming order as the next demand estimate, without the previous draft's momentum extrapolation. This makes its mechanism easier to trace. Each stage adds a 20-carton buffer to its forecast over a supply horizon. At retailer/distributor the horizon is goods lead time plus the one-week order-information step. The factory uses goods/production lead time. Two-week batching adds one review week. Orders fill the nonnegative target gap, rounded to whole cartons.

Use the actual trace before students operate the simulation:

- Retailer week 6: stock 18 + incoming 20 − backlog 0 = position 38. Target 20 + 3 × 12 = 56. Order = 18.
- Distributor week 7: sees the 18 order, targets 20 + 3 × 18 = 74, has position 32 and orders 42.
- Factory week 8: sees 42, targets 20 + 2 × 42 = 104, has position −2 and orders 106.

These are internal stock adjustments, not customer purchases rising to 106. Large simulated swings follow this intentionally simple policy, not calibrated evidence about a real company.

### Five HTML tasks, about six minutes each

1. **Establish the steady baseline:** reconcile EUR 12 weekly holding + EUR 15 order processing = EUR 27/week and EUR 648 over 24 weeks. Steady demand/order variance is zero; the bullwhip ratio is undefined.
2. **Trace the demand pulse:** use Next week around weeks 6–8, then run all weeks. The small pulse produces larger upstream orders. Use the same timeline before interpreting the cause.
3. **Test order batching:** order every two weeks. Processing cost falls but backlog cost rises; total EUR 867 and customer immediate fill 72.36%. A smaller factory order-variance ratio does not imply better service.
4. **Test longer delivery time:** use four rather than two weeks, with a matching initial pipeline. This compares different established systems, not an isolated surprise delay. Total EUR 1,400.20 and ending physical chain stock 294 cartons.
5. **Separate information and coordination:** compare local, shared-only and shared-plus-coordination. Shared-only retains the full-gap response and uses actual customer demand. Coordinated mode also averages demand with its previous forecast and corrects only 40% of the remaining gap. Shared-only costs EUR 648.00 with factory ratio 16.24. Coordinated mode costs EUR 649.60 with ratio 2.25. Both immediately fill 100% of customer demand. The smoother option is not automatically cheaper.

The fifth task includes two prepared views, not a sixth student task or another control to tune. They share the same physical supply rules, demand and starting conditions. The first difference isolates the information signal. The second is a response bundle; it does not isolate smoothing from correction strength.

The bullwhip ratio is population variance of weekly orders divided by population variance of customer demand over the same 24-week window. It is dimensionless. A small denominator makes ratios large. These pulse-replay descriptions do not estimate long-run stochastic performance. Use charts, stock and service alongside the ratio. The appendix shows arithmetic with short series.

### Cost and environmental interpretation

Included chain cost is ending-stock holding + ending-backlog charges + processing of positive replenishment orders, summed across all stages. Internal backlog charges represent separate contractual obligations. Purchasing transfers, labour, regular transport, revenue and emissions are excluded. Ending stock/backlog receive no terminal valuation. Check the end states, including confirmed incoming supply, before making economic recommendations.

The control-tower alert is a discussion prompt. Reconcile confirmed incoming orders before interpreting a large proposed replenishment as new demand or automatically expediting. Name the responsible planner and the next-week outcome to check. The HTML does not price an expedite or compute emissions. An environmental claim would require shipment/fuel or mass-distance records and a comparable allocation boundary, as in the companion sustainability chapter.


## Pingo and closing

Use this chapter’s five-question XML and answer key with original session 951420. Choose a few questions live to fit the closing block; retain the others as review questions. Finish with this chapter’s own summary and contact slide. Portal import remains pending.

## Reviewed transitions and HTML timing

Opening slide 3 links a feasible delivery commitment to a shared operational view and explicitly announces a separate 10-carton-per-week example. Slide 8 now shows ending stock as 20 + 10 − 12 = 18 before calculating position, target and order. Slide 9 shows the factory target/position/order calculation. These steps correspond to the actual simulation records.

In the HTML, panels are snapshots after receipts/service and before placing the new order. Incoming supply excludes the displayed new proposal. Complete a scenario to week 24 before its results enter the comparison table or its CSV export becomes available. The cost chart reveals the experiment-2 reference only after it has been completed. Task 5 adds local, shared-only and coordinated complete-period comparisons. Reset restarts the selected run and keeps completed comparisons. The physical and economic model has not changed.

The HTML now uses separate customer/retailer and upstream order panels. Their vertical scales differ and are labelled; compare values rather than apparent line height across panels. Core terms and cost rates are visible before running. Slide 9 begins with week 1, then the pulse window, so the first actual record is introduced before the activity.


## Measurement explanation revision

The 18 December class revision explains the purpose of each measure beside its calculation. Sustainability slides 6–12 identify the physical activity, assumed factor/rate, comparable cost, emissions reduction, limit and internal valuation. Control Tower slides 8–11 explain supply position, why replenishment differs from sales, how variance is calculated, and how chain cost and customer fill complement one another. Class slide 25 reproduces experiment 2's factory ratio from actual records. Student appendices keep the illustrative arithmetic without the actual scenario solution. Both workbooks and HTML have matching conceptual explanations. No task, model or result changed. All four final files passed package, geometry and import checks; modified slides were rendered and reviewed. Native PowerPoint slideshow/browser appearance remains unverified.
