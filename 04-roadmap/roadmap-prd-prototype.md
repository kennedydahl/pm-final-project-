# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** Primary: Part-time Product School instructor. Secondary: Program Coordinator.
- **Primary success metric (M3), your leading indicator:** Reduce manual scheduling coordination time by 50%, from 10.2 hours to 5.1 hours or less per scheduling round.
- **Moment of misery (M2), the specific friction blocking the goal:** Instructors request courses without knowing whether they are still available, wait for confirmation, and may discover that their requested courses are already taken.
- **Guardrail metric (M3), what must not drop or break:** Maintain instructor satisfaction with personal communication at or above 4.2/5.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** C1 — Live Course Availability Board	Instructors can immediately see which courses are still available without having to wait for an email from me.
C3 — Auto-Confirmation	Instructors receive timely confirmation once I approve their request, reducing uncertainty and unnecessary follow-up emails.
C2 — Instant Claim & Lock	Reserving a course when an instructor requests it prevents conflicting requests and saves me time resolving double-bookings.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I reduced the value of C3 (Auto-Confirmation) from 5 to 4 because I still want to retain final approval of instructor assignments. Automating confirmation messages will reduce manual communication, but it will not completely eliminate the waiting period.

I also reduced C7 (Personal Invite Message) from 5 to 3 because, although it protects my guardrail, it does not directly reduce manual coordination time. I would still include it because of its low effort.

I changed C2 from Instant Claim & Lock to Course Request & Assignment Lock. I want multiple instructors to be able to request the same course so that I can select the most suitable instructor rather than prioritizing whoever responds first. The course will only become unavailable once I approve an instructor.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. The AI appropriately deprioritized C10 (AI Course Matchmaker), which was requested by the programme director, and C8 (Contract & Payroll Sync), which was requested by Finance. Neither directly addresses the primary persona's moment of misery, and both would introduce unnecessary complexity to the initial build.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. I would increase C6 (Swap Request Flow) from a value of 4 to 5 because the data shows that 31% of instructors swapped courses informally, with none of those swaps officially recorded. However, due to its high engineering effort, I would still keep it in the NEXT lane rather than include it in the initial sprint.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** I will prioritize C1 (Live Course Availability Board), C2 (Instant Claim & Lock), and C3 (Auto-Confirmation). These features directly address the lack of real-time availability, conflicting course requests, and delayed confirmations while reducing manual coordination time.

I will also incorporate C7 (Personal Invite Message) as a small supporting feature to protect my instructor satisfaction guardrail.
- **What I cut, and the “no” I’m protecting the scope from:** I cut C5 (Ranked Preference Submission), C8 (Contract & Payroll Sync), and C10 (AI Course Matchmaker). These features introduce additional complexity without directly addressing my primary persona's core friction. I want to protect the three-week sprint from unnecessary automation, complex integrations, and features that do not significantly contribute to my primary success metric.
- **Prototype/roadmap screenshot link (paste into your deliverables):** file:///Users/kennedy/Downloads/instructor-roadmap.html
## Interactive Prototype
[View the Instructor Scheduling Portal](https://lovable.dev/preview/089UjDB1569rkK6i6VnCJNLQgCnvHO3s)
