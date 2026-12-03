# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on instructor feedback and data showing an average confirmation time of 52 hours, nine scheduling conflicts per round, and 10.2 hours of manual coordination, I believe introducing the Instructor Scheduling Portal will improve scheduling efficiency and the instructor experience while reducing the risk of instructor churn and unfilled courses. Success will be measured by a 50% reduction in manual coordination time, from 10.2 hours to 5.1 hours or less per scheduling round, while maintaining instructor satisfaction with personal communication at or above 4.2/5. I will evaluate the initiative after three complete monthly scheduling rounds.
- **From M3, your primary success metric & guardrail metric:** Primary Success Metric: Reduce manual scheduling coordination time by 50%, from 10.2 hours to 5.1 hours or less per scheduling round.

Guardrail Metric: Maintain part-time instructor satisfaction with personal communication at or above 4.2/5, ensuring that increased scheduling efficiency does not negatively impact instructor relationships.
- **From M4, the feature you scoped in your PRD this is what you're testing:** C1 — Live Course Availability Board: A centralized, real-time scheduling board where instructors can view available courses, submit teaching requests, and track their approval status. Multiple instructors can request the same course, and the course only becomes unavailable once the program coordinator selects and approves an instructor.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** C1 — Live Course Availability Board, allowing instructors to view available courses, submit requests, and track their approval status.
- **Persona pull your M2 persona:** Part-time Product School instructors who balance teaching commitments with their existing full-time jobs and personal schedules.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Instructors shift from manually emailing course preferences to independently viewing available courses, submitting requests, and tracking their confirmation status, reducing the coordinator's manual workload.
- **Primary success metric the one number that defines success, from M3:** Reduce manual scheduling coordination time by 50%, to 5.1 hours or less per scheduling round.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 10.2 hours of manual coordination per scheduling round.
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Maintain part-time instructor satisfaction with personal communication at or above 4.2/5. Any decline below 4.2/5 will trigger an investigation.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** A 25% reduction in manual scheduling coordination time, from 10.2 hours to 7.65 hours per scheduling round.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 16 instructors per arm, with 32 instructors participating in total as an initial pilot. The standard sample size calculator is not applicable because the primary metric measures coordination time rather than a conversion rate. This sample size is based on the available instructor population, not a statistical power calculation.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** A 50/50 traffic split, with 16 instructors using the existing email-based scheduling process and 16 using the Instructor Scheduling Portal. The experiment will run for three months, covering three complete monthly scheduling rounds. Both groups will receive separate, comparable sets of courses, and coordinator time will be tracked separately and normalized per course.
- **Significance threshold p < 0.05 is standard, explain any deviation:** A significance threshold of p < 0.05, with a desired statistical power of 80%. However, due to the limited instructor population and single coordinator, the initial experiment will be treated as a pilot, and results may be directional rather than statistically conclusive.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** The existing email-based scheduling process. The program coordinator emails available courses to instructors, who review their schedules and respond with their teaching preferences. The coordinator manually tracks requests, cross-references email threads, selects instructors, and communicates confirmations.

Instructors lack real-time visibility into course availability, resulting in repeated requests and unnecessary back-and-forth. The M3 sample data shows an average confirmation delay of 52 hours, nine scheduling conflicts, and 10.2 hours of manual coordination per scheduling round.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Variant (B)
Introduce C1 — Live Course Availability Board, as defined in the M4 PRD, with three screens:
- Live Course Availability Board: Instructors view course names, dates, teaching days, times, time zones, and availability statuses and submit requests.
- Coordinator Dashboard: The coordinator publishes courses, reviews multiple instructor requests grouped by course, and approves or declines requests.
- Instructor Request Status: Instructors receive immediate acknowledgment and can track their requests as Pending Approval, Confirmed, or Not Selected.
Multiple instructors can request the same course. Courses remain available until the coordinator approves an instructor, at which point availability and individual request statuses automatically update.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** Same program coordinator.



Same instructor eligibility requirements.



Same instructor selection and approval criteria.



Same number of instructors per group.



Comparable course quantities, types, and scheduling complexity.



Same monthly scheduling cadence.



Same scheduling deadlines.



Same standards for personal communication and instructor support.



Same compensation and contractual arrangements.



Same method for measuring coordination time and instructor satisfaction.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that introducing the Live Course Availability Board for part-time Product School instructors will result in instructors independently viewing available courses, submitting teaching requests, and tracking their confirmation status rather than relying on manual email communication, as measured by a 50% reduction in manual scheduling coordination time, from 10.2 hours to 5.1 hours or less per scheduling round, within three months. We will protect instructor satisfaction with personal communication, maintaining a score of at least 4.2/5, throughout the test.
- **Your shipping criteria (filled in):** SHIP: We will ship if manual scheduling coordination time decreases by at least 25% (from 10.2 hours to 7.65 hours or less per equivalent scheduling round), with statistical significance of p < 0.05, and instructor satisfaction with personal communication remains at or above 4.2/5 after three months.

ITERATE: We will iterate if manual coordination time decreases but the improvement is below 25%, the results are inconclusive, or instructor satisfaction drops below 4.2/5.

KILL: We will discontinue the current solution if reliable results show no improvement in manual coordination time or an increase in administrative workload.

READ DATE: The read date is fixed at the end of three complete monthly scheduling rounds. No primary metric results will be reviewed before this date, although guardrail and safety issues will be monitored throughout the experiment.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter to define was the sample size per arm because my primary metric measures manual coordination time rather than a conversion rate. Having only one program coordinator also makes it difficult to conduct a statistically reliable A/B test. This did not change my original hypothesis, but it did change my approach to testing. I decided to treat the experiment as an initial pilot and evaluate the results over three monthly scheduling rounds before making a final decision.
