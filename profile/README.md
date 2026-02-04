# TrackDev

> **Agile Project Management Platform for Academic Software Engineering Courses**

TrackDev is a comprehensive project management tool designed specifically for academic environments, enabling students to learn and practice agile software development methodologies while providing professors with automated assessment capabilities.

---

## 🎯 Overview

TrackDev facilitates the teaching and learning of Software Engineering practices through hands-on project management in a classroom setting. The platform supports the complete agile workflow—from sprint planning to automatic evaluation—tailored for educational purposes.

### Key Features

- **📋 Sprint Management** – Organize work into agile sprints with time-boxed iterations
- **📝 User Stories & Tasks** – Break down requirements into user stories and actionable tasks
- **🎲 Story Points** – Estimate effort using story points for better sprint planning
- **🔗 GitHub Integration** – Link tasks directly to GitHub pull requests for seamless workflow
- **📊 Automated Assessment** – Professor tools for automatic evaluation of student work
- **👥 Team Collaboration** – Support for group-based project development
- **🎓 Educational Focus** – Built specifically for Software Engineering course environments

---

## 🏗️ Architecture

TrackDev follows a modern full-stack architecture with clear separation between frontend and backend:

```
┌─────────────────────────────────────────┐
│          trackdev-nextjs                │
│      (Frontend - React/Next.js)         │
│  - User Interface                       │
│  - Student & Professor Dashboards       │
│  - Sprint & Task Management UI          │
└──────────────┬──────────────────────────┘
               │
               │ REST API
               │
┌──────────────▼──────────────────────────┐
│          trackdev-spring                │
│      (Backend - Spring Boot)            │
│  - Business Logic                       │
│  - Database Management                  │
│  - GitHub API Integration               │
│  - Authentication & Authorization       │
└─────────────────────────────────────────┘
```

### Repositories

