# Warehouse operations Pingo answer key

Questions 1–5 are Guided Tasks 1–5. Questions 6–10 are Challenge Tasks 1–5. Letters refer to the XML option order; Pingo may shuffle options.

## Q1. Guided Task 1. Order cycle

Guided Task 1

Compare WO000001 with WO000002. Which conclusion follows from their recorded stage durations?

A. Picking is the longest interval for both orders.
B. Time before picking explains the largest part of both orders.
C. Time after picking is the longest interval for both orders.
D. The timestamps prove that insufficient picking labor caused both delays.

**Correct answer C**

WO000001 spends 20.24 minutes after picking and WO000002 spends 35.44. Those are their longest intervals. Extra event records are needed to explain the causes.

## Q2. Guided Task 2. Daily workload

Guided Task 2

Compare 1 January (10 orders, 296 picks) with 2 January (17 orders, 198 picks). Which statement is supported?

A. 2 January has more orders, while 1 January has more picks.
B. 2 January has more orders and more picks.
C. 1 January has more orders, while 2 January has more picks.
D. The order count establishes that 2 January needs more picking labor.

**Correct answer A**

Order count rises from 10 to 17, while picks fall from 296 to 198. Picking workload cannot be inferred from order count alone.

## Q3. Guided Task 3. Slow orders

Guided Task 3

For complete stage records in the slowest tenth of orders by total cycle, mean times are 21.79 minutes before picking, 4.29 during picking and 41.64 after picking. Which investigation follows most directly?

A. Add picking labor because the picking interval is the largest.
B. Investigate the order-release queue because it is the longest interval.
C. Treat the longest interval as proof of late customer delivery.
D. Inspect packing completion and carrier collection records to explain time after picking.

**Correct answer D**

Time after picking is the largest mean interval. Packing and collection records can help separate possible explanations. No promised customer arrival time is supplied.

## Q4. Guided Task 4. More picks

Guided Task 4

Planned picks rise from 400 to 460. Rate stays at 200 picks per active hour, loading at 85%, and allocated time at 2 hours. How does additional scheduled time change?

A. It stays at approximately 21.18 minutes.
B. It rises from approximately 21.18 to 42.35 minutes.
C. It rises from approximately 21.18 to 24.35 minutes.
D. It falls from approximately 42.35 to 21.18 minutes.

**Correct answer B**

Capacity is 340 picks. Required time is picks divided by 170 picks per scheduled hour. The gaps above two hours are 21.18 and 42.35 minutes.

## Q5. Guided Task 5. More scheduled time

Guided Task 5

Workload stays at 460 picks while allocated time increases from 2 to 3 hours. Rate is 200 picks per active hour and loading is 85%. What follows?

A. Three hours provide capacity for 340 picks, so extra time is still needed.
B. Three hours provide capacity for 600 picks, after applying the loading factor.
C. Three hours provide capacity for 510 picks and cover the modeled workload.
D. Three hours guarantee that the customer receives the order on time.

**Correct answer C**

Three scheduled hours provide 3 × 200 × 0.85 = 510 picks of capacity. The 460-pick requirement fits; later warehouse and transport activities still need checking.

## Q6. Challenge Task 1. Baseline plan

Challenge Task 1

The dispatch plan has Monday 280, Tuesday 300, Wednesday 520, Thursday 240 and Friday 260 picks. Each day has 2 allocated hours at 200 picks per active hour and 85% loading. Which day requires additional scheduled time?

A. Tuesday, requiring approximately 14.12 additional minutes.
B. Wednesday, requiring approximately 63.53 additional minutes.
C. Thursday, requiring approximately 35.29 additional minutes.
D. Friday, requiring approximately 28.24 additional minutes.

**Correct answer B**

Each day has capacity for 340 picks. Only Wednesday exceeds capacity. Its required 183.53 minutes exceed the 120-minute allocation by 63.53 minutes.

## Q7. Challenge Task 2. Wednesday cover

Challenge Task 2

Wednesday receives 3 allocated hours for its original 520 picks, at rate 200 and 85% loading. Is the proposed assignment sufficient?

A. Yes, because three hours provide capacity for 600 picks.
B. Yes, because rounding required hours to three makes the gap zero.
C. No, because Wednesday still requires approximately 63.53 extra minutes above three hours.
D. No, because capacity is 510 picks, leaving approximately 3.53 extra minutes needed.

**Correct answer D**

The proposed allocation supplies 510 picks of capacity. Required time remains 183.53 minutes, leaving a 3.53-minute gap above the proposed 180 minutes.

## Q8. Challenge Task 3. Lower pick rate

Challenge Task 3

Thursday has 240 picks and 2 allocated hours. Rate falls from 200 to 180 picks per active hour, with loading fixed at 85%. What is the result at the lower rate?

A. Capacity is 306 picks, so the additional scheduled time is zero.
B. Capacity is 240 picks, so the assignment uses all available capacity.
C. Capacity is 306 picks, so approximately 13.33 additional minutes are required.
D. Capacity is 180 picks, so approximately 23.53 additional minutes are required.

**Correct answer A**

Two hours at 180 picks per active hour and 85% loading provide 306 picks. The 240-pick workload needs 1.5686 scheduled hours and fits within two hours.

## Q9. Challenge Task 4. Move work across days

Challenge Task 4

Move 100 picks from Wednesday to Thursday. Workloads change from 520 and 240 to 420 and 340 picks. Both days retain 2 hours, rate 200 and loading 85%. Which conclusion follows?

A. Both daily shortfalls become zero, so the transfer alone covers all work.
B. Thursday needs 35.29 extra minutes, so the combined shortfall stays at 63.53 minutes.
C. Wednesday needs 28.24 extra minutes and Thursday needs zero; the transfer requires permission for Thursday dispatch.
D. Wednesday needs zero extra minutes and Thursday needs 28.24; customer commitments do not affect the move.

**Correct answer C**

Thursday uses its 100 picks of spare capacity. Wednesday still needs 28.24 extra minutes. Combined extra time falls by 35.29 minutes. Confirm that the affected orders permit Thursday dispatch.

## Q10. Challenge Task 5. Recommendation

Challenge Task 5

For Wednesday’s original 520 picks, retain rate 200, 85% loading and the original 2-hour allocation. Which recommendation is supported by the Challenge calculation?

A. Keep two hours, because 85% loading provides enough capacity for 520 picks.
B. Plan at least 184 total scheduled picking minutes in whole-minute slots, then check staffing, dispatch and delivery commitments.
C. Plan exactly three hours and promise customer delivery on time.
D. Add 184 minutes to the existing two hours, then treat the dispatch deadline as verified.

**Correct answer B**

Required time is 183.53 minutes in total, equivalent to 63.53 minutes above the original assignment. Whole-minute cover needs 184 total minutes. Capacity alone does not establish a feasible assignment or on-time customer arrival.
