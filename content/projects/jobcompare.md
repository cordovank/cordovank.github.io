---
id: project_jobcompare
label: JobCompare (Android App)
section: projects
tags: [android, java, sqlite, junit, espresso, jacoco, uml, use cases, requirements, test plan, traceability, software engineering, team project, georgia tech, software development process]
---
JobCompare is a single-user Android app, written in Java, for comparing job offers on more than salary. The user enters a current job (optional) and any number of job offers, sets a weight from 0 to 9 for each factor, and sees every job ranked by one Job Score, then compares any two side by side. Salary and bonus are adjusted for the cost of living (value × 100 / cost-of-living index), and the score also counts health insurance, employee product discount, child adoption assistance spread over three years, and dental insurance. If every weight is 0, all factors count equally. All data is stored locally in SQLite; there is no network or server.

It was the four-person group project for Software Development Process in Nellie's Georgia Tech M.S. The team followed a full process across four deliverables: requirements, a use case model, a UML class design, a test plan, and a traceability matrix mapping every requirement to use cases and tests. The app has 57 JUnit unit tests and 49 Espresso UI tests, with JaCoCo coverage of 98 to 100 percent on the core scoring classes. The logic classes (JobComparisonApp, Job, ComparisonSettings) are kept free of Android code so they can be unit-tested without an emulator.

As Requirements Analyst and developer, Nellie owned the use case model and diagram, built the SQLite persistence layer (JobDatabase) and the job form screen with inline field errors, found the root causes of the functional test failures, wrote the final test-gap checklist against the use cases, and led code review and final integration. The source repository is private because it is graded coursework.
