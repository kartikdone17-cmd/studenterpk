# 🎓 EduERP — Student Management System

A modern, production-grade Student ERP Dashboard built with React (Vite), Tailwind CSS, React Router, and React Toastify.

## ✨ Features

- **Authentication** — Login / Signup with localStorage persistence, protected routes
- **Dashboard** — Overview with stats, recent students, course breakdown
- **Students** — Full CRUD table, add form, search, filter, CSV export
- **Courses** — Predefined + custom courses with enrollment stats
- **Pending Fees** — Pending-only view with SMS reminder simulation via toast
- **Reports** — Summary stats + donut chart + per-course breakdown
- **Responsive** — Works on mobile, tablet, desktop

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- npm or yarn

### Install & Run

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Open in browser
# http://localhost:5173
```

### Build for Production

```bash
npm run build
npm run preview
```

## 📁 Project Structure

```
src/
├── components/
│   ├── BackgroundOrbs.jsx   # Animated gradient background
│   ├── Navbar.jsx           # Top navbar with live search
│   ├── Sidebar.jsx          # Navigation sidebar
│   └── StatCard.jsx         # Reusable stat card
├── context/
│   ├── AuthContext.jsx      # Auth state (login/logout)
│   └── StudentContext.jsx   # Students & courses state
├── pages/
│   ├── Login.jsx
│   ├── Signup.jsx
│   ├── DashboardLayout.jsx  # Sidebar + Navbar wrapper
│   ├── Dashboard.jsx        # Home/overview
│   ├── Students.jsx
│   ├── Courses.jsx
│   ├── PendingFees.jsx
│   └── Reports.jsx
├── routes/
│   ├── ProtectedRoute.jsx   # Requires auth
│   └── PublicRoute.jsx      # Redirects if logged in
├── utils/
│   └── helpers.js           # CSV export, localStorage helpers
├── App.jsx                  # Router + providers
├── main.jsx
└── index.css                # Tailwind + custom styles
```

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| React 18 | UI framework |
| Vite | Build tool |
| Tailwind CSS 3 | Styling |
| React Router 6 | Client-side routing |
| React Toastify | Notifications |
| localStorage | Data persistence |

## 🎨 Design

- Dark glassmorphism UI with blur + transparency
- Gradient mesh background (blue → purple → pink)
- Animated floating orbs
- Syne display font + Outfit body font
- Fully responsive layout

## 📝 Usage

1. Go to `/signup` and create an account
2. You're automatically logged in and redirected to the Dashboard
3. Navigate using the sidebar
4. Add students, courses, send fee reminders
5. Export student data as CSV from the Students page
6. Logout clears session and returns to login
