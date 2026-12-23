[StudyForecast](../README.md) · [Product measures](product-overview.md)

# Research note | What did the evidence support?

The local research question concerns **numeric checkpoint scores**. A practice estimate concerns a different event. A separate exploratory study of public course completion addressed a binary outcome. Their metrics should never be pooled.

## Evidence from completed work

| Question | Evidence and finding | Decision or limit |
| --- | --- | --- |
| Can weekly evidence support checkpoint estimation? | In a recorded comparison on **25 synthetic learners**, the weekly model had mean absolute errors of **6.73** and **5.93** points at the two primary checkpoint horizons. Each learner was held out in turn. | Synthetic targets reflect assumptions in the generator. These errors do not estimate performance in a real class. |
| Do extra skill and trajectory variables help? | The comparison did not resolve a consistent improvement over the weekly model. Exploratory intervals for the paired differences included zero. A simple recalibrated reference was competitive at the first checkpoint. | Retain the simpler option for the card. Keep skills available to explain learning needs. Validate against strong baselines on later cohorts. |
| Can a checker miss a plausible wrong answer? | A recorded technical exercise accepted nine valid examples. An initial fixture missed three of twelve executable defects. A second fixture caught those three. Three early execution failures were considered separately. | Broader test cases matter. This small constructed set cannot establish a real-world detection rate. |
| Are language-model explanations ready to grade? | A preliminary run on 80 synthetic submissions reduced unsupported labels under constraints, but matching the intended diagnostic codes remained weak. Only 36 distinct programs qualified for the main code comparison. | Keep explanations advisory. The run had exclusions and procedural limitations. No provider is called here. |
| Does better ranking imply reliable probabilities? | In the separate Open University Learning Analytics Dataset study, the later snapshot improved ranking over a constant reference but worsened the Brier score. | Ranking and calibration need separate checks. These historical course-completion findings say nothing about local checkpoint accuracy. |

These are summaries of recorded studies. The portfolio does not distribute the datasets, prompts, trained models or research implementation. The interactive pages use separate fictional values.

## How to read the metrics

Mean absolute error (MAE) measures the average distance between a frozen prediction and its matching outcome in grade points. A prediction of 73 followed by an approved result of 80 contributes 7 points of error. Missing outcomes contribute no error term and need a separate count. A lower Brier score indicates better squared probability error for a binary outcome.

## What a pilot must establish

Agree on the target and observation time before collecting data. Obtain permission and minimise student data. Check the calendar and late grades. Compare with a credible reference on a later cohort. Report coverage, missing outcomes, uncertainty and subgroup performance where counts permit. Test whether instructors act on the information and whether students benefit. A risk indicator alone is insufficient grounds for a grading decision.
