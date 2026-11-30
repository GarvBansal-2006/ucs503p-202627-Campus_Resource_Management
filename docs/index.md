![Tiet Logo](assets/tiet-logo.svg){ .tiet-logo }

**UCS503: Software Engineering (Project)**  
**Thapar Institute of Engineering & Technology, Patiala**

# **Campus Resource Management: Conflict Resolution System**
### ***An Automated Venue Booking, Conflict Detection & Resolution Platform***

<div class="badges" markdown>
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2F%20Vite-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![Backend](https://img.shields.io/badge/Backend-Node.js%20%2F%20Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://expressjs.com/)
[![Database](https://img.shields.io/badge/Database-MongoDB%20%2F%20Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Live Deployment](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=flat-square&logo=render&logoColor=white)](https://campus-resource-management-aecw.onrender.com)
[![Documentation](https://img.shields.io/badge/Docs-MkDocs%20%2F%20LaTeX-008080?style=flat-square)](https://www.mkdocs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://github.com/GarvBansal-2006/ucs503p-202627-Campus_Resource_Management)
</div>

---

## Academic & Team Profile

| Role | Team Member | Roll Number | Email | Department |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend Architect & UI/UX Lead** | **Arhana Mor** | <span style="white-space: nowrap;">`1024030773`</span> | <span style="white-space: nowrap;">[`amor_be24@thapar.edu`](mailto:amor_be24@thapar.edu)</span> | Computer Science & Engineering |
| **Project Lead, Backend Architect, & Git Coordinator** | **Garv Bansal** | <span style="white-space: nowrap;">`1024030988`</span> | <span style="white-space: nowrap;">[`gbansal_be24@thapar.edu`](mailto:gbansal_be24@thapar.edu)</span> | Computer Science & Engineering |

* **Academic Supervisor & Lab Instructor:** **Dr. Jeelani Asif** (Department of Computer Science & Engineering, TIET Patiala)
* **Course Code:** UCS503P — Software Engineering Project (Academic Year 2026–27)

### 🔑 Evaluation & Demo Credentials

| Role | Email | Password | Access Scope |
| :--- | :--- | :--- | :--- |
| **Faculty Coordinator** | `faculty1@test.edu` | `password` | Submit venue requests, inspect conflicts, and book alternative rooms |
| **System Administrator** | `admin1@test.edu` | `password` | Master schedule viewer, pending approval queue, and venue overrides |
| **Student** | `student1@test.edu` | `password` | Personalized timetable view (Batch `3c51`) and real-time conflict alerts |

---

## Executive Overview

Campus lecture halls and laboratories are often reallocated for placement activities, orientations, and other institutional events without timely notification to the affected batches and faculty. This results in last-minute class cancellations and inefficient venue reassignment due to the lack of readily available alternatives.

**The Conflict Resolution Problem:**
There is a fundamental communication gap between **when campus resources are preempted** and **when students and faculty are notified**. Manual venue reallocation is slow, unstructured, and often fails to identify suitable alternative rooms.

**Campus Resource Management** solves this through an automated venue booking platform:

1. **Venue Booking Portal:** Faculty submit booking requests specifying required capacity, venue, time slot, and affected student batches.
2. **Automated Conflict Detection:** Dynamically validates requests against existing bookings to generate instant conflict alerts.
3. **3D Spatial Venue Recommender:** Cross-examines available rooms using 3D Euclidean distances to rank suitable alternative venues, ensuring graceful conflict resolution and immediate notifications to all affected users.

---

## Key Platform Capabilities

<div class="grid cards" markdown>

-   :material-calendar-plus: **Venue Booking Interface**

    ---

    Faculty coordinators submit booking requests specifying required venue, capacity, time slot, and affected student batches.

-   :material-alert-circle-outline: **Automated Conflict Detection**

    ---

    The system dynamically validates requests against existing bookings and student batch schedules, generating immediate conflict alerts when resource collisions or double bookings are detected.

-   :material-map-marker-distance: **3D Spatial Venue Recommendation**

    ---

    For conflicting requests, the system automatically computes 3D Euclidean distances across campus blocks (LT, LP, and CSED) to identify and rank physically closest unoccupied venues.

-   :material-scale-balance: **Conflict Resolution & Approval Workflow**

    ---

    Administrators review pending venue requests in a centralized queue, inspect student rosters, and approve or reject allocations with custom administrative remarks.

-   :material-bell-ring-outline: **Automated Notifications**

    ---

    Affected students and faculty receive real-time notifications with status indicators whenever an activity is scheduled, relocated, or modified.

</div>

---

## System Architecture & Layered Decomposition

The platform decouples frontend interaction, backend logic, and database storage across 3 modular layers:

<div class="grid cards" markdown>

-   :material-monitor-dashboard: **Frontend Dashboard (React / Vite)**

    ---

    - Interactive Venue Booking Interface
    - Conflict Review & Resolution Panel
    - Real-Time Student/Faculty Notifications

-   :material-server-network: **Backend API Gateway (Express / Node.js)**

    ---

    - RESTful Endpoints & Role-Based Access Control
    - Automated Conflict Detection Service
    - 3D Spatial Venue Recommender

-   :material-database: **Data Layer (MongoDB / Mongoose)**

    ---

    - Users, Roles, and Permissions
    - Rooms & 3D Spatial Specifications
    - Dynamic Bookings, Allocations, and Notifications

</div>

---

## Interactive Prototype Demonstration

To test the live frontend and backend integration locally, launch the development servers. The prototype includes conflict detection capabilities for overlapping venue requests.

**Terminal 1: Start Backend API**
```bash
cd code/backend
npm install
npm run dev
```

**Terminal 2: Start Frontend Application**
```bash
cd code/frontend
npm install
npm run dev
```

---

## Formal Software Engineering & Architectural Deliverables

| Deliverable | Description | Format & Access Link |
| :--- | :--- | :--- |
| **Project Proposal** | Formal LaTeX project proposal document detailing problem formulation, scope, and technical roadmap | [View Proposal PDF](project-proposal/CampusResourceManagement.pdf) |
| **Project Presentation** | Evaluation deck with architecture diagrams and workflow proposals | [View Slide Deck PDF](Project_Presentation.pdf) |
| **UML Entity-Relationship Diagram** | Database architecture schema | [View ERD PDF](diagrams/ERDiagram.pdf) |
| **UML Data Flow Diagram** | System process decomposition and data verification flow | [View DFD PDF](diagrams/DataFlowDiagram.pdf) |
| **UML Use Case Diagram** | Actor boundaries and dependencies for coordinators, faculty, and students | [View Use Case PDF](diagrams/UseCase.pdf) |
| **UML Activity Diagram** | Workflow modeling for the automated conflict detection engine | [View Activity PDF](diagrams/activityDiagram.pdf) |
| **UML Class Diagram** | Structural domain classes, attributes, methods, and relationships | [View Class Diagram PDF](diagrams/classDiag.pdf) |
| **UML Sequence Diagram** | Interaction lifecycle between client, API gateway, conflict engine, and database | [View Sequence Diagram PDF](diagrams/SequenceDiagram.pdf) |
| **UML Collaboration Diagram** | Object interactions and message passing paths across system modules | [View Collaboration Diagram PDF](diagrams/CollaborationDiagram.pdf) |
| **UML Deployment Diagram** | Physical hardware, cloud nodes (Render/Atlas), and runtime artifacts | [View Deployment Diagram PDF](diagrams/deploymentdiagram.pdf) |
| **Prototype Report** | Detailed evaluation report of the MVP and backend logic | [View Prototype Report PDF](project-report-prototype-stage/CampusResourceAllocatorPrototypeDocument.pdf) |
| **Prototype Presentation** | Prototype evaluation presentation deck detailing the working MVP and architecture | [View Prototype Presentation PDF](Prototype%20Presentation.pdf) |
| **Final Report** | Formal comprehensive project report detailing complete system architecture and verification | [View Final Report PDF](Final_Report.pdf) |
| **Final Presentation** | Final project presentation deck covering system architecture, features, and evaluation | [View Final Presentation PDF](Final_Presentation.pdf) |
| **Project Gantt Chart** | Automated project schedule and tracking timeline | [View Gantt Chart PDF](simple-gantt-chart_ms.pdf) • [Download Excel (.xlsx)](simple-gantt-chart_ms.xlsx) |
| **System Test Cases** | Formal verification suite covering 15 test vectors across authentication, capacity validation, preemption, and 3D spatial collision resolution | [View Test Cases CSV](Test_Cases.csv) |

---

## Project Schedule & Gantt Chart

The project development lifecycle spans from **August 3, 2026 to November 30, 2026**, organized into 12 structured development and verification phases across the full MERN-stack architecture:

<div class="grid cards" markdown>

-   :material-file-pdf-box: **View Gantt Chart PDF**

    ---

    Official multi-page PDF schedule export detailing all 12 project phases, start/end dates, task assignments, and completion status.

    [:octicons-arrow-right-24: Open PDF Document](simple-gantt-chart_ms.pdf)

-   :material-file-excel: **Download Excel Spreadsheet**

    ---

    Interactive Microsoft Excel (.xlsx) Gantt chart tracking template with dynamic timeline visualization and task dependencies.

    [:octicons-arrow-right-24: Download .xlsx File](simple-gantt-chart_ms.xlsx)

</div>

### Project Phase Timeline Summary

| Phase | Scope & Core Milestones | Timeline | Status |
| :--- | :--- | :--- | :---: |
| **Phase 1: Project Planning & Requirements** | Problem statement, MVP scope, requirements gathering, and initial architecture | Aug 03 – Aug 09, 2026 | **Complete (100%)** |
| **Phase 2: Environment & Database Setup** | Repository initialization, React + Vite frontend, Express/Node.js backend, and MongoDB schema design | Aug 10 – Aug 16, 2026 | **Complete (100%)** |
| **Phase 3: Core Development** | Faculty and Admin dashboards, timetable data integration, Room & Activity schemas, and REST endpoints | Aug 17 – Aug 23, 2026 | **Complete (100%)** |
| **Phase 4: Integration & Conflict Detection** | State management, backend API connection, capacity validation engine, and collision detection | Aug 24 – Aug 30, 2026 | **Complete (100%)** |
| **Phase 5: Testing, Refinement & Prototype-I** | Conflict-resolution interface, admin approval logic, navigation polish, and repository sync | Aug 31 – Sep 06, 2026 | **Complete (100%)** |
| **Phase 6: Documentation & Evaluation** | MkDocs deployment, Student Portal integration, UML diagrams, prototype report, and MST deck | Sep 07 – Sep 13, 2026 | **Complete (100%)** |
| *Mid-Semester Examination Period* | *Academic evaluation break and mid-semester examinations* | *Sep 14 – Sep 28, 2026* | *Recess* |
| **Phase 7: Authentication & Redesign** | JWT authentication, bcrypt encryption, Admin Portal sidebar redesign, and 3D Euclidean distance model | Sep 29 – Oct 05, 2026 | **Complete (100%)** |
| **Phase 8: Dynamic Scheduling & Spatial Routing** | 60-day calendar picker, inspection modals, metrics overlays, 3D coordinates, and admin overrides | Oct 06 – Oct 12, 2026 | **Complete (100%)** |
| **Phase 9: Preemption & Notifications** | `/check-booking` & `/force-schedule` endpoints, Notification schema, batch rosters, and campus 3D coordinates | Oct 20 – Oct 26, 2026 | **Complete (100%)** |
| **Phase 10: Timetable Ingestion & Refinement** | University timetable ingestion via `seed.js`, AdminBooking/AdminRequests interfaces, and CSS consolidation | Oct 27 – Nov 02, 2026 | **Complete (100%)** |
| **Phase 11: Production Deployment & Hosting** | Render cloud deployment, MongoDB Atlas integration, Vite build optimization, and notification filters | Nov 03 – Nov 16, 2026 | **Complete (100%)** |
| **Phase 12: Final Deliverables & Verification** | Formal Final Project Report, slide deck, 3D Euclidean recommender fix, and full 20-case test execution | Nov 17 – Nov 30, 2026 | **Complete (100%)** |

---

## System Test Cases & Verification Suite

The system underwent rigorous end-to-end verification covering **15 critical test verification vectors** spanning user authentication, venue capacity constraints, conflict detection, 3D spatial recommendation, admin preemption, and real-time student notification dispatches:

<div class="grid cards" markdown>

-   :material-file-delimited: **Download Test Cases CSV**

    ---

    Standard comma-separated dataset containing all 15 formal verification scenarios, preconditions, execution steps, expected outcomes, and pass/fail statuses.

    [:octicons-arrow-right-24: Download Test_Cases.csv](Test_Cases.csv)

</div>

### Formal System Test Execution Matrix

| ID | Module | Scenario / Objective | Type | Preconditions | Test Steps | Expected Result | Status |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- | :-: |
| **1** | **Login** | Log in as Faculty and get redirected to the Faculty Booking page | `Positive` | Website is open at Login page. Account faculty1@test.edu exists in database. | 1. Open the website login page.<br>2. Enter email faculty1@test.edu.<br>3. Enter password 'password'.<br>4. Click the 'Sign In' button.<br>5. Check which page opens. | Login succeeds. User is recognized as Faculty and automatically redirected to the Faculty Booking page (/faculty). Top bar shows 'Faculty Booking' link. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **2** | **Room Booking** | Stop booking when batch strength is greater than room seats | `Negative` | Logged in as Faculty on /faculty. Lab L408 has only 40 seats. | 1. Open the Faculty Booking page.<br>2. Select room L408 from the dropdown.<br>3. Select batches totaling 85 students.<br>4. Pick date and time slot.<br>5. Click 'Check Availability'. | System blocks booking and shows error: 'Batch strength exceeds venue capacity (85 > 40)'. No booking request is created. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **3** | **Conflict Resolution** | Catch time slot collision and suggest nearest free rooms | `Boundary` | Room LT302 has a class on Tuesday 09:40 - 10:30. Nearby rooms LT303 and LP104 are vacant. | 1. Go to Faculty Booking page.<br>2. Try to book LT302 on Tuesday from 10:00 to 11:00.<br>3. Click 'Check Availability'.<br>4. Check the clash warning.<br>5. Look at the suggested alternative rooms. | System flags a time conflict. It suggests nearest empty rooms meeting capacity, with same-floor room LT303 (15m away) ranked as Best Match. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **4** | **Login** | Log in as Student and verify student timetable loads | `Positive` | Logged out at Login page. Account student1@test.edu exists. | 1. Go to Login page.<br>2. Type student1@test.edu and password.<br>3. Click 'Sign In'.<br>4. Verify redirection URL.<br>5. Check if daily class schedule appears. | Student logs in and is taken directly to Student Portal (/student). Their batch timetable is displayed on screen. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **5** | **Login** | Show error message when user enters wrong password | `Negative` | Account faculty1@test.edu exists. | 1. Open the Login page.<br>2. Enter faculty1@test.edu.<br>3. Enter wrong password 'wrongpass123'.<br>4. Click 'Sign In'.<br>5. Check error message. | Login fails. Red banner shows The password you've entered is incorrect. User stays on Login page. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **6** | **Login** | Show error message when entering an email that does not exist | `Negative` | Email ghostuser@test.edu is not registered in the system. | 1. Open the Login page.<br>2. Type unregistered email ghostuser@test.edu.<br>3. Type any password.<br>4. Click 'Sign In'.<br>5. Check screen for error. | Login is rejected. Red banner displays: The email address you entered isn't connected to an account. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **7** | **Authentication** | Log out and return safely to the Login page | `Positive` | User is currently logged in. | 1. Check that top navigation bar is visible.<br>2. Click the red 'Logout' button in top-right corner.<br>3. Verify stored login session is cleared.<br>4. Check that page redirects to Login screen. | User session is cleared. Top navigation bar disappears and user is taken back to the Login form. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **8** | **Security** | Block student from opening Admin pages by typing URL | `Negative` | Logged in as student1@test.edu. | 1. Log in as a student.<br>2. Type '/adminHomePage' into browser URL bar and hit Enter.<br>3. Check where the browser goes. | Access denied. Route guard prevents student from loading Admin Home and redirects back to /student. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **9** | **Room Booking** | Book an empty room when there is no schedule clash | `Positive` | Faculty logged in. Room LT303 is vacant on Friday 17:10 - 18:00. | 1. Open Faculty Booking page.<br>2. Select venue LT303 and Friday evening time slot.<br>3. Enter title 'Seminar on AI' and select batch 3c51.<br>4. Click 'Submit Booking Request'.<br>5. Check confirmation message. | Booking goes through successfully. Green confirmation appears and request is logged. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **10** | **Faculty History** | View all previous booking requests and their approval status | `Positive` | Faculty has submitted booking requests. | 1. Log in as Faculty.<br>2. Click 'View Booking History' or go to /faculty/history.<br>3. Check the list of bookings shown on screen. | Table shows all past and pending booking requests with Room, Date, Time, Title, and Status (Pending/Approved). | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **11** | **Conflict Resolution** | Do not suggest rooms that are already occupied by another class | `Boundary` | Clash happens in LT302. Room LP102 has enough seats but is busy with a class. Room LP104 is completely empty. | 1. Trigger clash in LT302.<br>2. Check the list of suggested alternative rooms.<br>3. Verify whether LP102 is shown. | Busy room LP102 is excluded. Only genuinely free room LP104 is suggested in the recommendation list. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **12** | **Admin Requests** | Admin moves a clashing class to a recommended empty room | `Positive` | Admin logged in on /admin/requests. Conflicting request is waiting in queue. | 1. Open Admin Requests at /admin/requests.<br>2. Find the clashing booking and click 'Resolve Conflict'.<br>3. Select 'Shift to LP104'.<br>4. Click 'Confirm Reallocation'. | Class is moved to LP104. Status changes to Resolved/Approved and timetable updates with no clash. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **13** | **Admin Booking** | Admin force-schedules an urgent exam by overriding an existing lecture | `Positive` | Admin logged in at /admin/booking. Hall LT302 has a normal lecture. | 1. Open Admin Booking (/admin/booking).<br>2. Select LT302 for the Placement Exam.<br>3. Conflict alert shows regular lecture exists.<br>4. Select 'Force Schedule / Priority Override' and confirm. | Placement Exam is booked in LT302. The regular lecture is displaced and queued for rescheduling. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **14** | **Notifications** | Send an alert to students when their lecture room is changed | `Positive` | Admin reallocates batch 3c51 class from LT302 to LP104. | 1. Admin reallocates batch 3c51 class to LP104.<br>2. Log in as student1@test.edu (batch 3c51).<br>3. Check the notification bell icon at the top of the portal.<br>4. Read the notification card. | Notification card appears saying the room moved to LP104. Unread badge shows 1. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |
| **15** | **Notifications** | Delete old notifications with the Clear All Outdated button | `Positive` | Student has read notifications from past dates. | 1. Open the Notifications panel on Student Portal.<br>2. Click 'Clear All Outdated' button.<br>3. Confirm the popup dialog.<br>4. Check the notification tray. | Old notifications are removed from the screen. Tray shows 'No outdated notifications'. | <span style="color: #2e7d32; font-weight: bold;">PASS</span> |

---

<p align="center">
  <b>Campus Resource Management</b> • Automated Venue Booking & Conflict Resolution • Academic Year 2026-27
</p>
