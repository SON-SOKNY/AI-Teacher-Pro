# AI Teacher Pro

Khmer-first web application starter for high-school physics teachers and school administrators.

## Included
- Role-aware dashboard (Teacher / School Admin)
- Student and class management
- Lesson planning workspace
- Exam/question bank workspace
- Gradebook with weighted score calculation
- School administration document register
- Presentation/video production planning
- CSV export for students and grades
- Local demo persistence using browser localStorage

## Run locally
Requirements: Node.js 20+

```bash
npm install
npm run dev
```
Open http://localhost:5173

## Important
This is a working front-end MVP/demo. Data is stored in the current browser only. It is not yet a secure multi-user production deployment and does not provide cloud sync, server-side authentication, backups, or AI API integration.

## Production upgrade
1. Create a Supabase project.
2. Add authentication and database tables for schools, profiles, classes, students, lessons, assessments, grades, and documents.
3. Enforce Row Level Security so teachers see only permitted classes and administrators see their school.
4. Add server-side AI endpoints and configure provider keys as server secrets (never in browser code).
5. Deploy to a managed host and configure backups, audit logs, and privacy notices.
