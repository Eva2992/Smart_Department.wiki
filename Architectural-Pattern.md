# Architectural Pattern — Smart Department
 
**Pattern used:** Model–View–Controller (MVC)
 
## 1. Why MVC
 
Smart Department has four user roles (Student, CR, Teacher, Admin) and relies heavily on real-time conflict detection for rooms, teachers, and batches. MVC keeps these concerns separate:
 
- **Model** — data, business rules, database logic (routines, room allocation, conflict detection, CT/result records, audit logs)
- **View** — the UI, built in React + TypeScript, with role-specific dashboards
- **Controller** — the middle layer: authenticates requests (JWT), handles input, calls the Model, returns data to the View
This means, for example, a UI change to the Admin dashboard won't touch the conflict-detection logic, and vice versa.
### (vs. Other Patterns)

| Pattern | Why Not Chosen |
|----------|----------------|
| **MVVM** | Built for data-binding-heavy desktop/mobile UIs; adds unnecessary complexity for a REST-based web application. |
| **Microservices** | Overkill for a single-department system with a small development team. MVC already provides modular separation without the operational and deployment overhead. |
| **Layered (N-tier) Only** | Separates application layers but does not clearly distinguish request handling from UI rendering like MVC's Controller. |

### Why MVC Fits Smart Department

- **Reusable Business Logic:** Conflict-detection logic (room, teacher, and batch scheduling) is shared across multiple modules (Routine, Class, CT, and Exam). MVC keeps this logic in a single **Model** layer, preventing code duplication.
- **Parallel Development:** The separation between **React (View)** and **Express (Controller)** enables frontend and backend developers to work independently.
- **Technology Compatibility:** MVC aligns naturally with the existing technology stack (**React + Express + Prisma**) without requiring additional infrastructure or architectural complexity.
- **Scalability:** Simple and maintainable for a single-team academic project while allowing future expansion (such as supporting multiple departments) without requiring a complete architectural redesign.

## 2. MVC Architecture
 
```
┌───────────────────────────────────────────────────────────────┐
│                          VIEW (Client)                        │
│     React (TypeScript) — Student / CR / Teacher / Admin UI    │
└───────────────────────────────┬───────────────────────────────┘
                                │ HTTPS / REST API (JSON)
                                ▼
┌───────────────────────────────────────────────────────────────┐
│                     CONTROLLER (server)                       │
│  Express.js Controllers — JWT auth, request validation, │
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
```

## 3. Project Structure
 
```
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
│   │   └── roleMiddleware.ts 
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
```

## 4. Component Mapping
 
| MVC Part | Role in Smart Department |
|---|---|
| Model | Prisma models handling data rules and business logic (conflict detection, promotion, audit logging) |
| View | React + TypeScript dashboards for Students, CRs, Teachers, Admins |
| Controller | Express controllers doing JWT auth, and request handling |
 
## 5. Example: Rescheduling a Class
 
1. Teacher picks a class and a new date/time/room (**View**).
2. `ClassController` checks the teacher owns that class (**Controller**).
3. Controller passes the request to the `ClassSchedule` **Model**.
4. Model checks for room, teacher, and batch conflicts.
5. No conflict → class updates, and `NotificationController` alerts affected students.
6. Conflict found → a descriptive error is returned instead.
## 6. Benefits
 
- **Separation of concerns** — UI, business rules, and data stay independent
- **Reusable conflict logic** — shared across Routine, Class, CT, and Exam controllers instead of duplicated
- **Easier testing** — Controllers/Models can be tested without the UI (supports the 80% coverage target)
- **Consistent security** — JWT enforced centrally in middleware
- **Room to grow** — future features (e.g., multi-department support) fit in without restructuring
- **Parallel work** — frontend and backend teams can build independently