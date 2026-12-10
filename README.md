# LearnWeave

A starter application for a coding education platform combining structured learning, coding practice, DSA roadmaps and community features.

## Included in this starter

- Responsive application shell and navigation
- Student dashboard
- Course catalog and sample lesson page
- Coding problem library
- Problem detail and editor UI
- DSA roadmap
- Contest, projects, community and progress pages
- Admin dashboard foundation
- PostgreSQL Prisma schema
- Environment variable template

## Requirements

- Node.js 20.9+
- npm
- PostgreSQL 15+ (for database features)

## Run locally

1. Extract the project.
2. Open a terminal in the project directory.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env` and configure your database URL and secrets.
5. Generate Prisma client:

   ```bash
   npx prisma generate
   ```

6. Create the database schema:

   ```bash
   npx prisma migrate dev --name init
   ```

7. Start the development server:

   ```bash
   npm run dev
   ```

8. Open http://localhost:3000

## Important implementation status

This is a runnable frontend and backend foundation, not a production-ready full platform.

- Authentication UI and Auth.js provider configuration still need to be implemented.
- Database schema is provided; seed data and CRUD APIs need to be added.
- The editor is a basic textarea in this starter. Replace it with Monaco Editor for the full IDE experience.
- Run/Submit currently shows a setup message. It does not execute arbitrary code.
- Connect Judge0 through a server-side API route. Never call an execution provider with secret credentials from the browser.
- Add authorization and role checks to every admin and instructor endpoint.
- Add rate limiting, input validation, audit logging, monitoring and secure sandbox configuration before production.
- Add tests, accessibility review and deployment configuration before launch.

## Suggested next milestones

1. Auth.js login, registration and role-based access.
2. Prisma seed script and course/problem CRUD APIs.
3. Monaco Editor and secure Judge0 integration.
4. Lesson progress, submissions and XP persistence.
5. Instructor/admin content management.
6. Contests, discussions, billing and organization portal.

## Project structure

```text
src/
  app/
    learn/
    practice/
    dsa/
    contests/
    projects/
    community/
    progress/
    admin/
  components/
  lib/
prisma/
  schema.prisma
```

## Branding

Product name: LearnWeave  
Tagline: Learn. Practice. Master.
