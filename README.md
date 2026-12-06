# THIRAN (திறன்) – Online Learning Platform

**Official Tagline: Learn. Grow. Shine.**

THIRAN is an online learning platform designed to help students discover courses, develop practical skills, track learning progress, and manage their learning journey.

## 🌟 Key Features

### Frontend
- Modern responsive landing page
- Student registration and login
- Course catalog with search and filters
- Course details and enrollment
- Student dashboard and learning analytics
- Interactive classroom and lesson progress
- Student profile management
- Responsive UI with CSS styling

### Backend
- Node.js and Express.js REST API
- Student registration and login
- JWT-based authentication
- Password hashing using bcryptjs
- MongoDB Atlas integration using Mongoose
- Blog creation, viewing, editing and deletion
- User-specific blog management
- Ownership-based authorization
- Protected API routes

## 🎨 Brand Identity

- Platform Name: THIRAN
- Tamil Name: திறன்
- Tagline: Learn. Grow. Shine.
- Primary Teal: `#087E8B`
- Secondary Teal: `#14B8A6`
- Light Mint: `#E9F7F5`
- Background: `#F5FAF9`
- Typography: Poppins and Inter

## 🚀 Application Pages

1. `index.html` – Landing page
2. `login.html` – Student login
3. `register.html` – Student registration
4. `courses.html` – Course catalog
5. `course-details.html` – Course details and syllabus
6. `dashboard.html` – Student analytics dashboard
7. `my-learning.html` – Interactive classroom
8. `profile.html` – Student profile and settings

## 💻 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Primary Database | MongoDB Atlas |
| Secondary Database | MySQL |
| ODM | Mongoose |
| Authentication | JWT |
| Password Security | bcryptjs |

## 📁 Project Structure

```text
THIRAN/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── server.js
├── css/
├── js/
├── index.html
├── login.html
├── register.html
├── courses.html
├── course-details.html
├── dashboard.html
├── my-learning.html
├── profile.html
└── README.md
```

## 🚀 Getting Started

### Frontend
Open the project folder using VS Code or Antigravity and launch `index.html` using Live Server.

### Backend

```bash
cd backend
npm install
npm run dev
```

Backend local URL: `http://localhost:5000`

Configure environment variables using `.env.example`. Never commit your `.env` file.

## 🔐 Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- Protected routes
- Server-side user identity verification
- Blog ownership authorization
- Prevention of unauthorized blog modifications

## 🧪 Testing

The project includes tests for:
- User registration and login
- JWT authentication
- MongoDB connectivity
- Blog CRUD operations
- Blog ownership authorization
- Security validation

## 🔗 GitHub Repositories

- Frontend: https://github.com/Sreenithi-2/Thiran-online-learning-platform
- Backend: https://github.com/Sreenithi-2/THIRAN-BACKEND

## 🌐 Live Demo

**Live Website:** https://thiran-chi.vercel.app
---

**THIRAN – Learn. Grow. Shine.**
