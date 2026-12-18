# SkillMatch — Skill Gap Analysis, Learning Roadmap & Team Formation

A MERN-stack application that helps students compare their skills with project requirements, find missing skills, follow a curated learning roadmap, and form teams with complementary skills.

## Features
- Student registration and login (JWT authentication; bcrypt password hashing)
- Student profile with education, interests, and technical skills
- Create and browse projects with required skills
- Skill-match percentage and missing-skill analysis
- Curated learning roadmap with resource links and progress tracking
- Teammate recommendations based on skills missing from a project
- Send, accept, and reject team requests
- Input validation and centralized API error responses

## Tech stack
React + Vite, Node.js, Express, MongoDB + Mongoose, JWT, bcryptjs.

## Requirements
- Node.js 18+ (Node 20 LTS recommended)
- npm
- MongoDB Atlas account or local MongoDB

## Setup

### 1. Backend
```bash
cd server
cp .env.example .env
```
Edit `server/.env` and set `MONGODB_URI` and a long random `JWT_SECRET`.

```bash
npm install
npm run dev
```
Backend runs at `http://localhost:5000`.

### 2. Frontend
Open another terminal:
```bash
cd client
npm install
npm run dev
```
Open the Vite URL shown (usually `http://localhost:5173`).

Vite proxies `/api` requests to the backend.

## First use
1. Register two or more student accounts using different skills.
2. Sign in and create a project with required skills.
3. Open a project to view match percentage, missing skills and learning roadmap.
4. Use Find Teammates and send a request.
5. Sign in as the invited student and accept the request from Team Requests.

## API overview
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET /api/students` (authenticated)
- `PUT /api/students/me`
- `GET /api/projects`
- `POST /api/projects`
- `GET /api/projects/:id`
- `GET /api/projects/:id/match`
- `GET /api/projects/:id/recommendations`
- `GET /api/requests`
- `POST /api/requests`
- `PATCH /api/requests/:id`

All protected routes require `Authorization: Bearer <token>`.

## Important implementation notes
- Matching is calculated as matched required skills / total required skills × 100.
- Roadmap content is curated locally in `server/data/roadmaps.js`; it does not require a paid AI API.
- Team recommendations rank students by how many currently-uncovered project skills they have.
- This is an internship assignment prototype. It does not connect to real cloud infrastructure or verify student credentials.
- For a production deployment, add rate limiting, email verification, stronger authorization policies, pagination, automated tests, and HTTPS.

## Testing checklist
- Register with missing fields and invalid email (should return validation errors).
- Register a valid student; try registering the same email again.
- Login with correct and incorrect passwords.
- Create a project with required skills.
- Compare a profile with a project and verify the percentage.
- Send a team request; test duplicate requests and self-invites.
- Accept/reject a request using the receiving account.
- Refresh the browser and verify data persists in MongoDB.

## Code0 activity log (fill in with your actual usage)
Document 3–5 real development activities. Do not claim Code0 generated or checked work unless you actually used it.

| Task | How Code0 helped (describe what actually happened) | What I independently verified | Outcome |
|---|---|---|---|
| Registration API | [Fill in] | Required fields, duplicate email, password hashing | [Fill in] |
| Skill-match calculation | [Fill in] | Manually checked matched/required count | [Fill in] |
| Learning roadmap | [Fill in] | Checked skill-to-resource mapping and links | [Fill in] |
| Team recommendation | [Fill in] | Tested complementary skills and exclusions | [Fill in] |
| Error handling | [Fill in] | Tested invalid IDs and missing fields | [Fill in] |

## Suggested GitHub screenshots
1. Student dashboard
2. Project details and skill-match analysis
3. Learning roadmap
4. Team recommendations
5. Team requests

## Submission
Push the complete project to a **public GitHub repository** and include this README, screenshots, and the completed Code0 activity log.
