# Real-Time Chat & Messaging Platform (Chatty)

A full-stack MERN real-time chat application with bidirectional **Socket.IO** messaging, **JWT** HTTP-only cookie authentication, **Cloudinary** image uploads, 32 **DaisyUI** themes, and reactive **Zustand** state management.

---

## Screenshots

| Real-Time Messaging (Socket.IO + Online Presence) | Authentication (JWT HTTP-Only Cookies) |
| :---: | :---: |
| ![Real-Time Messaging](docs/screenshots/chat-messaging.png) | ![Login Page](docs/screenshots/chat-login.png) |

| 32 Live Themes (DaisyUI + Zustand) | Profile & Avatar Management |
| :---: | :---: |
| ![Theme Customizer](docs/screenshots/chat-themes.png) | ![Profile Page](docs/screenshots/chat-profile.png) |

---

## Architecture & Real-Time Flow

```mermaid
flowchart LR
    U1[React Client A<br/>Zustand + Socket.IO Client] <-->|REST + JWT Cookie| API[Express 5 MVC API<br/>/api/auth & /api/messages]
    U1 <-->|WebSocket Events<br/>getOnlineUsers / newMessage| IO[Socket.IO Server<br/>userSocketMap]
    U2[React Client B<br/>Zustand + Socket.IO Client] <-->|WebSocket Events| IO
    API <--> DB[(MongoDB<br/>Users & Messages)]
    API -->|Base64 Image Upload| CLD[Cloudinary CDN]
```

## Tech Stack

- **Frontend:** React 19, Vite 7, Tailwind CSS 4, DaisyUI 5, React Router 7, Zustand, Axios, Socket.IO Client, Lucide React
- **Backend:** Node.js, Express 5, MongoDB (Mongoose), Socket.IO, JWT, bcrypt, Cookie Parser, Cloudinary

## Key Features

- **Real-Time Messaging:** Instant 1-to-1 text and image delivery with live online presence indicators via Socket.IO (`getOnlineUsers`, `newMessage`).
- **Authentication & Security:** JWT tokens stored in HTTP-only cookies, salted `bcrypt` password hashing, `protectRoute` middleware, and sanitized user payloads (password excluded).
- **Media Sharing:** Profile avatar updates and chat image attachments uploaded to Cloudinary with 10 MB JSON payload support.
- **Modular Frontend State:**
  - **5 Pages:** `HomePage`, `LoginPage`, `SignUpPage`, `ProfilePage`, `SettingsPage`
  - **3 Zustand Stores:** `useAuthStore`, `useChatStore`, `useThemeStore`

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

The frontend runs on `http://localhost:5173` and connects to the backend API on `http://localhost:5001`.

### Production Build & Single-Server Deployment
```bash
cd frontend && npm run build
cd ../backend && NODE_ENV=production npm start
```

## Environment Variables (`backend/.env`)

See [`backend/.env.example`](./backend/.env.example) for required variables:
- `MONGODB_URI` — MongoDB connection string (local or MongoDB Atlas)
- `PORT` — Backend server port (default `5001`)
- `JWT_SECRET` — Secret key for signing JWT cookies
- `NODE_ENV` — `development` or `production`
- `CLIENT_URL` — Allowed CORS origin in development (default `http://localhost:5173`)
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — Cloudinary credentials for media uploads
