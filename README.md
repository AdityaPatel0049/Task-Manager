# ⚡ ETHARA.AI Task Manager

A modern, full-stack project management application built with React and Node.js. Manage teams, projects, and tasks with role-based access control, real-time dashboards, and collaborative workflows.

![ETHARA.AI Task Manager](https://img.shields.io/badge/ETHARA.AI-Task%20Manager-blue?style=for-the-badge&logo=react)

## ✨ Features

### 🔐 Authentication & Authorization
- **Secure Login/Signup** with JWT authentication
- **Role-Based Access Control** (Admin & Member roles)
- **Demo Accounts** for instant testing

### 📊 Dashboard & Analytics
- **Real-time Stats** - Total tasks, completion rates, overdue alerts
- **Project Progress** - Visual progress bars and completion tracking
- **Personal Dashboard** - Welcome messages and quick actions

### 📁 Project Management
- **Create & Organize Projects** with custom colors and descriptions
- **Team Collaboration** - Invite members, assign roles
- **Project Status** - Mark projects as completed (Admin only)
- **Member Management** - Add/remove team members, change permissions

### ✅ Task Management
- **Kanban Board View** - Drag-and-drop task status updates
- **List View** - Table format with sorting and filtering
- **Task Details** - Priority levels, assignees, due dates, descriptions
- **Comments System** - Collaborate on task discussions
- **Priority & Status Tracking** - High/Medium/Low priority, To Do/In Progress/Done

### 👥 Team Features
- **My Tasks** - View all assigned tasks across projects
- **Project Invitations** - Email-based team invites
- **Role Management** - Promote/demote team members

## 🛠️ Tech Stack

### Backend
- **Runtime:** Node.js 18+
- **Framework:** Express.js
- **Database:** SQLite (via sql.js)
- **Authentication:** JWT + bcryptjs
- **CORS:** Enabled for frontend communication

### Frontend
- **Framework:** React 18 with Vite
- **Routing:** React Router v6
- **Styling:** Custom CSS with CSS Variables (Dark/Light themes)
- **State Management:** React Context API
- **Build Tool:** Vite

### Database Schema
- **Users:** Authentication and profile data
- **Projects:** Project details, colors, status
- **Project Members:** Team membership and roles
- **Tasks:** Task details, assignments, status
- **Comments:** Task discussions

## 🚀 Quick Start

### Prerequisites
- Node.js 18 or higher
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/ethara-ai-task-manager.git
   cd ethara-ai-task-manager
   ```

2. **Install dependencies**
   ```bash
   # Install all dependencies at once
   npm run install:all

   # Or install manually:
   cd backend && npm install
   cd ../frontend && npm install
   ```

3. **Start the application**
   ```bash
   # Terminal 1: Start backend
   cd backend
   npm run start

   # Terminal 2: Start frontend
   cd frontend
   npm run dev
   ```

4. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:3001

### Demo Accounts

Use these credentials to test the application:

- **Admin Account:**
  - Email: `admin@example.com`
  - Password: `admin123`

- **Member Account:**
  - Email: `member@example.com`
  - Password: `member123`

## 📖 Usage Guide

### Getting Started
1. **Sign Up/Login** - Create an account or use demo credentials
2. **Create a Project** - Click "New Project" on the dashboard
3. **Add Team Members** - Invite colleagues via email
4. **Create Tasks** - Add tasks to projects with details and assignees
5. **Track Progress** - Use the dashboard to monitor completion rates

### Project Management
- **Admin Features:** Full project control, member management, mark projects complete
- **Member Features:** Create/edit tasks, update status, comment on tasks

### Task Workflow
1. **Create Task** - Add title, description, priority, assignee, due date
2. **Update Status** - Move through To Do → In Progress → Done
3. **Add Comments** - Discuss task details with team members
4. **Track Progress** - Monitor due dates and completion status

## 🔧 API Documentation

### Authentication Endpoints
```
POST /api/auth/signup  - Create new account
POST /api/auth/login   - Login with credentials
GET  /api/auth/me      - Get current user info
```

### Project Endpoints
```
GET    /api/projects           - List user's projects
POST   /api/projects           - Create new project
GET    /api/projects/:id       - Get project details
PUT    /api/projects/:id       - Update project
DELETE /api/projects/:id       - Delete project
POST   /api/projects/:id/invite - Invite team member
```

### Task Endpoints
```
GET    /api/tasks/project/:projectId - Get project tasks
POST   /api/tasks                    - Create new task
PUT    /api/tasks/:id                - Update task
DELETE /api/tasks/:id                - Delete task
GET    /api/tasks/my                 - Get user's tasks
GET    /api/tasks/dashboard          - Get dashboard data
```

## 🚢 Deployment

### Railway (Recommended)
1. Push code to GitHub
2. Connect repository to Railway
3. Set environment variables:
   - `NODE_ENV=production`
   - `JWT_SECRET=your_secure_secret`
4. Deploy automatically

### Other Platforms
The app can be deployed to any Node.js hosting platform:
- Vercel
- Heroku
- DigitalOcean App Platform
- AWS/GCP/Azure

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and test thoroughly
4. Commit changes: `git commit -am 'Add feature'`
5. Push to branch: `git push origin feature-name`
6. Submit a Pull Request

### Development Guidelines
- Follow existing code style and patterns
- Add tests for new features
- Update documentation as needed
- Ensure responsive design works on mobile

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with modern web technologies
- Inspired by popular project management tools
- Designed for team collaboration and productivity

---

**ETHARA.AI** - Empowering teams with intelligent project management.
│   │   ├── components/
│   │   │   ├── Sidebar.jsx
│   │   │   └── UI.jsx
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   └── ToastContext.jsx
│   │   └── utils/api.js
│   └── vite.config.js
├── railway.toml
├── nixpacks.toml
└── package.json
```

## API Endpoints

### Auth
- `POST /api/auth/signup` — Register
- `POST /api/auth/login` — Login
- `GET /api/auth/me` — Get current user

### Projects
- `GET /api/projects` — List my projects
- `POST /api/projects` — Create project
- `GET /api/projects/:id` — Get project + members
- `PUT /api/projects/:id` — Update (admin only)
- `DELETE /api/projects/:id` — Delete (owner only)
- `POST /api/projects/:id/members` — Add member (admin)
- `PUT /api/projects/:id/members/:userId` — Change role (admin)
- `DELETE /api/projects/:id/members/:userId` — Remove member (admin)

### Tasks
- `GET /api/tasks/dashboard` — Dashboard stats
- `GET /api/tasks/my` — My tasks across all projects
- `GET /api/tasks/project/:id` — Tasks in a project
- `POST /api/tasks` — Create task
- `PUT /api/tasks/:id` — Update task
- `DELETE /api/tasks/:id` — Delete task
- `GET /api/tasks/:id` — Task detail + comments
- `POST /api/tasks/:id/comments` — Add comment
