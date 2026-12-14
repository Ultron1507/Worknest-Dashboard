# WorkNest — Project & Task Management Dashboard

<p align="center">
  A modern full-stack workspace to organize projects, manage tasks, and track productivity.
</p>

<p align="center">
  <a href="https://worknest-dashboard.vercel.app/">Live Demo</a> •
  <a href="https://github.com/Ultron1507/Worknest-Dashboard">GitHub Repository</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite" />
</p>

---

## Overview

WorkNest is a full-stack project and task management application built with the MERN stack.

It provides a centralized workspace where users can organize projects, manage tasks, monitor progress, and view productivity analytics through a clean, responsive dashboard.

The application combines authentication, project management, task tracking, and administrative functionality into one platform.

## Application Preview

Add actual application screenshots to the `screenshots/` folder in the repository.

| Login | Dashboard |
|:---:|:---:|
| ![Login](./screenshots/login.png) | ![Dashboard](./screenshots/dashboard.png) |

| Projects | Task Management |
|:---:|:---:|
| ![Projects](./screenshots/projects.png) | ![Tasks](./screenshots/tasks.png) |

---

## Key Features

### Authentication & Access Control
- User registration and login.
- JWT-based authentication.
- Password hashing with bcryptjs.
- Protected application routes.
- Role-based administrative access.

### Dashboard & Analytics
- Centralized overview of project and task activity.
- Summary statistics for projects and tasks.
- Visual charts for tracking progress and task status.
- Weekly activity visualization.

### Project Management
- Create, view, update, and delete projects.
- Organize project information in one place.
- Associate tasks with their respective projects.

### Task Management
- Create and manage tasks.
- Track task status and priority.
- Set due dates.
- Organize tasks through the application's task-management interface.

### User & Admin Management
- View and update user profile information.
- Upload profile images.
- Admin-only user management functionality.

### User Interface
- Modern dark-themed interface.
- Responsive layouts.
- Reusable React components.
- Interactive charts and dashboard elements.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite 6, React Router 7 |
| Styling | Tailwind CSS 4 |
| Data Fetching | TanStack Query, Axios |
| State Management | Zustand |
| Charts | Recharts |
| UI Components & Icons | Radix UI, Lucide React, React Icons |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| File Uploads | Multer |
| Deployment | Vercel, Render, MongoDB Atlas |

---

## Application Architecture

WorkNest follows a client-server architecture.

```text
             USER
               |
               v
       React Frontend
         (Vercel)
               |
               | HTTP Requests
               v
       Express REST API
         (Render)
               |
        Authentication
        Route Middleware
               |
               v
          Controllers
               |
               v
          Mongoose
               |
               v
        MongoDB Atlas
```

**Request flow:**

1. The user interacts with the React frontend.
2. The frontend sends HTTP requests to the Express API.
3. Authentication middleware validates protected requests.
4. Controllers handle application logic.
5. Mongoose communicates with MongoDB.
6. The API returns data to the frontend.

---

## Project Structure

```text
Worknest-Dashboard/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── server.js
│
├── frontend/
│   └── client/
│       ├── public/
│       └── src/
│           ├── components/
│           ├── hooks/
│           ├── lib/
│           └── pages/
│
└── README.md
```

---

## Getting Started

Follow the steps below to run WorkNest locally.

### Prerequisites

- Node.js and npm
- Git
- MongoDB Atlas account or local MongoDB instance

### 1. Clone the repository

```bash
git clone https://github.com/Ultron1507/Worknest-Dashboard.git
cd Worknest-Dashboard
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend/` directory:

```env
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
CLIENT_URL=http://localhost:5173
```

Start the backend:

```bash
npm run dev
```

The backend runs at `http://localhost:5000` by default.

Verify the API using:

`http://localhost:5000/api/health`

### 3. Configure the frontend

Open another terminal from the repository root:

```bash
cd frontend/client
npm install
```

Create a `.env` file inside `frontend/client/`:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed by Vite, usually `http://localhost:5173`.

---

## Available Scripts

### Backend

Run inside `backend/`.

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm start` | Start production server |

### Frontend

Run inside `frontend/client/`.

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Generate production build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

---

## API Overview

All application API routes use the `/api` prefix.

| Endpoint | Responsibility |
|---|---|
| `/api/auth` | Registration and login |
| `/api/user` | User profile operations |
| `/api/admin` | Administrative user management |
| `/api/projects` | Project operations |
| `/api/tasks` | Task operations |
| `/api/health` | API health check |

Protected endpoints require valid authentication. Administrative endpoints require appropriate authorization.

---

## Deployment

WorkNest is deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |

Configure the required environment variables in the respective hosting platforms. Never commit production credentials to the repository.

---

## Security Considerations

- Passwords are hashed using bcryptjs.
- JWT authentication is used for protected routes.
- API rate limiting helps control excessive requests.
- Database credentials and JWT secrets are stored in environment variables.
- Database access should be restricted to the application's required permissions.

---

## Future Improvements

Potential areas for further development:

- Automated backend and frontend testing.
- More detailed project reporting.
- Additional collaboration and productivity features.
- Improved notification functionality.

---

## Author

**Puspita Das**

Full-Stack Developer | MERN Stack

- GitHub: [@Ultron1507](https://github.com/Ultron1507)
- Project: [WorkNest Dashboard](https://github.com/Ultron1507/Worknest-Dashboard)
- Live Application: [worknest-dashboard.vercel.app](https://worknest-dashboard.vercel.app/)

---

<p align="center">
  If you find WorkNest interesting, consider giving the repository a ⭐.
</p>

<p align="center">
  Built with React, Node.js, Express, and MongoDB.
</p>
