# 📚 Quản Lý Lớp Học – Classroom Management System

A full-stack classroom management web application supporting three roles (Admin, Teacher, Student) with features including class scheduling, attendance tracking, assignment submission, grading, notifications, and an AI-powered chatbot.

## System Design

The diagrams below were extracted from the team's project report.

### Functional breakdown

![Functional breakdown](docs/images/system-functions.png)

| Use case diagram | Database entity relationship diagram |
|---|---|
| ![Use case diagram](docs/images/use-case-diagram.png) | ![Database entity relationship diagram](docs/images/database-erd.png) |

## Interface Screenshots

These screenshots were extracted from the same project report and are displayed directly below.

### Dashboards

| Admin | Teacher | Student |
|---|---|---|
| ![Admin dashboard](docs/images/admin-dashboard.png) | ![Teacher dashboard](docs/images/teacher-dashboard.png) | ![Student dashboard](docs/images/student-dashboard.png) |

### Admin

#### User management

![Admin user management](docs/images/admin-users.png)

#### Add user

![Admin add user form](docs/images/admin-add-user.png)

#### Edit user

![Admin edit user form](docs/images/admin-edit-user.png)

#### Class management

![Admin class management](docs/images/admin-classes.jpeg)

#### Add course

![Admin add course form](docs/images/admin-add-course.png)

#### Add class

![Admin add class form](docs/images/admin-add-class.png)

#### Notification management

![Admin notification management](docs/images/admin-notifications.jpeg)

#### Create notification

![Admin create notification form](docs/images/admin-create-notification.png)

### Teacher

#### Classes

![Teacher classes](docs/images/teacher-classes.jpeg)

#### Calendar

![Teacher calendar](docs/images/teacher-calendar.png)

#### Class details

![Teacher class details](docs/images/teacher-class-details.png)

#### Students

![Teacher student list](docs/images/teacher-students.png)

#### Lectures

![Teacher lectures](docs/images/teacher-lectures.png)

#### Attendance

![Teacher attendance](docs/images/teacher-attendance.jpeg)

#### Assignments

![Teacher assignments](docs/images/teacher-assignments.png)

#### Notifications

![Teacher notifications](docs/images/teacher-notifications.png)

#### Grades

![Teacher grades](docs/images/teacher-grades.png)

#### Profile

![Teacher profile](docs/images/teacher-profile.png)

### Student

#### Calendar

![Student calendar](docs/images/student-calendar.png)

#### Classes

![Student classes](docs/images/student-classes.jpeg)

#### Class details

![Student class details](docs/images/student-class-details.png)

#### Classmates

![Student classmates](docs/images/student-classmates.png)

#### Lectures

![Student lectures](docs/images/student-lectures.png)

#### Assignments

![Student assignments](docs/images/student-assignments.png)

#### Assignment details

![Student assignment details](docs/images/student-assignment-details.jpeg)

#### Grades

![Student grades](docs/images/student-grades.png)

#### Notifications

![Student notifications](docs/images/student-notifications.png)

#### AI chatbot

![Student AI chatbot](docs/images/student-chatbot.jpeg)

#### Profile

![Student profile](docs/images/student-profile.png)

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.4.3 |
| Security | Spring Security + JWT (JJWT 0.11.2) + Token Blacklist |
| ORM | Spring Data JPA + Hibernate |
| Database | MySQL |
| Validation | Spring Boot Starter Validation |
| Mapping | ModelMapper 2.4.5 |
| AI Integration | Google Gemini 1.5 Flash API |
| File Storage | Cloudinary |
| Build Tool | Maven |
| Frontend | React 18 + TypeScript + Vite |
| UI Library | Material UI v7 + Tailwind CSS |
| HTTP Client | Axios |
| Routing | React Router DOM v6 |
| Export | SheetJS (xlsx) |

## 📁 Project Structure

```
Quan_ly_lop_hoc/
├── src/
│   ├── main/java/com/example/quan_ly_lop_hoc/
│   │   ├── config/           # Security, JWT, CORS, Cache, Exception Handler
│   │   ├── controller/       # REST API endpoints + Chatbot (Gemini)
│   │   ├── dto/              # Request/Response DTOs
│   │   ├── entity/           # JPA Entities
│   │   ├── exception/        # Custom exceptions
│   │   ├── model/            # ResponseObject wrapper
│   │   ├── payload/          # Generic payloads
│   │   ├── repository/       # Spring Data JPA Repositories
│   │   ├── service/          # Business Logic
│   │   └── utils/            # JWT Utilities
│   └── (React/TypeScript frontend)
│       ├── admin/            # Admin pages
│       ├── teacher/          # Teacher pages & classroom features
│       ├── students/         # Student pages & classroom features
│       ├── components/       # Shared components (Sidebar, Search, Profile)
│       ├── page/             # Shared pages (Classroom, Student list)
│       ├── routes/           # Role-based routing
│       └── services/         # Axios API service calls
```

