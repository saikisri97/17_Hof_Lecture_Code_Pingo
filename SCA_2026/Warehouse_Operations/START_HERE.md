# Warehouse operations — teaching copy

Open Warehouse_Class.pptx. Use the worked slides first, then the guided notebook. The student deck omits Pingo and lecturer notes.

## A 90-minute lecture

1. Slides 1–4, 10 minutes. Introduce WO000001 on slide 3. Define an order and explain the assumed unit-pick convention. Ask why an in-stock order can still wait. Trace the warehouse process.
2. Slides 5–8, 20 minutes. Work WO000001 by hand. Compare WO000002. Ask which extra event record would explain the time after picking.
3. Slides 9–10, 10 minutes. Compare orders with picks. Explain how the notebook selects slow orders and handles missing starts.
4. Slides 11–13, 15 minutes. State the four illustrative inputs. Calculate 340 picks of capacity, 2.35 required hours and the 21.18 minute gap on the board.
5. Slide 14, 25–30 minutes. Open Warehouse_Guided_Student.ipynb in Colab using File > Upload notebook. Upload warehouse_ops_orders_class_v2.csv when prompted. Run setup and functions once. Students run each baseline before changing its marked input. Use Warehouse_Guided_Solutions.ipynb for the worked runs and discussion.
6. Slides 16–19, 5–10 minutes. Review the daily roster, task significance and quiz. Slide 15 introduces the independent Challenge, estimated 40–50 minutes.

## Shorter session

Teach slides 1–9 and 11–14. Complete guided experiments 1, 2, 4 and 5 in class. Retain experiment 3 and the Challenge for independent completion.

## Opening words

An item can be in stock while an order waits. Today we will measure where the time goes. We will then calculate how much picking time to allocate for a stated workload.

## Assumptions to state aloud

The order dataset records a whole-team daily roster. It does not record the time assigned to picking. The separate planning example assumes one person assigned for two hours, 200 picks per active picker-hour and 85% loading. At 85%, each scheduled hour contains 51 planned active picking minutes. These figures are illustrative. Daily totals do not establish whether the worker is available at the time needed.

## Colab and Pingo

Notebook upload and CSV upload are supported. Live Colab publication and TinyURL destinations await lecturer review. The deck retains the existing Hof Pingo session graphic. Import the new Warehouse_Pingo.xml and verify the session before using its QR code. If there is no time to import, ask the questions verbally from Pingo_answer_key.md.

## Explain the numbers on slides 11–13

20 customer orders each need 20 units: 400 unit picks. One picker is assigned from 10:00 until the noon picking deadline. Rate is an illustrative 200 units per active hour. 85% loading means 51 active minutes and 9 minutes for interruptions per scheduled hour. Thus each scheduled hour covers 170 units, and two hours cover 340. The remaining 60 units require 21.18 scheduled minutes. Starting at 09:38 gives 22 extra minutes before noon, provided stock and access are ready. Three additional orders raise the workload to 460 units. The rate and loading stay fixed.

## Purpose of the five experiments

1. Order cycle. Measure where two orders spend their elapsed time. Decision: Choose whether to investigate picking, packing or dispatch waiting. Ask: Which interval would you investigate, and which extra event record would help?

2. Daily workload. Compare customer order counts with the picking work attached to them. Decision: Choose a workload measure for daily picking allocation. Ask: Which day has more picking work, and why is order count alone insufficient?

3. Slow orders. Check whether the time pattern also appears in a larger group of slow orders. Decision: Prioritize an investigation using a defined group of orders. Ask: Which interval deserves investigation, and what evidence is still missing?

4. More picks. Calculate required picking time when workload rises by 15%. Decision: Assess whether the assigned picker can finish before the picking cutoff. Ask: How much additional scheduled time is needed before noon?

5. More time. Test whether increasing the allocation covers the planned picking work. Decision: Choose a labor allocation that supports the packing and carrier handover schedule. Ask: Does the allocation cover picking, and what must you check before moving the extra hour?
