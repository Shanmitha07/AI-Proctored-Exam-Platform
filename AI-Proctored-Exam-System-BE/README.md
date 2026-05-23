# AI Proctored Exam Backend

Express API for the AI Proctored Exam Platform. It handles authentication, exam management, student attempts, proctoring logs, snapshots, analytics, AI question generation, and coding question execution.

## Tech Stack

- Node.js and Express
- MongoDB with Mongoose models
- Prisma schema for MongoDB data modeling
- JWT authentication
- bcryptjs password hashing
- Google Gemini and OpenAI SDK integrations
- TensorFlow face detection utilities
- Local Python and Piston API code execution support

## Folder Structure

```text
AI-Proctored-Exam-System-BE/
|-- config/        # Database connection
|-- controllers/   # Route business logic
|-- middleware/    # Auth, role checks, uploads
|-- models/        # Mongoose models
|-- prisma/        # Prisma MongoDB schema
|-- Procotring/    # Face detection helper
|-- routes/        # Auth, student, and faculty routes
|-- utils/         # Code runner utilities
`-- server.js      # Express entry point
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- MongoDB Atlas or a local MongoDB database
- Optional: OpenAI API key, Gemini API key, and Piston API access
- Optional: Python installed locally when using local or hybrid code runner mode

### Installation

```bash
npm install
copy .env.example .env
npm run dev
```

The API runs on `http://localhost:5000` by default.

## Environment Variables

Create a `.env` file from `.env.example`:

```env
PORT=5000
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/ai_exam_db
JWT_SECRET=replace_with_a_long_random_secret
OPENAI_API_KEY=replace_with_openai_key
GEMINI_API_KEY=replace_with_gemini_key
ALLOWED_ORIGINS=http://localhost:5173
CODE_RUNNER_MODE=hybrid
PISTON_EXECUTE_URL=https://emkc.org/api/v2/piston/execute
CODE_RUN_TIMEOUT_MS=8000
CODE_RUN_THROTTLE_MS=2000
CODE_RUN_CACHE_TTL_MS=120000
```

## API Overview

Base URL:

```text
http://localhost:5000/api
```

### Auth Routes

- `POST /auth/login`
- `POST /auth/register`
- `POST /auth/register/student`
- `POST /auth/register/faculty`

### Student Routes

- `GET /student/dashboard`
- `GET /student/exams/live`
- `GET /student/results`
- `GET /student/analysis`
- `GET /student/profile`
- `PATCH /student/profile`
- `GET /student/exams/:examId`
- `POST /student/exams/:examId/start`
- `POST /student/exams/:examId/submit`
- `POST /student/exams/:examId/final-submit`
- `POST /student/exams/:examId/violation`
- `POST /student/exams/:examId/ai-violation`
- `POST /student/exams/:examId/snapshot`
- `POST /student/exams/:examId/coding/:questionId/run`
- `POST /student/exams/:examId/coding/:questionId/submit`

### Faculty Routes

- `GET /faculty/dashboard`
- `POST /faculty/exams`
- `GET /faculty/exams`
- `GET /faculty/exams/live`
- `GET /faculty/exams/completed`
- `PATCH /faculty/exams/:examId/end`
- `PUT /faculty/exams/:examId/publish`
- `PATCH /faculty/exams/:examId/publish`
- `POST /faculty/exams/:examId/questions/manual`
- `POST /faculty/exams/:examId/questions/ai-generate`
- `POST /faculty/exams/:examId/questions/ai-save`
- `PATCH /faculty/exams/:examId/questions/update`
- `GET /faculty/exams/:examId/questions/download`
- `GET /faculty/exams/:examId/attempts`
- `GET /faculty/exams/:examId/attempts/download`
- `GET /faculty/exams/:examId/attempts/:attemptId/snapshots`
- `GET /faculty/flagged`
- `GET /faculty/student-analysis`
- `GET /faculty/students`
- `POST /faculty/coding-question`
- `POST /faculty/coding-questions`
- `POST /faculty/exams/:examId/add-coding-question`
- `POST /faculty/exams/:examId/coding-questions`

## Code Runner Modes

`CODE_RUNNER_MODE` controls how coding answers are executed:

- `local`: runs Python locally only.
- `piston`: sends supported languages to the configured Piston endpoint.
- `hybrid`: runs Python locally and uses Piston for other supported languages.

Supported language mappings currently include Python, Java, and C++.

## Development Notes

- Protected routes expect an `Authorization: Bearer <token>` header.
- Faculty-only and student-only areas are enforced with role middleware.
- Keep `.env` out of Git and rotate any exposed API keys immediately.
- Production code execution should run inside a hardened sandbox, not directly on an application server.
