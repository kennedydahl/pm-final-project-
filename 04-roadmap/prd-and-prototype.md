# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** C1 — Live Course Availability Board: A centralized, real-time scheduling board where instructors can view available courses, submit teaching requests, and track their confirmation status while the coordinator retains final approval.
- **My finalized Must-Haves (after overriding the AI):** Centralized board displaying all available courses in real time.



Essential course details, including course name, start and end dates, teaching days, times, and time zone.



Clear course availability statuses: Available and Filled.



Ability for multiple instructors to request the same available course.



Immediate acknowledgment of submitted requests and visibility into individual request status.



Coordinator dashboard to publish courses, review all requests, and select the most suitable instructor.



Automatic availability updates once an instructor is approved, preventing further requests and duplicate assignments.



Automatic status updates for instructors who are confirmed or not selected.
- **What I demoted from Must → Should/Won’t, and why:** Immediate Reservation of requested courses to prevent conflicting requests.I agree with everything they said except that courses should automatically be put on hold when someone requests. If I deny the person who requests, another person who initially wanted it will not know it is available again until they log back on to check. Instead, the coordinator should be able to sift through the requests, she the order they came in, but deny any that might not be a fit.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** My PRD explicitly defines when a course becomes unavailable. A vague brief might have assumed that a course is locked as soon as an instructor requests it. Instead, my PRD specifies that multiple instructors can request the same course, and it only becomes filled once I approve an instructor. This ensures I retain control over selecting the most suitable instructor rather than prioritizing whoever responds first.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** Once I was under one of the instructor profiles that they made, I requested a course. When I switched to view as another instructor, it was not available for me to request as well.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://lovable.dev/preview/089UjDB1569rkK6i6VnCJNLQgCnvHO3s
