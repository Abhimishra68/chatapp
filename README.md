# Real-Time Chat & Messaging Platform

A full-stack MERN real-time chat application with bidirectional **Socket.IO** messaging, **JWT** cookie-based authentication, **Cloudinary** image uploads, and reactive **Zustand** state management.

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS, DaisyUI, React Router, Zustand, Axios, Socket.IO Client, Lucide React
- **Backend:** Node.js, Express 5, MongoDB (Mongoose), Socket.IO, JWT, bcryptjs, Cookie Parser, Cloudinary

## Architecture & Features

- **Real-Time Messaging:** Instant 1-to-1 text and image messaging with live online user presence via Socket.IO.
- **Authentication & Security:** JWT tokens stored in HTTP-only cookies, password hashing with bcrypt, and protected API routes (`protectRoute` middleware).
- **Media Sharing:** Profile avatar updates and chat image uploads backed by Cloudinary.
- **Frontend State & Pages:**
  - **5 Pages:** `HomePage`, `LoginPage`, `SignUpPage`, `ProfilePage`, `SettingsPage`
  - **3 Zustand Stores:** `useAuthStore`, `useChatStore`, `useThemeStore`
- **MVC Backend Structure:** Modular `routes/`, `controllers/`, `models/`, `middlewares/`, and `lib/` directories.

## API Endpoints

### Auth (`/api/auth`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/signup` | Public | Register a new user account |
| `POST` | `/api/auth/login` | Public | Authenticate user and set JWT cookie |
| `POST` | `/api/auth/logout` | Public | Clear authentication cookie |
| `PUT` | `/api/auth/update-profile` | Protected | Update user profile avatar (Cloudinary) |
| `GET` | `/api/auth/check` | Protected | Verify active session and return current user |

### Messages (`/api/messages`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/messages/users` | Protected | List users for the chat sidebar |
| `GET` | `/api/messages/:id` | Protected | Fetch conversation history with a user |
| `POST` | `/api/messages/send/:id` | Protected | Send a text/image message and emit via Socket.IO |

## Local Setup

### 1. Backend
```bash
cd backend
cp .env.example .env
# Fill in MONGODB_URI, JWT_SECRET, and Cloudinary credentials in backend/.env
npm install
npm run dev
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173` and connects to the backend API (default `PORT=5001`).

## Environment Variables (`backend/.env`)

See [`backend/.env.example`](./backend/.env.example) for required variables:
- `MONGODB_URI` — MongoDB connection string
- `PORT` — Backend server port (e.g., `5001`)
- `JWT_SECRET` — Secret key for signing JWT cookies
- `NODE_ENV` — `development` or `production`
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — Cloudinary credentials for media uploads
