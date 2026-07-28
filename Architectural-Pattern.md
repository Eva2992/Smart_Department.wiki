<html><head></head><body><h1>Architectural Pattern</h1>
<p><strong>Project: Smart Department (JU CSE Department Academic Management System)</strong>
<strong>Selected Architectural Pattern: Model–View–Controller (MVC)</strong></p>
<h2>4.1 Description</h2>
<p>The Model–View–Controller (MVC) architectural pattern is used in <strong>SmartDepartment</strong> to organize the application into three interconnected components: Model, View, and Controller. This separation of concerns improves code organization, maintainability, and scalability by assigning a specific responsibility to each component — which is especially important here given the system's four distinct user roles (Student, CR, Teacher, Admin) and its heavy reliance on real-time conflict detection across rooms, teachers, and batches.</p>
<ul>
<li><strong>Model:</strong> Manages the application's data, business rules, and database interactions — including semester/routine data, room allocation, conflict detection logic, CT and result records, and audit logging.</li>
<li><strong>View:</strong> Represents the user interface, developed using <strong>React (v18+) with TypeScript</strong>, through which Students, CRs, Teachers, and Admins interact with the system via role-specific dashboards.</li>
<li><strong>Controller:</strong> Acts as the intermediary between the View and the Model. It authenticates and authorizes each request (JWT + RBAC), processes user input, invokes the appropriate business logic, and returns the required data to the View.</li>
</ul>
<p>Using MVC ensures that changes made to one component have minimal impact on the others — for example, adding a new dashboard widget in the View does not require changes to conflict-detection logic in the Model, and vice versa.</p>
<h2>4.2 MVC Architecture in SmartDepartment</h2>
<pre><code>
┌───────────────────────────────────────────────────────────────┐
│                          VIEW (Client)                        │
│     React (TypeScript) — Student / CR / Teacher / Admin UI    │
└───────────────────────────────┬───────────────────────────────┘
                                │ HTTPS / REST API (JSON)
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                     CONTROLLER (server)                       │
│  Express.js Controllers — JWT auth, RBAC, request validation, │
│  orchestrates conflict checks, formats responses              │
└───────────────────────────────┬───────────────────────────────┘
                                │ business logic calls
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                       MODEL (server)                          │
│  Prisma-backed Models — data rules, room/teacher/batch        │
│  conflict detection, promotion logic, audit logging           │
└───────────────────────────────┬───────────────────────────────┘
                                │ SQL via Prisma Client
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                     PostgreSQL Database                       │
└───────────────────────────────────────────────────────────────┘
</code></pre>
<h2>4.3 Usage / Application</h2>
<p>MVC is well suited to SmartDepartment because it separates the user interface from application logic and data management across a system with several distinct API surfaces (auth, routines, rooms, CTs, assignments, exams, resources, results, notifications). The frontend is built with <strong>React + TypeScript</strong>, serving as the View. The backend is built with <strong>Node.js + TypeScript and Express.js</strong>, where Controllers handle API requests and delegate to Models for business logic and <strong>PostgreSQL</strong> database operations via <strong>Prisma ORM</strong>. Communication between frontend and backend happens through RESTful, JSON-based APIs secured with <strong>JWT</strong> authentication and role-based access control, keeping responsibilities clearly separated.</p>
<h2>4.4 Project Structure</h2>
<pre><code>SmartDepartment/
├── client/                          # View
│   ├── src/
│   │   ├── pages/                   # Role-specific dashboards &amp; pages
│   │   ├── components/
│   │   ├── services/                 # API client wrappers
│   │   ├── context/                  # Auth/role context
│   │   ├── App.tsx
│   │   └── main.tsx
│
├── server/
│   ├── controllers/                 # Controllers
│   │   ├── AuthController.ts        # Register, login, verify, password reset
│   │   ├── UserController.ts        # Role management, student override
│   │   ├── SemesterController.ts    # Semester creation &amp; promotion
│   │   ├── RoutineController.ts     # Day-wise routine generation/view
│   │   ├── RoomController.ts        # Room allocation
│   │   ├── ClassController.ts       # Cancel / update / reassign classes
│   │   ├── HolidayController.ts     # Holiday &amp; off-day management
│   │   ├── CTController.ts          # CT scheduling &amp; marks
│   │   ├── AssignmentController.ts  # Assignment creation
│   │   ├── ExamController.ts        # Final exam routine
│   │   ├── ResourceController.ts    # Resource upload/download
│   │   ├── ResultController.ts      # Semester result upload/view
│   │   └── NotificationController.ts
│   │
│   ├── models/                      # Models (Prisma-backed)
│   │   ├── User.ts
│   │   ├── Batch.ts
│   │   ├── Semester.ts
│   │   ├── Course.ts
│   │   ├── ClassSchedule.ts
│   │   ├── Room.ts
│   │   ├── Holiday.ts
│   │   ├── ClassTest.ts
│   │   ├── Assignment.ts
│   │   ├── ExamRoutine.ts
│   │   ├── Resource.ts
│   │   ├── Result.ts
│   │   ├── Notification.ts
│   │   └── AuditLog.ts
│   │
│   ├── middlewares/
│   │   ├── authMiddleware.ts        # JWT verification
│   │   └── roleMiddleware.ts        # RBAC enforcement
│   │
│   ├── routes/
│   │   └── index.ts
│   │
│   ├── config/
│   │   └── database.ts
│   │
│   ├── prisma/
│   │   └── schema.prisma
│   │
│   └── app.ts
│
└── database/
    └── migrations/
