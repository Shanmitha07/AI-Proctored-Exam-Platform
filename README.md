# AI Proctored Exam Platform

A full-stack exam platform for conducting MCQ and coding assessments with AI-assisted question generation, role-based dashboards, live exam monitoring, proctoring event capture, student analytics, and faculty review workflows.

## Project Structure

```text
AI-Proctored-Exam-Platform/
|-- Frontend/                    # React + Vite client
`-- AI-Proctored-Exam-System-BE/  # Express + MongoDB API
```

## Features

- Student and faculty authentication with JWT-based protected routes.
- Faculty dashboard for creating, publishing, ending, and reviewing exams.
- MCQ exams with manual and AI-generated questions.
- Coding exams with sample and hidden test-case evaluation.
- Student dashboard for live exams, previous results, self-analysis, and profile management.
- Browser-based proctoring signals for no face, multiple faces, phone detection, and multiple persons.
- Proctoring violation logs and captured snapshots for faculty review.
- CSV and question download endpoints for exam reporting.
- Configurable code runner mode using local Python execution, Piston, or hybrid mode.

## Tech Stack

**Frontend**

- React 19
- Vite
- React Router
- Axios
- TensorFlow.js, face detection, and COCO-SSD
- Monaco Editor
- Recharts

**Backend**

- Node.js
- Express
- MongoDB with Mongoose
- Prisma schema for MongoDB data modeling
- JWT authentication
- bcryptjs
- Google Gemini and OpenAI SDK integrations
- Piston API support for remote code execution

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/Shanmitha07/AI-Proctored-Exam-Platform.git
cd AI-Proctored-Exam-Platform
```

### 2. Configure the backend

```bash
cd AI-Proctored-Exam-System-BE
npm install
copy .env.example .env
npm run dev
```

Update `.env` with your MongoDB URI, JWT secret, AI API keys, frontend origin, and code runner settings.

### 3. Configure the frontend

Open a second terminal:

```bash
cd Frontend
npm install
copy .env.example .env
npm run dev
```

The frontend expects the API at `VITE_API_BASE_URL`, which defaults to `http://localhost:5000/api`.

## Environment Variables

Backend variables are documented in [AI-Proctored-Exam-System-BE/.env.example](AI-Proctored-Exam-System-BE/.env.example).

Frontend variables are documented in [Frontend/.env.example](Frontend/.env.example).

## Common Scripts

### Backend

```bash
npm run dev    # Start Express with nodemon
npm start      # Start Express with Node
```

### Frontend

```bash
npm run dev      # Start Vite development server
npm run build    # Build production assets
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

## Documentation

- Backend details: [AI-Proctored-Exam-System-BE/README.md](AI-Proctored-Exam-System-BE/README.md)
- Frontend details: [Frontend/README.md](Frontend/README.md)

## Security Notes

- Never commit real `.env` files or API keys.
- Use a strong `JWT_SECRET` in production.
- Restrict `ALLOWED_ORIGINS` to trusted frontend URLs.
- Treat browser proctoring as an assistive signal and keep a human review workflow for high-stakes decisions.
- Run submitted code only in a sandboxed environment for production deployments.

## License

This project is currently marked as ISC in the backend package metadata.
