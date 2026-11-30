# C1 Live Course Availability, Simplified PRD (StreamLine)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Instructors

## 1. The Big Picture
- **Vision:** To eliminate double booking, instructor frustration, and time wasting for both instructor and program coordinator
- **Press release:** **Product School Introduces a Smarter Way to Schedule Instructor-Led Courses**

Gone are the days of endless email threads, competing course requests, and waiting days for confirmation. Product School is introducing a Live Course Availability Board, giving instructors real-time visibility into available teaching opportunities and allowing them to identify courses that fit their schedules—all in one centralized platform.

With manual scheduling currently consuming 10.2 hours per scheduling round and generating an average of nine scheduling conflicts, this initiative aims to cut administrative time by 50%, accelerate course staffing, and reduce the risk of course cancellations and lost revenue. By removing scheduling frustrations, Product School also aims to improve instructor retention, reduce the need for last-minute recruitment, and maintain a reliable pool of high-quality instructors—all without sacrificing the personal relationships that make its instructor community unique.
- **Success metric:** Cutting the time spent scheduling these courses by 50%
- **Guardrail:** Maintain instructor satisfaction with personal communication at or above: - 4.2/5 for part-time instructors. - 4.4/5 for full-time instructors.

## 2. The Details
### User stories
- As an instructor I want a simplified web page where I can go to see all courses that are available and not already claimed by another instructor so that I can choose what to teach without having to wait for confirmation and back and forth.
- As a program coordinator, I want a way to schedule instructors that does not involve working through individual email threads on Google to see who got back to me first, and cross referencing emails of who chose what.
### Screens to build
- 1. Live Course Availability Board- View available courses, dates, times, and availability statuses. Expand course details and submit a request.
- 2. Instructor Request & Confirmation Page- Confirm that a request was received and allow instructors to track pending, approved, or declined assignments.
- 3. Program Coordinator Dashboard- Publish courses, review requests, approve or decline assignments, and manage course availability.
### Functional requirements
- The availability board must display the course name, start date, end date, teaching days, session times, and time zone for every published course.
- Every course must display a status of Available, Pending Approval, or Filled.
- Instructors must be able to submit a request for an available course.
- Instructors must receive immediate acknowledgment when a request is submitted.
- Instructors must be able to view the status of their requests.
- The Program Coordinator must be able to publish, edit, and remove courses.
- The Program Coordinator must be able to approve or decline instructor requests.
- Course availability must update automatically across all three screens when an assignment status changes.
### Smart behaviors (Situation → Outcome)
- If the coordinator publishes a course → Then it appears on the availability board.
- If an instructor requests a course → Then its status changes to Pending Approval.
- If a course is pending or filled → Then the request button is disabled.
- If an instructor submits a request → Then they see a confirmation that their request is awaiting approval.
- If the coordinator approves a request → Then the course status changes to Filled and the instructor sees their confirmed assignment.
- If the coordinator declines a request → Then the course becomes available again and the instructor's request status changes to Declined.
### Technical constraints
- Build only the three defined screens.
- Use mock course and instructor data.
- No external APIs or Salesforce integrations.
- No backend database.
- Use React's useState for managing course availability and request statuses.
- No authentication or login system; simulate instructor and coordinator views.
- No actual email notifications; simulate confirmations within the interface.
- No AI-powered recommendations or advanced filtering.

## 3. The Logistics
### Features out
- AI-powered course recommendations and instructor matching.
- Ranked course preference submissions.
- Automated contract and payroll generation.
- Instructor-to-instructor course swaps.
- Advanced scheduling analytics.
- External integrations and automated emails.
### Edge cases & safety guard
- Edge Cases & Safety Guard
- - Two instructors attempt to request the same course → Prevent the second request once the course is marked as Pending Approval.
- - No courses are available → Display a message explaining that there are currently no available courses.
- - The coordinator declines a request → Return the course to Available status and update the instructor's request status to Declined.
- - A course has incomplete scheduling information → Prevent the coordinator from publishing it.
- - An instructor accidentally clicks the request button twice → Prevent duplicate requests.
- Safety Guard: The product must NEVER confirm two instructors for the same course, display a filled course as available, or confirm an assignment without coordinator approval.
### Decision log
- 3. Decision Log
- Limit the prototype to three screens → Focus development on course visibility, request confirmation, and coordinator approval within the three-week sprint.
- Retain coordinator approval rather than allowing automatic assignments → Maintain control over instructor selection while reducing manual communication and scheduling conflicts.
### Evals
- Accuracy → 100% of displayed course availability statuses match the coordinator's dashboard.
- Time-on-task → Instructors can find an available course and submit a request in under 60 seconds.
- Safety → Zero duplicate assignments or confirmations without coordinator approval across all test scenarios.

## MoSCoW scope
- **Must:** Centralized board displaying available courses.; Essential course details: course name, start date, end date, teaching days, session times, and time zone.; Clear availability statuses: Available, Pending Approval, and Filled.; Real-time availability updates when course statuses change.; Coordinator ability to publish courses and manage availability.
- **Should:** Basic filtering by course type, date, and availability.; Automatic time zone conversion.; Ability to sort courses by start date.
- **Could:** Calendar view of available courses.; Notifications when new courses become available.; Ability to bookmark courses of interest.; Saved filter preferences.; Calendar integration to identify potential scheduling conflicts.
- **Won't (now):** AI-powered course recommendations.; Personalized course matching based on instructor experience.; Ranked course preference submissions.; Automated contract and payroll generation.; Instructor-to-instructor course swaps.; Advanced scheduling analytics.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
