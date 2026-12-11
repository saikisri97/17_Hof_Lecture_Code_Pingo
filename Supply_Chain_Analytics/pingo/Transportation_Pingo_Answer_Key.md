# Transportation · Pingo answer key

Ask for a vote before revealing the worked result. After the vote, invite one student to explain why an alternative fails. Letters refer to file order.

## Guided tasks

### 1. Audit the planning inputs

**B · At least nine pallets need external capacity. Whole-store orders and time windows may require more.**

31 − 22 = 9 is a lower bound. Orders travel whole, and the remaining routes must still meet windows.

**Discuss.** What would you have to check before booking the contractor for exactly nine pallets?

## 2. Reconstruct the missed delivery

**C · It starts at 09:00 and is still 22 minutes late.**

Arrival is 08:46 + 14 min = 09:00. A was already open before arrival, so moving its opening cannot recover time.

**Discuss.** Which change would have to move earlier to improve the start at A?

## 3. Construct candidate routes

**A · Discard the reverse order, then compare costs among the routes that meet every hard window.**

Equal distance and cost do not make a late unloading start feasible. Every individual store window is a hard constraint.

**Discuss.** What makes the reverse order unusable even at the same price?

## 4. Verify the proposed routes

**D · Compare the stop IDs with the order list to detect a duplicate visit and an omitted store.**

Eight visits can include one store twice and leave another unserved. Coverage requires the correct eight IDs exactly once.

**Discuss.** Give an example of a plan that passes the count but fails coverage.

## 5. Stress-test the same plan

**B · Assign D to another vehicle or contractor confirmed able to start unloading by 08:36.**

The earliest direct arrival is 08:38. Shorter unloading affects finish time, and changing later stops cannot recover the two minutes before D.

**Discuss.** What must the external provider confirm before dispatch books it?

## Challenge tasks

### 1. Prove the capacity shortfall (import item 6)

**C · Require external capacity for at least nine pallets, then check whether whole orders fit.** Changing distance cannot increase vehicle capacity. The nine-pallet gap proves in-house infeasibility before any sequencing.

### 2. Find the least-cost outage plan (import item 7)

**A · Whole-store assignments, time windows and total cost determine the best feasible combination.** Nine is a lower bound. Minimizing total cost over feasible assignments can select a combination above that bound.

### 3. Find when the recovery plan changes (import item 8)

**D · After 08:08 even a direct trip misses D; after 08:14 even a direct trip misses A.** At the latest safe departures, direct arrivals equal the deadlines. One minute later, even serving the stop first fails.

### 4. Price a ten-minute service reserve (import item 9)

**B · D would have to start by 08:26, two minutes before the earliest direct arrival.** The reserve tightens the latest start. The feasible contractor-supported policy costs €117 above the nominal plan.

### 5. Write the dispatch recommendation (import item 10)

**C · Confirm D/E/F contractor availability, delivery windows and rates, then release the revised plan.** D can no longer be served in-house on time. The €569 result assumes the contractor accepts the revised stops on the modeled terms.
