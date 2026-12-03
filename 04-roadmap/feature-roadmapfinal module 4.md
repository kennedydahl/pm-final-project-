# Feature Roadmap, Module 4 · Instructor Scheduling Portal

**Team:** 2 engineers + 1 designer\
**Strategy:** Velocity\
**Sprint:** 3 weeks

## Strategic anchors

-   **Primary persona:** Part-time Product School instructor.
-   **Secondary persona:** Program Coordinator.
-   **Primary metric:** Reduce manual scheduling coordination time by
    50%, from 10.2 hours to 5.1 hours or less per scheduling round.
-   **Moment of misery:** Instructors select courses only to discover
    they have already been claimed, forcing them to rearrange their
    schedules and wait for another confirmation. The coordinator
    manually tracks requests across email threads, creating conflicts
    and unnecessary administrative work.
-   **Guardrail:** Maintain instructor satisfaction with personal
    communication at or above 4.2/5.

## Scoring

  --------------------------------------------------------------------------------------------
  Feature               Value   Effort Quadrant   Decision   Rationale
  ------------------- ------- -------- ---------- ---------- ---------------------------------
  C1 Live Course            5        3 Quick Win  Now        Shows current availability and
  Availability Board                                         reduces requests for unavailable
                                                             courses.

  C2 Course Request &                5 3 Quic     k Win      Now Collects multiple requests;
  Assignment Lock                                            locks only after coordinator
                                                             approval.

  C3                        4        2 Quick Win  Now        Automatically notifies
  Auto-Confirmation                                          instructors after coordinator
                                                             approval, reducing follow-ups.

  C4 Fair-Start             3        3 Fill-In    Later      Improves time-zone fairness but
  Selection Window                                           has less direct impact on
                                                             coordination time.

  C5 Ranked                 3        4 Time       Cut        Introduces complex allocation
  Preference                           Sinker                rules.
  Submission                                                 

  C6 Swap Request           5        5 Major      Next       Addresses undocumented swaps but
  Flow                                 Project               requires downstream integrations.

  C7 Personal Invite        3        1 Fill-In    Now        Protects the personal
  Message                                                    communication guardrail with
                                                             minimal effort.

  C8 Contract &             3        5 Time       Cut        Requires complex integrations
  Payroll Sync                         Sinker                outside the primary scheduling
                                                             problem.

  C9 Reminder Nudges        3        2 Fill-In    Later      Reduces manual chasing, but
                                                             confirmation is the larger
                                                             bottleneck.

  C10 AI Course             1        5 Time       Cut        Addresses a need not validated by
  Matchmaker                           Sinker                instructor research.
  --------------------------------------------------------------------------------------------

## Roadmap

### NOW --- 3-week sprint

-   **C1 Live Course Availability Board:** Show available courses in
    real time.
-   **C2 Course Request & Assignment Lock:** Accept multiple instructor
    requests per course; lock the course only when the coordinator
    approves one instructor.
-   **C3 Auto-Confirmation:** Automatically notify instructors after
    coordinator approval.
-   **C7 Personal Invite Message:** Preserve personal communication as a
    small supporting feature.

### NEXT --- Following 1--2 sprints

-   **C6 Swap Request Flow:** Address the 31% of instructors swapping
    courses informally without official documentation.

### LATER --- Backlog

-   **C4 Fair-Start Selection Window:** Improve fairness across time
    zones.
-   **C9 Reminder Nudges:** Reduce manual chasing of responses.

### Cut List

-   **C5 Ranked Preference Submission:** Avoid complex allocation rules.
-   **C8 Contract & Payroll Sync:** Avoid premature downstream
    integrations.
-   **C10 AI Course Matchmaker:** Avoid unvalidated AI functionality.

## Scoring notes

Value 4--5 is high; effort 1--3 is lower effort. Overrides: C3 value 5
to 4, C6 value 4 to 5, and C7 value 5 to 3. C7 remains in NOW to protect
the guardrail. Effort estimates and sprint scope are provisional.
Baseline metrics are fictional course data, not verified Product School
metrics. Final instructor assignment remains subject to coordinator
approval. Human override: C2 no longer reserves courses on request;
multiple instructors may apply until one is selected. Scores remain
provisional.
