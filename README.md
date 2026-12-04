# IELTS Learning Platform

A full learning-management system for an IELTS training centre. It covers the daily work of the centre: reception, groups, attendance, payments, exams and analytics in one place.

> This repository is a showcase. The source code is private because the system was built for a real training centre. I'm happy to walk through the code on a call or share relevant parts on request.

![Dashboard](screenshots/ielts_1_dashboard.jpg)

## What it does

- **Reception and enrolment.** New students go through a reception form, are placed in a group, and the group starts once it has enough people.
- **Groups and schedule.** Branches, rooms, group capacity and schedule-conflict checks, transfers between groups, and an archive.
- **Attendance.** Manual marking plus QR-code check-in, with attendance analytics per group and student.
- **Payments.** Monthly payments, debts and reports.
- **IELTS mock exams.** Listening, Reading and Writing exams taken online, with results history.
- **AI writing feedback.** Writing answers are checked with Google Gemini and get band-style feedback.
- **Homework, vocabulary, quizzes and a calendar** for students.
- **Chat.** Group rooms and direct messages between teachers and students.
- **Roles.** Admin, reception, teacher, student and parent, each with their own pages.
- **Audit log and bulk operations** for admins.

| Groups | Students |
|---|---|
| ![Groups](screenshots/ielts_2_groups.jpg) | ![Students](screenshots/ielts_3_students.jpg) |

| Payments | Analytics |
|---|---|
| ![Payments](screenshots/ielts_4_payments.jpg) | ![Analytics](screenshots/ielts_5_analytics.jpg) |

## Tech stack

**Backend:** Java 17, Spring Boot 3.5, Spring Security with JWT, Spring Data JPA, PostgreSQL, Flyway, Redis, Google Gemini API

**Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Recharts

**Infrastructure:** Docker Compose, Nginx, Caddy (HTTPS), deployed on a Linux VPS

## Numbers

- 40+ REST controllers
- 45 JPA entities
- Integration tests for capacity, schedule conflicts, group start, transfers and archiving

*Screenshots use demo data. Names are not real people.*