## 🗄 Database Entities

- **Course** – courseName, courseCode, credits, description, status
- **Class** – classCode, count, type, status → belongs to Course
- **ClassUser** – enrollment join (User ↔ Class, with role)
- **Lecture** – title, description, file, startTime, endTime → belongs to Class
- **MarkAttendance** – attendance record (User + Lecture + time + status)
- **Assignment** – title, description, deadline, file, status → belongs to Class
- **Submission** – file, submissionTime, grade, status → User + Assignment
- **User / Role** – user accounts with role-based access
- **Notifications / UserNotification** – broadcast notifications with read-status per user
- **Comment** – comments on lecture/assignment
- **FileLecture** – additional file attachments for lectures
- **BlacklistedToken** – invalidated JWT tokens (for proper logout)

## 🔐 Authentication & Security

- **Stateless JWT authentication** with RS/HS key from `application.properties`
- `JwtAuthenticationFilter`: validates JWT on every request
- `JwtService`: token generation, parsing, and validation
- `BlacklistService` + `BlacklistedTokenRepository`: invalidates tokens on logout
- `CustomUserDetailsService`: loads user by username
- `JwtAuthenticationEntryPoint`: handles 401 responses
- BCrypt password encoding
- Role-based route protection: **ADMIN**, **TEACHER**, **STUDENT**
- **Spring Cache** (`CacheConfig`) for performance optimization

## 🤖 AI Chatbot (Google Gemini)

- Integrated **Google Gemini 1.5 Flash** API via `ChatbotController`
- Context-aware: automatically injects user's assignments, lectures, notifications, and submissions into the prompt
- Answers student/teacher questions about schedules, deadlines, and scores
- Supports function calling with structured Gemini responses

## 🚀 API Endpoints Overview

| Resource | Base Path |
|---|---|
| Authentication | `/api/auth` |
| Users | `/api/user` |
| Courses | `/api/course` |
| Classes | `/api/class` |
| Lectures | `/api/lecture` |
| Lecture Files | `/api/file-lecture` |
| Assignments | `/api/assignment` |
| Submissions | `/api/submission` |
| Attendance | `/api/mark-attendance` |
| Notifications | `/api/notification` |
| User Notifications | `/api/user-notification` |
| Comments | `/api/comment` |
| AI Chatbot | `/api/chatbot/chat` |

## 🖥 Frontend – Role-based Views

| Role | Features |
|---|---|
| **Admin** | Dashboard, User management, Class management, Notification manager |
| **Teacher** | Dashboard, Calendar, Lectures, Assignments + grading, Attendance, Notifications |
| **Student** | Dashboard, Calendar, View lectures, Submit assignments, View scores, Notifications |

## ⚙️ Getting Started

### Prerequisites
- Java 21+
- Maven 3.8+
- MySQL 8+
- Node.js 18+ / npm

### Backend Setup

```bash
# Configure database & keys in src/main/resources/application.properties
# spring.datasource.url=jdbc:mysql://localhost:3306/quanlylophoc
# spring.datasource.username=root
# spring.datasource.password=yourpassword
# jwt.privateKey=<your-key>
# gemini.api-key=<your-gemini-key>

./mvnw spring-boot:run
```

Backend runs at: `http://localhost:8080`

### Frontend Setup

```bash
npm install
npm run dev
```

Frontend runs at: `http://localhost:5173`

## ✅ Key Features

- **3-role system**: Admin / Teacher / Student with protected routes
- **Course & Class management**: CRUD, enrollment, class code
- **Lecture scheduling**: with file attachments (Cloudinary), start/end time
- **Attendance tracking**: per lecture, per student, with status
- **Assignment management**: deadline, file attachment
- **Submission & Grading**: students submit files, teachers grade with score
- **Notification system**: broadcast to all members in a class, read/unread status
- **AI Chatbot**: context-aware assistant powered by Google Gemini 1.5 Flash
- **JWT Blacklist**: proper logout by invalidating tokens
- **Calendar view**: weekly schedule for Teacher and Student
- **Excel export**: export student lists / scores via SheetJS
- **Admin dashboard**: user management, statistics
