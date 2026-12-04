# Warehouse Challenge clarity review

Ready for lecturer review. All five published question texts are preserved verbatim.

## Changes made

| Location | Gap addressed | Correction |
|---|---|---|
| Before the questions | Scheduled and active picking time were insufficiently distinguished | Defined both, explained 85% as 51 active minutes per scheduled hour, and added formulas with units |
| Before the questions | Decimal hours could be read as clock minutes | Added an independent worked example and full-precision rounding guidance |
| Case and decision guidance | Aggregate picker-hours could imply a single worker extending beyond noon | Distinguished the regular picker's three-hour window from total labor and made helper availability a condition |
| Case | Parallel-work feasibility was implicit | Explained unit sharing, same-rate assumption, consolidation and practical assignment overhead |
| Case | Packing duration could be read as per order or scaled without evidence | Defined it as the fixed planned duration for the whole day's scenario workload |
| Data reference | Dispatch commitment and customer arrival could be confused | Defined latest dispatch, deferral approval, packing/collection checks and the missing delivery evidence |
| All five tasks | THINK and DECIDE prompts repeated generic instructions | Replaced them with task-specific guidance using displayed numerical and operating evidence |
| Setup and functions | Some schedule implications were only explained in solutions | Displayed full operating plan, maximum regular-picker hours, packing finish and interval to collection |
| Solutions | Several answers duplicated a simple calculation without integrating constraints | Rewrote complete numerical, interpretive and conditional operational answers |

## Per-task checks

1. Baseline: Wednesday gap 63.53 scheduled minutes. Passed.
2. Three hours: 10 picks uncovered, 3.53 additional minutes, three-hour regular window. Passed.
3. Lower rate: 13.33 additional minutes; 134-minute allocation from 09:46 fits the recorded window. Passed.
4. Deferral: five eligible orders provide 100 picks; daily gaps 28.24 and 35.29 sum to the original 63.53. Passed.
5. Recommendation: 183.53 required minutes round to 184; regular picker supplies at most 180. Packing finishes at 12:45 in the plan, leaving 15 minutes until collection. Passed.

## Verification and limits

Student setup, the full solution and a completed copy of the student workbook executed in fresh kernels using live GitHub CSVs. Student answer cells remain blank in the delivered student workbook. Question texts match the prior local published-question version exactly. Independent arithmetic, eligibility and time-window checks passed. Definitions and required evidence were checked for each task. No classroom observation or live Colab UI run was performed. Helper availability, actual packing duration, collection execution and customer arrival are outside the records. The latest notebook changes require a GitHub push.
