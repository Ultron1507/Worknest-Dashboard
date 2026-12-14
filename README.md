# WorkNest

A full-stack project and task management dashboard built with the MERN stack. WorkNest helps users organize projects, manage tasks, track progress, and view activity through a centralized dashboard.

**Live Demo:** https://worknest-dashboard.vercel.app/  
**GitHub Repository:** https://github.com/Ultron1507/Worknest-Dashboard

## Overview

WorkNest provides a centralized workspace for managing projects and tasks. Users can create and organize projects, track task progress, manage their profiles, and view dashboard analytics. It also includes an admin area for user management.

## Features

- **Authentication:** User registration and login with JWT-based authentication.
- **Dashboard:** View project and task summaries with visual charts.
- **Project Management:** Create, view, update, and delete projects.
- **Task Management:** Manage tasks, priorities, statuses, and due dates.
- **Analytics:** Visualize project and task information with charts.
- **User Profile:** Manage profile information and profile images.
- **Admin Management:** Admin-only user management functionality.
- **Responsive UI:** Interface built with React and Tailwind CSS.
- **API Security:** Password hashing, protected routes, and API rate limiting.

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Vite 6, React Router, Tailwind CSS 4 |
| Data Fetching | TanStack Query, Axios |
| State Management | Zustand |
| Charts and UI | Recharts, Radix UI, Lucide React |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| File Uploads | Multer |
| Deployment | Vercel, Render, MongoDB Atlas |

## Getting Started

Follow these steps to run WorkNest locally.

### Prerequisites

- Node.js and npm
- Git
- MongoDB database (MongoDB Atlas or local MongoDB)

### 1. Clone the repository

```bash
git clone https://github.com/Ultron1507/Worknest-Dashboard.git
cd Worknest-Dashboard
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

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

The API runs at:

```text
http://localhost:5000
```

Check the API health endpoint:

```text
http://localhost:5000/api/health
```

### 3. Set up the frontend

Open a second terminal from the repository root:

```bash
cd frontend/client
npm install
```

Create a `.env` file inside `frontend/client`:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed by Vite, usually:

```text
http://localhost:5173
```

## Available Scripts

### Backend

Run these commands from the `backend` directory.

| Command | Description |
|---|---|
| `npm run dev` | Start the backend development server |
| `npm start` | Start the backend server |

### Frontend

Run these commands from the `frontend/client` directory.

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## API Route Groups

The backend exposes the following route groups:

| Endpoint | Purpose |
|---|---|
| `/api/auth` | User registration and login |
| `/api/user` | User profile operations |
| `/api/admin` | Admin user-management operations |
| `/api/projects` | Project management |
| `/api/tasks` | Task management |
| `/api/health` | API health check |

Protected endpoints require authentication. Admin endpoints are restricted to authorized admin users.

## Deployment

WorkNest is deployed using:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** MongoDB Atlas

Configure environment variables through your hosting provider's environment settings.

### Backend Environment Variables

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used for JWT authentication |
| `NODE_ENV` | Application environment |
| `PORT` | Backend server port |
| `CLIENT_URL` | Allowed frontend origin |

### Frontend Environment Variable

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend API base URL, ending in `/api` |

## Security

- Keep database credentials and authentication secrets private.
- Never commit `.env` files or secret values to GitHub.
- Use strong, unique JWT secrets.
- Restrict database permissions to the application database.
- Configure production environment variables through the hosting provider.

## Testing

The repository does not currently include an automated test suite.

For frontend changes, use the available lint and production-build commands:

```bash
npm run lint
npm run build
```

Run these commands from `frontend/client`.

## Contributing

Contributions and practical feedback are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Verify your changes locally.
5. Submit a pull request.

## Author

**Puspita Das**

GitHub: https://github.com/Ultron1507

If you try WorkNest, feedback about usability, bugs, and possible improvements is welcome. You can share feedback through the repository's Issues section.
