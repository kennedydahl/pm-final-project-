# A/B Experiment Brief, My own product

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | C1 Live Course Availability |
| Persona | Instructors/Lead Recruiter (Program Coordinator) |
| Expected outcome | with the new initiative, instructors will be able to self select the courses they are interested in, and be able to see real time availability/when courses are no longer available. This will also make it so that I do not double book courses. This reduces friction for the student success team as well- when courses are double booked they have to reach out to me to figure out which instructor is the correct instructor. |
| Primary success metric | Reduction of time spent scheduling new courses |
| Baseline rate | Current hours spent scheduling weekly is 10.2 |
| Guardrail metric | Maintain instructor satisfaction with personal communication at or above: - 4.2/5 for part-time instructors. - 4.4/5 for full-time instructors. |
| Guardrail boundary | Satisfaction must not fall below 4.2/5 for part-time instructors or 4.4/5 for full-time instructors. |
| Second guardrail | · |
| Minimum Detectable Effect | 25% reduction in time scheduling |
| Sample size per arm | 32 |
| Traffic split | 50/50 |
| Test duration | Three scheduling rounds |
| Significance threshold | 5% |

## Control vs. Variant
- **Control (A):** The current process entails manual email-based course selection, tracking instructor preferences, resolving scheduling conflicts, and confirming assignments. M3 funnel data identifies confirmation as the primary bottleneck, with an average wait of 52 hours and only 34% of instructors receiving confirmation within 48 hours. This inefficient workflow consumes 10.2 hours of coordinator time per scheduling round and contributes to instructor frustration.
- **Variant (B):** Screens to build
Live Course Availability Board- View available courses, dates, times, and availability statuses. Expand course details and submit a request.
Instructor Request & Confirmation Page- Confirm that a request was received and allow instructors to track pending, approved, or declined assignments.
Program Coordinator Dashboard- Publish courses, review requests, approve or decline assignments, and manage course availability.
Functional requirements
The availability board must display the course name, start date, end date, teaching days, session times, and time zone for every published course.
Every course must display a status of Available, Pending Approval, or Filled.
Instructors must be able to submit a request for an available course.
Instructors must receive immediate acknowledgment when a request is submitted.
Instructors must be able to view the status of their requests.
The Program Coordinator must be able to publish, edit, and remove courses.
The Program Coordinator must be able to approve or decline instructor requests.
Course availability must update automatically across all three screens when an assignment status changes.
- **Held constant (isolation check):** In both instances, I remain the decision maker. Additionally: number of courses offered, number of instructors per group, scheduling frequency, test duration, and personal communication standards. Both groups will have comparable course types and instructor experience levels.

## Hypothesis
> I believe that C1 Live Course Availability for Instructors/Lead Recruiter (Program Coordinator) will result in with the new initiative, instructors will be able to self select the courses they are interested in, and be able to see real time availability/when courses are no longer available. This will also make it so that I do not double book courses. This reduces friction for the student success team as well- when courses are double booked they have to reach out to me to figure out which instructor is the correct instructor., as measured by a 25% reduction in time scheduling change in Reduction of time spent scheduling new courses within Three scheduling rounds. We will protect Maintain instructor satisfaction with personal communication at or above: - 4.2/5 for part-time instructors. - 4.4/5 for full-time instructors. throughout the test.

## Shipping criteria
> We will **ship** if Reduction of time spent scheduling new courses improves by ≥ 25% reduction in time scheduling at 5% and Maintain instructor satisfaction with personal communication at or above: - 4.2/5 for part-time instructors. - 4.4/5 for full-time instructors. does not reach Satisfaction must not fall below 4.2/5 for part-time instructors or 4.4/5 for full-time instructors. after Three scheduling rounds.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of Three scheduling rounds, no results reviewed before this date.
