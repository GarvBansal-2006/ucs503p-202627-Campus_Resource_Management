# Weekly Progress Journal — Garv Bansal (Roll No: 1024030988)

**Project Name:** Campus Resource Management  
**Role:** Project Lead, Backend Architect, & Git Coordinator

### Week 1 (Aug 3 - Aug 9): Project Inception & Architecture

* Formed the team for the UCS503 Software Engineering project.
* Brainstormed and finalized the Campus Resource Management project to solve university venue collision issues.
* Researched the backend MERN stack (Node.js, Express, MongoDB) to plan the core scheduling logic, RESTful APIs, and database relationships.

### Week 2 (Aug 10 - Aug 16): Git Setup & Database Configuration

* Initialized the GitHub repository (ucs503p-202627-Campus_Resource_Management) and established local development environments.
* Configured the Express.js server and established the connection to the MongoDB database using Mongoose.
* Verified backend connectivity and drafted the initial server routing structure.

### Week 3 (Aug 17 - Aug 23): Schema Design & Pitch Presentation

* Defined the database architecture and created Mongoose schemas for the `Room` and `Activity` models to track capacities and time slots.
* Contributed to the project pitch presentation outlining our collision-detection MVP and system workflow.
* Configured the MkDocs environment and set up the GitHub Actions pipeline to compile the documentation site to the gh-pages branch.

### Week 4 (Aug 24 - Aug 30): REST API & Capacity Engine

* Built the initial REST API architecture and implemented the `/check` availability route.
* Engineered the capacity checker logic to verify if a requested venue can physically accommodate the submitted student batch size.
* Managed remote repository operations, including strict `.gitignore` configurations for `node_modules` and `.env` files.

### Week 5 (Aug 31 - Sep 6): Collision Algorithm & Deployment Alignment

* Developed the core Collision Detection algorithm using complex MongoDB operators (`$and`, `$or`, `$lt`, `$gt`) to prevent double-booking.
* Finalized the admin approval routes (`/api/approve/:id`) and formatted robust JSON conflict responses (404s, 409s) for the frontend.
* Diagnosed and fixed repository conflicts.

### Week 6 (Sep 7 - Sep 13): Documentation Deployment & Student Portal

* Finalized the project documentation homepage and fully configured MkDocs for automated deployment to GitHub Pages.
* Developed the backend integration for the Student Portal, allowing students to seamlessly retrieve and view their dynamic timetables.
* Refactored the core GitHub repository to cleanly organize architectural deliverables, prototype reports, and team journals.

### Week 9 (Sep 29 - Oct 5): Backend Integration & Security Planning

* Planned and implemented the role-based authentication and authorization system using JWT and bcrypt.
* Linked the backend APIs to the newly redesigned Admin Portal and Login page for real-time data fetching and approval workflows.
* Designed the coordinate-based distance algorithm to generate physical venue recommendations for scheduling conflicts.

### Week 10 (Oct 6 - Oct 12): Spatial Routing & Administrative Overrides

* Engineered 3D spatial coordinate calculations for campus buildings, incorporating inter-floor elevation offsets into the venue proximity recommendation engine.
* Developed administrative override and resolution endpoints (`/activity/:id/modify` and `/resolve-conflict`) to support dynamic shifting or cancellation of booked venues with automated notification dispatches.
* Built automated database aggregation routines to merge continuous time blocks and cluster multi-batch lecture allocations across campus rooms.

### Week 11 (Oct 20 - Oct 26): Scheduling Preemption Engine & Notification Subsystem

* Developed `/check-booking` and `/force-schedule` endpoints for admin overrides and conflict checks.
* Created the `Notification` schema and batch roster APIs (`/students-by-batches`) for real-time alerts.
* Added 3D spatial coordinates across LT, LP, and CSED blocks for proximity calculations.

### Week 12 (Oct 27 - Nov 2): Academic Timetable Ingestion & Repository Hygiene

* Updated `seed.js` to populate complete university timetable schedules, batch data, and campus venues.
* Cleaned up the codebase by removing legacy files (`Makefile`, C++ code) and stripping unused comments.
* Fixed MkDocs journal navigation links and verified automated GitHub Pages deployments.

### Week 13 (Nov 3 - Nov 16): Cloud Production Deployment & Notification Lifecycle

* Configured single-service production deployment pipeline on Render (`https://campus-resource-management-aecw.onrender.com`) integrated with MongoDB Atlas.
* Resolved Express route handling, Vite production asset serving, and React Router root basename routing.
* Added lifecycle filters to automatically turn off outdated notifications on the Student Portal, including purge endpoints.

### Week 14 (Nov 17 - Nov 23): Modernizing Outdated Architectural Diagrams & Cloud Infrastructure

* Overhauled and updated outdated architectural deliverables (Data Flow Diagram, Entity-Relationship Diagram, and System Deployment Model) to accurately represent real-time conflict detection and cloud infrastructure.
* Re-architected the `docs/diagrams/` repository structure for clean separation of design models and MkDocs deliverable tracking.
* Verified live database synchronization, automated wake-up routines, and environment variables on the Render production service.
* Re-seeded the MongoDB Atlas cluster with standardized test accounts and full semester timetable allocations.

### Week 15 (Nov 24 - Nov 30): Final Project Report, Presentation Deck & Collision Engine Fix

* Co-authored and compiled the comprehensive formal Final Project Report detailing software requirements, 3D Euclidean recommender mathematics, and system verification results.
* Designed and assembled the Final Evaluation Presentation slide deck summarizing the end-to-end system design, architectural diagrams, and live cloud demonstration.
* Diagnosed and fixed the venue conflict detection logic in `availabilityRoutes.js`, ensuring the 3D spatial recommender consistently suggests unoccupied venues during room collisions.
* Conducted rigorous end-to-end execution of all 20 formal system test cases covering role-based authentication, capacity validations, and batch schedule guards.
* Automated the MkDocs GitHub Actions deployment pipeline (`.github/workflows/mkdocs.yml`), introducing self-healing directory and symlink setup to ensure robust, fault-tolerant GitHub Pages builds.

