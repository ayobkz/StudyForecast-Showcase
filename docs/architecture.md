[StudyForecast](../README.md) · [Research](research.md)

# Architecture and trust boundaries

![Evidence moves from assignment to review and forecasting](../assets/diagrams/evidence.png)

| Layer | Responsibility | Boundary |
| --- | --- | --- |
| Web application | Student workspace and instructor journal, rendered in Kazakh | Role and course membership limit access |
| Assessment | Versioned assignments, submissions and a separate SQL execution process | A result belongs to a specific attempt. Execution failures must remain visible. |
| Review | Teacher decisions, explanations and correction history | A new submission needs a fresh decision |
| Learning records | Course, enrolment, observations, grades and distinct assessment outcomes | A shared name or week does not merge courses |
| Research | Time-bounded estimates, comparison and evaluation | A new observation cannot justify a past forecast retroactively |

The application uses Python, FastAPI and Jinja for the web layer, SQLite with SQLAlchemy and Alembic for records, and a separate MySQL environment for supported SQL tasks. Research code uses pandas, NumPy and scikit-learn. A configured language model can suggest feedback for review. A template path is available without an external provider.

## Portfolio boundary

The offline demonstration has its own HTML, CSS and JavaScript. It holds a small fictional group in memory. It does not evaluate submitted code, run a model, call a service, collect analytics or save a grade to a server. Reloading discards decisions. The application screenshots were captured separately in a browser using synthetic records.
