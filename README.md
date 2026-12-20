# AI-HabitTracker (Backend)

REST API for a habit tracker with AI coaching. Built with Node.js, Express and MongoDB, with JWT authentication and Google Gemini for personalised insights.

**Frontend repo:** https://github.com/Aayan-dev007/HabitTracker-frontend
**Live app:** https://habit-tracker-frontend-red.vercel.app/

## Features

- **Authentication:** register, login and profile endpoints with bcrypt password hashing and JWT.
- **Habit management:** create, update, archive, delete and reorder habits, all scoped to the logged-in user.
- **Daily logging:** mark a habit complete or undo it. A unique index on user, habit and date prevents duplicate logs.
- **Stats:** current and longest streaks, completion rate per habit, an overview across all habits, and a 90-day heatmap.
- **AI endpoints (Gemini 2.5 Flash):** weekly report, habit suggestions, streak-recovery plan, chat about your own data, and morning motivation. Prompts are built from the user's logged data, JSON output is parsed with fallbacks, and results are stored in an `AIInsight` collection.
- **Security and reliability:** auth middleware on every protected route, CORS allowlist from environment config, a 1 MB JSON body limit, a health-check endpoint and centralised error handling.

## Tech stack

Node.js, Express 4, MongoDB with Mongoose, JSON Web Tokens, bcryptjs, Google Gemini (`@google/genai`), date-fns.

## API reference

All routes except register, login and health require an `Authorization: Bearer <token>` header.

### Auth: `/api/auth`

| Method | Route | Description |
| --- | --- | --- |
| POST | `/register` | Create an account |
| POST | `/login` | Log in and receive a JWT |
| GET | `/me` | Get the current user |
| PUT | `/profile` | Update profile |

### Habits: `/api/habits`

| Method | Route | Description |
| --- | --- | --- |
| GET | `/` | List habits (add `?includeArchived=true` to include archived) |
| POST | `/` | Create a habit |
| PUT | `/reorder` | Save a new habit order |
| PUT | `/:id` | Update a habit |
| PUT | `/:id/archive` | Archive or restore a habit |
| DELETE | `/:id` | Delete a habit |

### Logs and stats: `/api/logs`

| Method | Route | Description |
| --- | --- | --- |
| POST | `/` | Mark a habit complete for a date (idempotent upsert) |
| DELETE | `/` | Undo a completion |
| GET | `/today` | Today's completions |
| GET | `/range` | Completions in a date range |
| GET | `/heatmap` | Daily completion counts for the last 90 days |
| GET | `/stats` | Streaks and completion rates for all habits |
| GET | `/stats/:habitId` | Stats for one habit |

### AI: `/api/ai`

| Method | Route | Description |
| --- | --- | --- |
| POST | `/weekly-report` | Report from the last 7 days of data |
| POST | `/suggest-habits` | 3 habit suggestions from goals, best time and struggles |
| POST | `/recovery-plan` | 3-day plan after a broken streak |
| POST | `/chat` | Ask a question about your last 30 days |
| GET | `/morning` | Morning motivation message |

### Health

`GET /api/health` returns the server status.

## Data model

- **User:** name, unique email, hashed password, avatar, morning-motivation setting
- **Habit:** user, name, description, category, frequency, target days, colour, icon, archived flag, order
- **HabitLog:** user, habit, completed date (string `YYYY-MM-DD`), notes. Unique on user, habit and date.
- **AIInsight:** user, type (weekly, suggestion, recovery, chat, morning), content, metadata

## Getting started

### Prerequisites

- Node.js 18 or newer
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- A [Gemini API key](https://aistudio.google.com/) (optional; without it the AI endpoints return a message saying AI is disabled)

### Setup

```bash
git clone https://github.com/Aayan-dev007/HabitTracker-backend.git
cd HabitTracker-backend
npm install
```

Create a `.env` file:

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_string
CLIENT_URL=http://localhost:5173
GEMINI_API_KEY=your_gemini_key
GEMINI_MODEL=gemini-2.5-flash
```

`CLIENT_URL` accepts a comma-separated list of allowed origins (for example your deployed frontend URL). Localhost origins on ports 3000 and 5173 are allowed by default.

```bash
npm run dev
```

The API runs at http://localhost:8000.

## Project structure

```
config/        MongoDB connection
controllers/   Auth, habits, logs, AI
middleware/    JWT protect middleware and error handling
models/        User, Habit, HabitLog, AIInsight
routes/        Express routers
utils/         Gemini service and prompts, date and streak helpers
server.js      App entry point
```

## Roadmap

- Automated tests for streak calculation and the auth middleware
- Rate limiting and request validation
- Caching AI reports to cut API calls

## Author

**Md Aayan** · [GitHub](https://github.com/Aayan-dev007) · [LinkedIn](https://www.linkedin.com/in/aayan-01a2a5287/)
