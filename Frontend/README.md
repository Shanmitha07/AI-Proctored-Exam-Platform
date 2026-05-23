# AI Proctored Exam Frontend

React + Vite frontend for the AI Proctored Exam Platform. It provides student and faculty dashboards, live exam views, coding exam screens, proctoring event detection, exam result views, and analytics pages.

## Tech Stack

- React 19
- Vite
- React Router
- Axios
- TensorFlow.js
- TensorFlow face detection
- COCO-SSD object detection
- Monaco Editor
- Recharts

## Folder Structure

```text
Frontend/
|-- public/          # Static assets
|-- src/
|   |-- ai/          # AI proctoring helpers
|   |-- api/         # Axios API client
|   |-- components/  # Shared UI components
|   |-- pages/       # Route-level screens
|   |-- proctoring/  # Proctoring engine, models, and rules
|   `-- styles/      # Page and component CSS
|-- index.html
|-- package.json
`-- vite.config.js
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- Backend API running locally or deployed

### Installation

```bash
npm install
copy .env.example .env
npm run dev
```

The Vite dev server usually runs on `http://localhost:5173`.

## Environment Variables

Create a `.env` file from `.env.example`:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Use your deployed backend URL in production.

## Available Scripts

```bash
npm run dev      # Start the development server
npm run build    # Build production assets
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

## Routes

### Public

- `/` - Login

### Student

- `/student` - Student dashboard
- `/student/live-exams` - Live exams
- `/student/results` - Previous results
- `/student/analysis` - Self-analysis
- `/student/profile` - Student profile
- `/exam/:examId` - MCQ exam view
- `/coding-exam/:examId` - Coding exam view

### Faculty

- `/faculty` - Faculty dashboard
- `/faculty/flagged` - Flagged students
- `/faculty/completed` - Completed exams
- `/faculty/live-exams` - Live exams
- `/faculty/create-exam` - Create MCQ exam
- `/faculty/create-coding-exam` - Create coding exam
- `/faculty/completed/:examId` - Completed exam details
- `/faculty/faculty-student-analysis` - Student analysis
- `/faculty/coding-exam/:examId/add-questions` - Add coding questions

## Proctoring

The frontend proctoring engine uses browser video input with TensorFlow models to detect signals such as:

- No visible face
- Multiple faces
- Phone detection
- Multiple persons
- Model loading or runtime errors

Detected events are sent to the backend as violation logs and can be reviewed by faculty.

## Deployment

Build the app with:

```bash
npm run build
```

Deploy the generated `dist` directory to a static hosting provider such as Vercel, Netlify, or any static web server. Set `VITE_API_BASE_URL` to the production backend API URL before building.
