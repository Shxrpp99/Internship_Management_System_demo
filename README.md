# Internship Management and Monitoring System (IMS)

A full-stack web application built to simplify and manage the internship process for students, companies, supervisors, and administrators.

IMS brings the different stages of an internship into one platform, from browsing internship opportunities and submitting applications to tracking student progress and managing evaluations.

This project was developed as a personal learning and practice project, with a focus on Java backend development using Spring Boot, REST APIs, and PostgreSQL.

## About the Project

Managing internships often involves multiple people and several steps. Students need to find opportunities and report their progress, companies need to handle applications, and supervisors need to keep track of student performance.

The Internship Management and Monitoring System was built to bring these activities together in a single application. Each user has access to features based on their role, making it easier to manage the internship process.

**Project Type:** Demo / Practice Project

## Features

### Student
- Create an account and log in.
- Browse available internship opportunities.
- Apply for internship positions.
- Upload CVs in PDF or DOCX format.
- Check application status.
- Submit weekly progress reports.
- View supervisor feedback and evaluations.

### Company
- Manage company profile information.
- Post new internship opportunities.
- Set application deadlines and available positions.
- View submitted student applications.
- Download applicants' CVs.
- Accept or reject applications.
- Evaluate students during their internship.

### Supervisor
- View students assigned to them.
- Monitor internship progress.
- Review weekly progress reports.
- Provide feedback and guidance.
- Evaluate student performance.

### Administrator
- View overall system statistics.
- Manage user accounts.
- Review company registration requests.
- Approve or reject company registrations.
- Assign supervisors to students.
- Oversee internship activities across the platform.

## Technologies and Tools

The project uses the following technologies:

| Area | Technologies |
|---|---|
| Frontend | React.js 19, Vite |
| UI | Bootstrap 5 |
| API Communication | Axios |
| Routing | React Router |
| Backend | Java 21, Spring Boot 3.5 |
| Security | Spring Security, JWT |
| ORM | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Build Tool | Maven |
| API Documentation | Swagger / OpenAPI |

## Project Structure

The application is separated into frontend and backend directories to keep the code organized and make development easier.

```text
IMS/
│
├── backend/
│   ├── src/main/java/com/ims/
│   │   ├── config/
│   │   ├── controller/
│   │   ├── dto/
│   │   ├── entity/
│   │   ├── exception/
│   │   ├── repository/
│   │   ├── security/
│   │   └── service/
│   │
│   ├── src/main/resources/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── layouts/
│   │   ├── pages/
│   │   └── services/
│   │
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## Running the Project Locally

### Requirements

Before running the application, make sure the following are installed:

- Java 21 or later
- Maven 3.9+
- Node.js 20+
- PostgreSQL

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd IMS
```

### 2. Set Up the Database

Open PostgreSQL or pgAdmin and create a database named `internship_db`.

```sql
CREATE DATABASE internship_db;
```

Configure the database connection using the following environment variables:

```env
DB_URL=jdbc:postgresql://localhost:5432/internship_db
DB_USERNAME=postgres
DB_PASSWORD=your_password
```

Replace the username and password with your own PostgreSQL credentials.

### 3. Start the Backend

Open a terminal and navigate to the backend folder.

```bash
cd backend
```

Run the application using Maven:

```bash
mvn spring-boot:run
```

Once started, the backend will be available at:

`http://localhost:8081`

### 4. Start the Frontend

Open another terminal and navigate to the frontend folder.

```bash
cd frontend
```

Install the required packages:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the URL shown in your terminal. By default, Vite uses:

`http://localhost:5173`

### 5. API Documentation

The backend API documentation can be accessed through Swagger UI:

`http://localhost:8081/swagger-ui.html`

## Demo Login Credentials

The application provides sample accounts for testing the different user roles.

| Role | Email |
|---|---|
| Administrator | admin@college.edu |
| Company | company@techcorp.com |
| Supervisor | supervisor@college.edu |
| Student | student@college.edu |

**Password for all accounts:** `password123`

**Note:** Demo accounts are generated only when `SEED_DEMO=true` is enabled and the database is empty. These credentials are intended for local testing and demonstration.

## What I Practiced

While working on this project, I focused on understanding how different parts of a full-stack application work together.

Some of the main areas I worked with include:

- **Java and OOP:** Applying object-oriented programming concepts in application development.
- **Spring Boot:** Building the backend and organizing application components.
- **REST APIs:** Creating endpoints for communication between the frontend and backend.
- **Layered Architecture:** Working with Controller, Service, and Repository layers.
- **PostgreSQL:** Handling application data and database operations.
- **JPA and Hibernate:** Managing database interactions through Java entities.
- **Spring Security and JWT:** Implementing authentication and role-based access.
- **Frontend Integration:** Connecting React components with backend APIs using Axios.
- **Swagger and API Testing:** Exploring and testing backend endpoints.

## Current Status

IMS is currently a demonstration and practice project. It was developed to improve my understanding of full-stack application development and to gain practical experience working with Java and Spring Boot.

The project is not intended for production use. Additional testing, validation, and security improvements would be needed before deploying it in a real-world environment.

## About Me

**Sohan Gurung**

I am interested in software development, particularly Java backend development and building applications that solve practical problems. I also have an interest in game development and enjoy learning new technologies through hands-on projects.

Thanks for checking out my project!

⭐ If you find this project interesting, feel free to explore the repository.
