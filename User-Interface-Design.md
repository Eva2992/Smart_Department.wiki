# User Interface Design

The following figures illustrate the major user interface screens of the Smart CSE Department Management System.

---

## 1. Login / Registration Page

![Login / Registration](https://raw.githubusercontent.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/main/resources2/UI_Design_pages/Login_Reg_Page.png)

**Figure 1.** Login and Registration Interface.

---

## 2. Student Dashboard

![Student Dashboard](https://raw.githubusercontent.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/main/resources2/UI_Design_pages/Student_dashboard.png)

**Figure 2.** Student Dashboard Interface.

---

## 3. Teacher Dashboard

![Teacher Dashboard](https://raw.githubusercontent.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/main/resources2/UI_Design_pages/Teacher_Dashboard.png)

**Figure 3.** Teacher Dashboard Interface.

---

## 4. Admin Dashboard

![Admin Dashboard](https://raw.githubusercontent.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/main/resources2/UI_Design_pages/Admin_DashBoard.png)

**Figure 4.** Admin Dashboard Interface.


### 5. Class Update & Reschedule Management
This interface allows teachers to manage their scheduled routines, cancel classes, or request quick reschedules.
![Class Update Schedule UI](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/class%20Update%20schedule%20UI.png)

---

### 6. CT & Lab Test Scheduling
A dedicated view for scheduling Class Tests and Lab Tests with built-in conflict detection for room and teacher availability.
![CT & Lab Scheduling UI](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/ct-lab-scheduling%20UI%20.png)

---

### 7. Final Exam Routine Management
An administrative panel providing a weekly occupancy matrix of examination halls alongside granular controls for assigning invigilators and dates.
![Final Exam Routine Management UI](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/final-exam-routine-management%20UI.png)

---

### 8. Holiday & Off-Day Management
An admin-facing calendar view to globally declare university holidays and automatically calculate impacted class sessions.
![Holiday & Off-Day Management UI](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/holiday-offday-management%20UI.png)

---

### 9. Semester Results Generation
A clean student-facing dashboard that illustrates cumulative GPA metrics, credit summaries, and semester course-wise mark breakups.
![Result Generation UI](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/Result%20Generation%20UI.png)

### 10. Batch & Semester Management
An admin-facing control panel displaying the full lifecycle of every
batch — from creation through active semesters to graduation and
archiving. The interface features a summary statistics row showing
total batches, active semesters, enrolled students, and pending
promotions, alongside a full batch table with per-row promote actions.
A semester lifecycle timeline on the right visually tracks each batch's
progression from Semester 1 through to its final semester, with a
create-new-semester form allowing the admin to set program, semester
number, batch, and start/end dates before activation.

![Batch & Semester Management UI](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/batch%20and%20semester%20management.png)

**Figure 10.** Batch and Semester Management Interface.

---

### 11. Master Routine Upload
A multi-step admin interface for building the official weekly class
routine for an active semester. The page supports three input methods
— CSV bulk upload via drag-and-drop, a manual entry form, and a visual
grid editor — with automatic conflict detection running on every entry
before it is saved. A conflict report panel on the right identifies
room, teacher, and batch clashes at the row level with downloadable
error reports, while a live room availability panel shows which rooms
are free or booked for the selected day. Accepted and rejected entry
counts are shown in a stats row at the top.

![Master Routine Upload UI 1](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/master%20routine%20upload%201.png)
![Master Routine Upload UI 2] (https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/master%20routine%20upload%202.png)


**Figure 11.** Master Routine Upload Interface.

---

### 12. Class Routine View
A weekly calendar grid showing the complete class schedule for a
selected batch and semester, with all five working days (Sunday through
Thursday) displayed across configurable time slots. Each slot is
colour-coded by status — blue for regular classes, orange-red for CT
sessions, amber for rescheduled classes, gray strikethrough for
cancellations, and warm amber for declared holidays. A today's
schedule panel below the grid lists all classes for the current day
with their status badges, while a recent updates feed shows the latest
amendments including cancellations, reschedules, and CT notifications.

![Class Routine View UI 1](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/class%20routine%20view%201.png)
![Class Routine View UI 2](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/class%20routine%20view%202.png)

**Figure 12.** Class Routine View Interface.

---

### 13. CR Add Daily Class
A CR-exclusive interface for adding individual classes to the batch
daily schedule, with the batch and semester fields pre-filled and
locked to prevent cross-batch edits. The room selection grid displays
all department rooms with real-time availability — green for free,
red for booked with the occupying batch shown, and crimson-bordered
for the selected room. Conflict detection runs automatically before
saving, checking room, teacher, and batch simultaneously and displaying
a pass or failure result with a preview of the exact entry to be
created. On confirmation, the selected room is locked for that slot
and all students of the batch are notified instantly.

![CR Add Daily Class UI 1](https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/cr%20add%20daily%20routine%201.png)
![CR Add Daily Class UI 2] (https://github.com/Eva2992/JU-CSE-Smart-Schedular-and-Routine-Management/blob/main/resources2/UI_Design_pages/cr%20add%20daily%20routine%202.png)

**Figure 13.** CR Add Daily Class Interface.

