# Weekly Progress Journal - Arhana Mor (Roll No: 1024030773)

**Project Name:** Campus Resource Management  
**Role:** Frontend Architect & UI/UX Lead

### Week 1 (Aug 3 - Aug 9): UI/UX Ideation & Flow Planning

* Collaborated on defining the project problem statement and defining the MVP scope for the UCS503 project.
* Researched UI/UX requirements and designed the workflow for three distinct interfaces: Faculty, Admins, and Students.
* Planned the frontend component tree and state management strategy using React.

### Week 2 (Aug 10 - Aug 16): Frontend Environment & Prototyping

* Set up the frontend development environment using React, Vite, and npm.
* Organized the `src` folder structure and installed essential routing dependencies like `react-router-dom`.
* Drafted wireframes and component layouts for the booking forms and dashboard views.

### Week 3 (Aug 17 - Aug 23): Core Interface Development

* Developed the Faculty Dashboard component for inputting venue requirements, times, and capacities.
* Built the Admin Dashboard layout for scheduling and reviewing pending venue requests.
* Integrated the 3C54 batch schedule data to dynamically display the daily academic timetable on the Student Dashboard.

### Week 4 (Aug 24 - Aug 30): State Management & API Integration

* Implemented React state management (`useState`, `useEffect`) across the core dashboard components.
* Utilized the `fetch` API to connect the Faculty form to the Node.js backend, enabling real-time booking requests.
* Started development on the dynamic Conflict Resolution UI to parse backend validation data.

### Week 5 (Aug 31 - Sep 6): Conflict Resolution UI & Final Refinements

* Completed the Conflict Resolution page to conditionally render success states, capacity errors, and occupied-venue warnings based on API payloads.
* Refined the global navigation bar and finalized application styling for a professional, cohesive look.
* Conducted local frontend testing and prototype evaluation to ensure seamless routing and accurate data rendering before final commit.

### Week 6 (Sep 7 - Sep 13): Architectural Design & Prototype Documentation

* Designed comprehensive UML architecture diagrams, including the Entity-Relationship Diagram (ERD), Data Flow Diagram (DFD), and Use Case specifications.
* Drafted the formal Prototype Evaluation Report detailing the MVP system workflows and interactive logic.
* Created the Evaluation Presentation Deck, summarizing the technical stack, conflict resolution algorithms, and software engineering methodologies for the MST prototype review.

### Week 9 (Sep 29 - Oct 5): Interface Redesign & Authentication UI

* Redesigned the Admin Portal with a new cohesive layout, dynamic sidebar navigation, and integrated statistics widgets.
* Designed and implemented the frontend Login page for the new authentication system.
* Consolidated the application appearance to match the new UI/UX requirements.
  
### Week 10 (Oct 6 - Oct 12): Dynamic Schedule Controls & Interactive Overlays

* Implemented a rolling 60-day horizontal calendar picker with auto-centering click navigation for the Admin Schedule viewer.
* Designed detailed event inspection modals displaying venue details, attending student rosters, and real-time available alternate rooms.
* Added interactive modal overlays to the Admin Dashboard metric widgets to inspect current-day class schedules and venue capacity distributions.

### Week 11 (Oct 20 - Oct 26): UML Modeling & Venue Booking Integration

* Created UML Class and Sequence diagrams detailing system architecture and conflict detection flows.
* Enabled auto-redirection from alternative venue suggestions directly to the booking form with pre-filled details.
* Organized campus venues by block (LT Block, LP Block, and CSED L-Block) in selection dropdowns.

### Week 12 (Oct 27 - Nov 2): Administrative Request Portals & Style Refactoring

* Built `AdminBooking` and `AdminRequests` interfaces for direct scheduling, conflict checks, and request approvals.
* Added `FacultyHistory` and `Notifications` components with real-time status badges and alerts.
* Consolidated application styling into `index.css` and removed redundant CSS files.

### Week 13 (Nov 3 - Nov 16): Production Testing & Student Portal Enhancements

* Verified production UI workflows and client bundle routing on the live Render deployment (`https://campus-resource-management-aecw.onrender.com`).
* Enhanced Student Portal notification view to hide outdated announcements by default with toggleable archive view.
* Implemented quick-dismiss action buttons on notification cards and audited UI responsiveness.

### Week 14 (Nov 17 - Nov 23): Updating Outdated Diagrams & Admin Portal Refactoring

* Replaced and updated outdated architectural diagrams (UML Class Diagram, Sequence Diagram, Collaboration Diagram, and Deployment Diagram) to align with our full-stack MERN implementation and 3D proximity coordinates.
* Reorganized all UML deliverables into the dedicated `docs/diagrams/` repository directory and synchronized the documentation homepage layout.
* Refactored the Admin Portal sidebar navigation in `AdminLayout.jsx` by removing obsolete placeholder menus (*Exam Scheduling* and *Settings*) to focus purely on active resource management.
* Polished the Venue Collision and Alternative Recommendation modal overlays to clearly display 3D proximity tags (e.g. `35m away`, `44m away`) and venue capacity thresholds.

### Week 15 (Nov 24 - Nov 30): Final Report, Final Presentation Deck & Full-Suite Verification

* Authored and compiled the formal Final Project Report detailing frontend architecture, component design patterns, and conflict resolution interfaces.
* Created the Final Evaluation Presentation slide deck summarizing UI/UX evolution, test results, and live cloud deployment demonstration.
* Performed end-to-end user manual verification across all 20 system test vectors in the browser, validating responsive layouts, conflict notifications, and schedule grid rendering across Faculty, Admin, and Student portals.
* Verified reactive status indicators, error alert banners, and seamless one-click alternative venue redirection.

