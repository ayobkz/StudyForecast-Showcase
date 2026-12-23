[StudyForecast](../README.md) · [Русский](../README.ru.md) · [Walkthrough](user-flows.md)

# Product brief | From weekly work to earlier support

A lecturer has time for a handful of tutorials before the next assessment. A low mark can mean a topic needs work, a submission is missing, or a check could not run. Each calls for a different response. StudyForecast keeps the distinction visible from the first check to the final review.

## Decisions the product supports

| Person | Decision | Evidence | Safeguard |
| --- | --- | --- | --- |
| Student | What should I try again? | Reviewed attempt and feedback | A provisional check cannot silently become the final mark |
| Instructor | Is the evidence strong enough to grade? | Submission version, checks and reasons | Return or override with a record of the decision |
| Course lead | Where would a tutorial help? | Skill coverage and repeated errors in the group | Look at observed examples before interpreting a gap |
| Researcher | Does the forecast add useful information? | A prior estimate and a separately recorded outcome | Keep unavailable outcomes out of error calculations |

## A product choice

A failed setup can prevent several checks from running. Counting all of them as mistakes makes one problem look like many. Keeping a separate blocked state costs an extra explanation in the interface. It also gives an instructor a reason to investigate the setup before assigning remedial work.

## Proposed pilot scorecard

These are measurement proposals. No usage or impact figure has been measured in a university rollout.

| Measure | Unit and denominator | Decision it informs |
| --- | --- | --- |
| Review time | Median and 90th percentile from submission to first teacher decision among decided versions. Report pending count and age separately. | Where is the queue slowing down? |
| Revision completion | Returned tasks with a subsequent submission within seven days divided by returned tasks with a full seven-day follow-up, once per student and task | Do students know how to respond? |
| Forecast coverage | Eligible students with an estimate divided by eligible students at the same cutoff | Is a low error hiding many missing forecasts? |
| Absolute error | Mean distance in points to the official outcome, only for matched observations at the same horizon | Is the estimate more useful than a simple reference? |

Inspect missingness by group and week. Compare successive cohorts only with a consistent target and calendar. A change in review time alone cannot establish a learning benefit.

## Scope

The prototype connects tasks, evidence, teacher judgement and forecasting. The database course provides concrete checks. Another discipline needs its own validated criteria. Live deployment, broad subject coverage and improved student outcomes remain open questions.