</code></pre>

MVC Component | SmartDepartment Implementation
-- | --
Model | Prisma ORM models that encapsulate data rules and business logic (room/teacher/batch conflict detection, semester promotion, audit logging) and interact with the PostgreSQL database.
View | React (TypeScript) pages and components providing personalized dashboards for Students, CRs, Teachers, and Admins.
Controller | Express.js controllers that authenticate requests (JWT), enforce role-based access control, execute business logic, and communicate with models.


<p>For SmartDepartment, MVC provides a structured development approach where the React frontend (View) remains independent of the Express backend (Controllers and Models). Interface changes — such as redesigning the Admin's room allocation matrix — do not affect conflict-detection logic, while schema or database changes can be managed independently through Prisma migrations. This modularity simplifies maintenance, testing, and future feature growth (e.g., online payments are not in scope, but department-wide expansion is anticipated per NFR-24).</p>
<h2>4.5 Practical Example</h2>
<p><strong>Scenario: Teacher Reschedules a Class to a Different Day (FR-17)</strong></p>
<ol>
<li>The teacher opens the "My Classes" page (<strong>View</strong>) and selects a class, specifying a new date, time slot, and (optionally) a new room.</li>
<li>The request is received by <code>ClassController</code> (<strong>Controller</strong>), which verifies via JWT that the requester is the teacher assigned to that class (ownership check per R-02).</li>
<li>The controller forwards the request to the <code>ClassSchedule</code> <strong>Model</strong>.</li>
<li>The Model checks for <strong>room conflicts</strong>, <strong>teacher conflicts</strong>, and <strong>batch conflicts</strong> at the new date/time by querying related Room, User, and Batch data through Prisma (FR-14).</li>
<li>If no conflict exists, the Model updates the class record; if a conflict is found, it returns a descriptive conflict error instead.</li>
<li>The controller sends the result back to the View. On success, it also triggers <code>NotificationController</code> to notify affected students.</li>
<li>Students of the batch see the class marked <strong>"Rescheduled"</strong> on their dashboard, and the teacher sees the confirmation with the new room/time.</li>
</ol>
<h2>4.6 Advantages of Using MVC in SmartDepartment</h2>
<ul>
<li><strong>Separation of Concerns:</strong> User interface, business rules (e.g., conflict detection, promotion rules), and data management are kept independent.</li>
<li><strong>Maintainability:</strong> Changes to one component — such as adjusting the CT marks validation range — have minimal impact on the others.</li>
<li><strong>Reusability:</strong> The room/teacher/batch conflict-detection logic in the Model is reused across <code>RoutineController</code>, <code>ClassController</code>, <code>CTController</code>, and <code>ExamController</code>, rather than being duplicated per feature.</li>
<li><strong>Scalability:</strong> New features — such as future SSO integration or multi-department support (NFR-24) — can be added without restructuring the existing architecture.</li>
<li><strong>Testability:</strong> Controllers and models can be unit- and integration-tested independently of the UI, supporting the ≥80% coverage target for critical business logic (NFR-29).</li>
<li><strong>Security Consistency:</strong> Centralizing JWT verification and RBAC in Controller-layer middleware (<code>authMiddleware</code>, <code>roleMiddleware</code>) ensures access control is enforced uniformly across all API endpoints (NFR-07).</li>
<li><strong>Parallel Development:</strong> Frontend (React/TypeScript) and backend (Express/Prisma) developers can work simultaneously on different components.</li>
</ul></body></html>