| Repository | Technology | Description |
|------------|-----------|-------------|
| **[trackdev-spring](https://github.com/trackdevel/trackdev-spring)** | Java, Spring Boot | Backend REST API, database layer, business logic, and GitHub integration |
| **[trackdev-nextjs](https://github.com/trackdevel/trackdev-nextjs)** | TypeScript, Next.js, React | Frontend web application with responsive UI for students and professors |

---

## 🚀 Getting Started

### Prerequisites

**Backend (trackdev-spring):**
- Java 17+
- Maven 3.8+
- MySQL 8.0+ or PostgreSQL 14+

**Frontend (trackdev-nextjs):**
- Node.js 18+ (LTS recommended)
- npm 9+ or yarn 1.22+

### Installation

#### 1. Clone the repositories

```bash
# Clone backend
git clone https://github.com/trackdevel/trackdev-spring.git
cd trackdev-spring

# Clone frontend (in a separate directory)
git clone https://github.com/trackdevel/trackdev-nextjs.git
cd trackdev-nextjs
```

#### 2. Backend Setup (Spring Boot)

```bash
cd trackdev-spring

# Configure database connection
# Edit src/main/resources/application.properties
# Set your database URL, username, and password

# Build the project
mvn clean install

# Run the application
mvn spring-boot:run

# Backend will run on http://localhost:8080
```

#### 3. Frontend Setup (Next.js)

```bash
cd trackdev-nextjs

# Install dependencies
npm install

# Configure API endpoint
# Create .env.local file with:
# NEXT_PUBLIC_API_URL=http://localhost:8080/api

# Run development server
npm run dev

# Frontend will run on http://localhost:3000
```

#### 4. GitHub Integration Setup

1. Create a GitHub OAuth App in your organization settings
2. Configure OAuth credentials in backend `application.properties`
3. Set up webhook URLs for pull request tracking

---

## 💻 Tech Stack

### Backend ([trackdev-spring](https://github.com/trackdevel/trackdev-spring))

- **Framework:** Spring Boot 3.x
- **Language:** Java 17+
- **Database:** MySQL / PostgreSQL
- **ORM:** Spring Data JPA / Hibernate
- **Security:** Spring Security + JWT
- **API Documentation:** Swagger / OpenAPI
- **Build Tool:** Maven
- **Testing:** JUnit 5, Mockito

### Frontend ([trackdev-nextjs](https://github.com/trackdevel/trackdev-nextjs))

- **Framework:** Next.js 14+
- **Language:** TypeScript
- **UI Library:** React 18+
- **Styling:** Tailwind CSS / CSS Modules
- **State Management:** React Context / Zustand
- **HTTP Client:** Axios / Fetch API
- **Testing:** Jest, React Testing Library
- **Build Tool:** Turbopack / Webpack

---

## 📖 Use Cases

### For Students

- Create and manage project repositories
- Plan sprints with user stories and tasks
- Estimate effort using story points
- Link tasks to GitHub pull requests
- Track individual and team progress
- Submit work for evaluation

### For Professors

- Create and configure courses/classrooms
- Assign students to project teams
- Monitor student activity and progress
- Define evaluation criteria
- Generate automated assessments based on GitHub activity
- Export grades and analytics
- Review sprint retrospectives

---

## 🔐 Authentication & Authorization

TrackDev implements role-based access control (RBAC) with the following roles:

- **Student** – Access to assigned projects, task management, and submission
- **Professor** – Full course management, evaluation tools, and analytics
- **Admin** – System configuration and user management

Authentication is handled via JWT tokens with secure HTTP-only cookies.

---

## 🗄️ Database Schema

The platform manages the following core entities:

- **Users** – Students, professors, and admins
- **Courses** – Academic course definitions
- **Projects** – Student group projects
- **Sprints** – Time-boxed iterations within projects
- **User Stories** – High-level requirements
- **Tasks** – Actionable work items with story points
- **Pull Requests** – Linked GitHub PRs for evaluation
- **Evaluations** – Professor assessments and automated scores

---

## 🔗 GitHub Integration

TrackDev integrates deeply with GitHub to support authentic agile workflows:

- **Repository Linking** – Connect project repos to TrackDev
- **PR Tracking** – Automatically associate pull requests with tasks
- **Commit Analysis** – Track individual contributions via commits
- **Branch Management** – Monitor feature branches per task
- **Webhook Support** – Real-time updates on PR status changes
- **Automated Metrics** – Code review time, merge rates, and contribution statistics

---

## 🚢 Deployment

### Production Deployment

**Backend:**
```bash
# Build production JAR
mvn clean package -DskipTests

# Run with production profile
java -jar target/trackdev-spring.jar --spring.profiles.active=prod
```

**Frontend:**
```bash
# Build optimized production bundle
npm run build

# Start production server
npm start
```

### Docker Deployment (Recommended)

```bash
# Build and run with Docker Compose
docker-compose up -d

# Services will be available at:
# - Frontend: http://localhost:3000
# - Backend: http://localhost:8080
```

### Cloud Deployment

TrackDev can be deployed to various cloud platforms:
- **Frontend:** Vercel, Netlify, AWS Amplify
- **Backend:** AWS EC2/ECS, Google Cloud Run, DigitalOcean App Platform
- **Database:** AWS RDS, Google Cloud SQL, managed MySQL/PostgreSQL

---

## 📚 Documentation

Detailed documentation for each component:

- **[Backend API Documentation](https://github.com/trackdevel/trackdev-spring/blob/main/README.md)** – API endpoints, authentication, and database schema
- **[Frontend Documentation](https://github.com/trackdevel/trackdev-nextjs/blob/main/README.md)** – Component architecture, routing, and state management
- **User Guide** – Step-by-step guide for students and professors
- **Deployment Guide** – Production deployment instructions

---

## 🤝 Contributing

We welcome contributions from the community! Please follow these steps:

1. Fork the appropriate repository (backend or frontend)
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to your branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please ensure your code follows the project's coding standards and includes appropriate tests.

---

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file in each repository for details.

---

## 👥 Authors & Contributors

Developed by the TrackDev team for academic software engineering education.

For questions, support, or feedback:
- **Organization:** [github.com/trackdevel](https://github.com/trackdevel)
- **Backend Issues:** [trackdev-spring/issues](https://github.com/trackdevel/trackdev-spring/issues)
- **Frontend Issues:** [trackdev-nextjs/issues](https://github.com/trackdevel/trackdev-nextjs/issues)

---

## 🙏 Acknowledgments

Built with modern open-source technologies:
- [Spring Boot](https://spring.io/projects/spring-boot) – Backend framework
- [Next.js](https://nextjs.org/) – React framework
- [GitHub API](https://docs.github.com/en/rest) – Version control integration

---

**TrackDev** – *Empowering students to learn agile software development through hands-on practice*
