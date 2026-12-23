[English](README.md) · [Русский](README.ru.md)　 |　 [Run the demo](docs/publishing.md) · [Product brief](docs/product-overview.md) · [Research note](docs/research.md)

# StudyForecast · Prototype showcase

**This is a demonstration of the basic StudyForecast prototype developed for a master’s research project.** Explore student and instructor workflows in an interactive, offline simulation with synthetic examples. The demo is for exploring the interface only. It offers no production service, and its forecasts do not establish how accurately future university grades can be predicted. The research application’s source code, backend, models and data remain private.

**University research project in learning analytics and student performance forecasting**  
Bekzot Abduvakhapov · Product decisions, research direction and AI-assisted development

![Research · Synthetic data · Offline demo](assets/diagrams/status.png)

> A student submits a partially correct solution. Should the instructor return it, award partial credit or investigate a gap in the checks? StudyForecast connects that decision to the student's learning history and the next assessment.

![Instructor journal with weekly marks and a pending decision](assets/screenshots/journal.png)

*Research application in Kazakh · Synthetic class · The highlighted week contains one submission awaiting review. Test fixtures supply check results throughout this gallery.*

**Try the case in two minutes.** On GitHub, choose **Code → Download ZIP**, extract the archive and open [demo/index.html](demo/index.html) in a browser. Choose **Open assignment → Review as instructor → Return for revision**. Switch back to the student, revise the example and approve it as the instructor. [Full walkthrough](docs/user-flows.md)

## 01 · Project Overview

StudyForecast studies how evidence from weekly coursework can help instructors anticipate performance on two university checkpoints. A database course provides a working example. The broader question is when an instructor has enough evidence to offer useful support.

## 02 · Problem Statement

Two students can receive the same mark for different reasons. One may repeat a mistake. The other may have a missing submission or an incomplete check. A gradebook alone makes these cases hard to distinguish, especially before a major assessment.

## 03 · Product Vision

Give instructors an early indication of who might need attention, show the work behind it and let them decide how to respond. Give students a concrete next step while there is still time to practise.

## 04 · Target Audience

| Audience | Decision |
| --- | --- |
| Students | Which requirement did I miss and what can I revise? |
| Instructors | Which work needs review and which topic warrants a tutorial? |
| Academic researchers | Does the evidence available today improve a later estimate? |

## 05 · My Role & Responsibilities

I defined the product concept, turned teaching problems into requirements, designed both user journeys and prioritised development tasks. I coordinated implementation with AI coding agents, reviewed behaviour, checked quality and made product decisions. I also framed the research hypotheses and analysed results.

One decision illustrates the trade-off. I kept skill-level feedback useful for teaching while treating any gain in predictive accuracy as a separate question. The experiment did not justify a more complex forecast.

## 06 · Key Features

| Capability | Product status | Portfolio treatment |
| --- | --- | --- |
| Groups, tasks, submissions and version history | Implemented | Real screens and a short scripted revision |
| Rubric checks for prepared SQL tasks | Implemented, with a separate execution service | Test responses in screenshots and fixed examples in the demo |
| Journal, skills and instructor decisions | Implemented | Captures plus interactive review |
| Next-practice estimate | Historical baseline with an insufficient-history state | Fixed estimate and error after grading |
| Checkpoint forecasting | Research implementation with data-dependent behaviour | Illustrative values and support categories |
| Language-model suggestions | Optional, configuration-dependent | Template guidance only |

## 07 · Student Experience

The student opens the course, checks prior marks and submits a file for a weekly assignment. The reviewed result belongs to a specific attempt. If the instructor returns it, the student can submit a revision.

![Student record book in the application](assets/screenshots/student.png)

## 08 · Instructor Dashboard

The instructor can move from a group summary to the weekly journal, inspect skill evidence and open work awaiting review. A blocked check provides no evidence about the dependent skill. This matters when deciding whether to offer extra practice.

![Instructor overview of the synthetic group](assets/screenshots/instructor.png)

## 09 · AI & Machine Learning

The next-practice baseline summarises earlier approved work. The checkpoint study compares numerical models using evidence available by the forecast date. A separate, optional language-model service can suggest explanations. It cannot assign the official grade. The offline demo uses scripted hints with no live model.

## 10 · Human-in-the-Loop

A teacher can approve a proposed score, return the work or enter a different mark. Earlier decisions remain in the history. Revising an answer calls for a fresh review.

![Instructor decision panel](assets/screenshots/decision.png)

## 11 · System Architecture

```mermaid
flowchart LR
 A[Weekly task] --> B[Submission]
 B --> C[Checks]
 C --> D{Teacher review}
 D -->|Revise| B
 D -->|Confirm| E[Learning record]
 E --> F[Skill history]
 E --> G[Forecast]
```

[Architecture and component boundaries](docs/architecture.md)

## 12 · Data Analytics

The weekly journal distinguishes an observed zero, missing work and a pending decision. The skill view helps an instructor trace a pattern back to the work that produced it. For a pilot, I would measure review time and revision completion alongside forecast coverage and error. [Definitions and denominators](docs/product-overview.md)

![Skill matrix with observed and unavailable evidence](assets/screenshots/skills.png)

## 13 · Research & Experiments

The research separates numeric checkpoint estimates, the next practice mark and a historical binary course-completion study. The last of these used public learning data and exposed a trade-off between ranking and probability error. A separate synthetic feedback evaluation found that constrained suggestions still needed review.

## 14 · Results & Limitations

| Recorded evidence | Product implication |
| --- | --- |
| The weekly model's mean absolute error was **6.73** and **5.93** points at two checkpoint horizons in a study of **25 synthetic learners**. | Keep a simple model as a reference. Extra skill and trajectory features showed no conclusive advantage. |
| Three of twelve executable defects escaped an initial technical fixture. A second fixture caught those cases. | Check edge cases before accepting an answer. The sample cannot support a general detection rate. |

No real-cohort checkpoint accuracy or improvement in learning has been established. A forecast should prompt a conversation. [Evidence, limits and evaluation plan](docs/research.md)

A focused local run passed **89 tests** covering scenarios such as course separation, assignment drafts and review states. The technical checks do not measure forecast accuracy.

## 15 · Product Roadmap

Clarify ambiguous assessment cases, agree on outcome timing, then run a permissioned pilot on a later cohort. Evaluate teacher workload and student understanding before extending to more courses. [Proposed milestones](docs/roadmap.md)

## 16 · Technology Stack

| Layer | Technologies |
| --- | --- |
| Research application | Python, FastAPI, Jinja, SQLite, SQLAlchemy, Alembic |
| Assessment and analysis | MySQL, pandas, NumPy, scikit-learn, pytest |
| Independent demo | HTML, CSS, JavaScript, inline SVG |

## 17 · Demo & Screenshots

The original screens below use a synthetic group and fixture responses. The independent English and Russian walkthrough runs locally without credentials, a server or installation. All forecasts and support labels in it are fictional.

[Sign-in](assets/screenshots/login.png) · [Assignment upload](assets/screenshots/assignment.png) · [Check summary](assets/screenshots/review.png) · [Reviewed result](assets/screenshots/result.png) · [Weekly trend](assets/screenshots/progress.png) · [Student profile](assets/screenshots/detail.png) · [Offline demo preview](assets/demo/walkthrough.png) · [How to run the demo](docs/publishing.md)

## 18 · Source Code Availability

The source code is private due to ongoing academic research. This repository provides a public overview of the product, its functionality, research methodology, and an interactive demonstration using synthetic data.
