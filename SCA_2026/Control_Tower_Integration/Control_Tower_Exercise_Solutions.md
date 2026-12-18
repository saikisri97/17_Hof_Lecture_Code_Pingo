# Control Tower & Integration

All outcomes use the same 24-week window. Task5 includes visibility-only and combined coordination.

| Scenario | Holding EUR | Backlog EUR | Order EUR | Total EUR | Immediate fill % | Ending chain stock | Customer backlog | Factory ratio |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1. Establish the steady baseline | 288.00 | 0.00 | 360.00 | 648.00 | 100.00 | 60 | 0 | undefined |
| 2. Trace the demand pulse | 369.60 | 11.20 | 305.00 | 685.80 | 100.00 | 60 | 0 | 963.29 |
| 3. Test order batching | 99.20 | 612.80 | 155.00 | 867.00 | 72.36 | 0 | 10 | 231.37 |
| 4. Test longer delivery time | 1036.80 | 118.40 | 245.00 | 1400.20 | 100.00 | 294 | 0 | 12336.51 |
| 5a. Shared information only | 288.00 | 0.00 | 360.00 | 648.00 | 100.00 | 60 | 0 | 16.24 |
| 5. Separate information and coordination | 289.60 | 0.00 | 360.00 | 649.60 | 100.00 | 63 | 0 | 2.25 |

**Task 1: Establish the steady baseline.** Holding is 3*20*0.20 = EUR 12 and processing is 3*5 = EUR 15. Over 24 steady weeks: EUR 648.

**Task 2: Trace the demand pulse.** The local rule repeatedly treats downstream stock-adjustment orders as demand. A factory order is not the final customer signal.

**Task 3: Test order batching.** Compare holding, backlog and processing costs and customer fill. The same demand sequence does not imply the same internal order signal.

**Task 4: Test longer delivery time.** The initial incoming supply changes to match the established lead time. Do not interpret it as a surprise disruption.

**Task 5: Separate information and coordination.** Shared-only changes the information signal. Coordinated mode also changes forecast smoothing and target correction. Check the different outcomes rather than assuming a universal winner.

The local rule uses latest incoming demand, without the momentum extrapolation in the previous draft. At retailer week6: position18+20=38, target20+3*12=56, order18. Distributor week7: target20+3*18=74, position32, order42. Factory week8: target20+2*42=104, position−2, order106. No duplicate replacement order is created for confirmed incoming supply.

Budget and scenario comparisons are conditional on the supplied data and rules. Whole-chain included cost excludes purchase transfers, regular transport, labour, revenue and emissions. No terminal stock/backlog valuation. Ratios describe the finite replay; they are undefined with zero customer variance.
