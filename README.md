# EventMate – AI-Based Event Planner and Scheduler

**EventMate** is an AI-based event planning and scheduling web application designed to simplify event management through an intuitive and responsive platform. It helps users organize events, manage schedules, and coordinate event-related activities efficiently.

## 🚀 Features

- **Event Management:** Create, view, update, and manage events.
- **Smart Scheduling:** Organize event schedules and manage timelines.
- **User-Friendly Interface:** Responsive and interactive frontend.
- **Backend Integration:** RESTful APIs for handling application data.
- **Database Management:** Store and manage event information efficiently.
- **Role-Based Functionality:** Separate functionality for organizers and administrators.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Java 17 | Backend programming |
| Spring Boot 3.5.10 | REST API development |
| MySQL | Database management |
| HTML & CSS | UI development |
| JavaScript | Frontend functionality |
| Maven | Dependency management |

## 🏗️ Project Architecture

```text
EventMate/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       └── resources/
│   └── pom.xml
│
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm
- Java 17
- MySQL
- Maven

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd EventMate
```

### 2. Run the Backend

```bash
cd backend
mvn spring-boot:run
```

### 3. Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

### 4. Database Configuration

Configure your MySQL database credentials in the backend `application.properties` file.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/eventmate
spring.datasource.username=your_username
spring.datasource.password=your_password
```

## 👩‍💻 Project Development

Developed as part of a **2-month Infosys Virtual Internship**, collaborating with a team of six members.

**My Contribution:**
- Worked on frontend development using React.js.
- Developed responsive and reusable UI components.
- Contributed to integrating frontend components with backend REST APIs.
- Collaborated with team members during application development and integration.

## 🎯 Project Objective

To provide a centralized platform that makes event planning, scheduling, and coordination easier through modern web technologies.

## 👥 Team

**Team A – Infosys Virtual Internship**

## 📄 License

This project is developed for educational and internship purposes.
