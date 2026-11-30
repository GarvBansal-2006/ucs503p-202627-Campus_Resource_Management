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
| **Project Gantt Chart** | Automated project schedule and tracking timeline | [View Gantt Chart PDF](gantChart.pdf) |

---

<p align="center">
  <b>Campus Resource Management</b> • Automated Venue Booking & Conflict Resolution • Academic Year 2026-27
</p>
