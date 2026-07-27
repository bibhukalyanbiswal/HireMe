# HireMe — Job Application System

HireMe is a modern, full-stack Job Application and Listing Portal designed to connect candidates with opportunities. Built using a robust Java **Spring Boot** backend, a responsive **React** frontend, and a **MySQL** database, HireMe provides role-based access for both Candidates (Users) and Admins.

---

## 🌟 Key Features

### 👤 For Candidates (Users)
*   **Secure Authentication**: Self-registration and login with passwords hashed using **BCrypt**.
*   **Job Discovery**: Browse, search (with debounced real-time keyword queries), and filter job listings.
*   **Countdown Timers**: Visual, live countdown timers for jobs with active application deadlines.
*   **Dynamic Badges**: Status markers indicating eligibility (e.g., *Eligible to Apply*, *Not Eligible*, *Application Submitted*, *Not Shortlisted*).
*   **One-Click Apply**: Apply directly to jobs using registered credentials.
*   **Email Confirmations**: Receive automated, personalized HTML/Text email notifications upon successfully submitting an application.

### 🔑 For Administrators (Admins)
*   **Dashboard Control**: Access to restricted routes for posting and editing jobs.
*   **Job Management (CRUD)**: Create, read, update, and delete job postings with extensive metadata (roles, responsibilities, interview rounds, required experience, tech stack, salary, and qualification percentages).
*   **Applicant Tracking**: View a master list of all job applications or filter applications specifically by job.
*   **Status Management**: Update candidate application statuses (e.g., *Reviewed*, *Interview*, *Selected*, *Rejected*).
*   **Notification Dispatch**: Transitioning status automatically sends customized, real-time emails to candidate updates.
*   **Data Seeding**: Seeding endpoint (`/load`) to instantly populate the application database with realistic sample listings.

---

## 🛠️ Tech Stack

### Frontend
*   **Core**: React 18
*   **Styling & UI Components**: Material UI (MUI) v5, CSS3, Emotion (styled & react)
*   **Routing**: React Router DOM v6
*   **HTTP Client**: Axios (configured for REST API communication)
*   **Animations**: `tsparticles` / `react-tsparticles` (providing a modern floating particle background)

### Backend
*   **Core Framework**: Spring Boot 3.2.x
*   **Security & Crypto**: Spring Security (BCrypt password encoder)
*   **Persistence Layer**: Spring Data JPA & Hibernate
*   **Database Connector**: MySQL Connector/J
*   **Communication**: Spring Boot Starter Mail (JavaMailSender)
*   **Boilerplate Reduction**: Project Lombok (supported up to Java 21/24)

### Database & Systems
*   **Database**: MySQL
*   **Java Platform**: JDK 21
*   **Build Tool**: Maven

---

## 📂 Project Structure

```text
HireMe-main/
│
├── Backend-SpringBoot/              # Spring Boot Java Backend
│   ├── .mvn/                        # Maven Wrapper configuration files
│   ├── src/main/java/com/aditya/jobApplication/
│   │   ├── config/                  # CORS and Security configurations
│   │   │   ├── CorsConfig.java
│   │   │   └── SecurityConfig.java
│   │   ├── controller/              # REST Endpoints (Auth, Job posts, Applications)
│   │   │   ├── AuthController.java
│   │   │   ├── JobApplicationController.java
│   │   │   └── JobRestController.java
│   │   ├── model/                   # Database Entities (AppUser, JobPost, JobApplication)
│   │   │   ├── AppUser.java
│   │   │   ├── JobApplication.java
│   │   │   └── JobPost.java
│   │   ├── repo/                    # JPA Spring Data Repositories
│   │   │   ├── JobApplicationRepo.java
│   │   │   ├── JobRepo.java
│   │   │   └── UserRepo.java
│   │   ├── service/                 # Business logic and Services (Mail, CRUD actions)
│   │   │   ├── EmailService.java
│   │   │   └── JobService.java
│   │   └── SpringBootRestApplication.java # Spring Boot Entry Point
│   ├── src/main/resources/
│   │   └── application.properties   # Environment configurations & database settings
│   └── pom.xml                      # Backend Dependencies and build rules
│
├── Frontend-React/                  # React Single Page Application (SPA)
│   ├── public/                      # Static assets and index.html
│   ├── src/
│   │   ├── components/              # Interactive UI Components
│   │   │   ├── AllPosts.jsx         # Home page, job cards, search, & count-downs
│   │   │   ├── Create.jsx           # Form to post a new job (Admin Only)
│   │   │   ├── Edit.jsx             # Form to edit a job posting (Admin Only)
│   │   │   ├── JobDetails.jsx       # Extended detail page & application submission
│   │   │   ├── Login.jsx            # Sign-In screen
│   │   │   ├── Register.jsx         # Candidate / Admin signup page
│   │   │   ├── Navbar.jsx           # Navigation header with login/logout control
│   │   │   └── ProtectedRoute.jsx   # Route guard (restricts pages based on role)
│   │   ├── context/
│   │   │   └── AuthContext.js       # Centralized user context and auth states
│   │   ├── App.css / index.css      # Core styles and glassmorphism designs
│   │   ├── App.js                   # Application Routes
│   │   ├── config.js                # API configurations
│   │   └── index.js                 # Entry Point
│   └── package.json                 # Node package configuration and scripts
│
└── README.md                        # Unified Project Documentation (This File)
```

---

## ⚡ API Endpoints

### 🔐 Authentication

| Method | Endpoint | Request Body | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | `RegisterRequest` (name, email, password, role) | Registers a new user/admin and hashes their password. |
| `POST` | `/auth/login` | `LoginRequest` (email, password) | Authenticates a user and returns their credentials/role. |

### 💼 Job Postings

| Method | Endpoint | Headers | Request Body | Description |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/jobPosts` | *None* | *None* | Retrieves all active job postings. |
| `GET` | `/jobPost/{postId}` | *None* | *None* | Retrieves details for a specific job listing. |
| `GET` | `/jobPosts/keyword/{keyword}` | *None* | *None* | Searches job postings matching a specified keyword. |
| `POST` | `/jobPost` | *None* | `JobPost` object | Creates a new job posting. |
| `PUT` | `/jobPost` | *None* | `JobPost` object | Updates details of an existing job posting. |
| `DELETE`| `/jobPost/{postId}` | *None* | *None* | Deletes a job listing. |
| `GET` | `/load` | *None* | *None* | Seeds sample job records into database. |

### 📄 Job Applications

| Method | Endpoint | Headers | Request Body | Description |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/jobPost/{postId}/apply` | `X-User-Id` *(Candidate ID)* | *None* | Candidate submits an application. Sends a confirmation email. |
| `GET` | `/applications` | `X-ROLE: ADMIN` | *None* | Retrieves all candidate applications (Admin restricted). |
| `GET` | `/jobPost/{postId}/applications`| `X-ROLE: ADMIN` | *None* | Retrieves applications matching a specific job (Admin restricted). |
| `PUT` | `/applications/{id}/status` | `X-ROLE: ADMIN` | `{ "status": "..." }` | Updates application status. Triggers email update to candidate. |

---

## ⚙️ Configuration & Environment

### Backend Configurations
Modify options in [`Backend-SpringBoot/src/main/resources/application.properties`](file:///c:/Users/asus/Downloads/HireMe-Main/HireMe-main/Backend-SpringBoot/src/main/resources/application.properties) or set corresponding Environment Variables:

*   **Database Configs**:
    *   `spring.datasource.url`: Database host URL. Defaults to MySQL running at `jdbc:mysql://localhost:3306/hireme`.
    *   `spring.datasource.username` & `spring.datasource.password`: MySQL credentials.
*   **Mail Configs (Required for emails)**:
    *   `spring.mail.username`: Sender email (e.g. Gmail).
    *   `spring.mail.password`: Gmail App Password (not the account password).
    *   `spring.mail.host` / `spring.mail.port`: Outgoing mail settings. Defaults to Gmail's SMTP server on port `587`.
*   **CORS Config**:
    *   `cors.allowed.origins`: Allowed clients. Defaults to `http://localhost:3000,http://localhost:3001`.

### Frontend Configurations
Configure [`Frontend-React/src/config.js`](file:///c:/Users/asus/Downloads/HireMe-Main/HireMe-main/Frontend-React/src/config.js):
*   `REACT_APP_API_BASE_URL`: Endpoint of the Spring Boot REST server. Defaults to `http://localhost:8080`.

---

## 🚀 Setup & Execution Guide

### Prerequisites
Before running, install:
1.  **Java JDK 21** or higher.
2.  **Node.js** (includes npm v18+).
3.  **MySQL Server**.

---

### Step 1: Initialize Database
1.  Open MySQL CLI or your administration panel (like phpMyAdmin/DBeaver/MySQL Workbench).
2.  Create the database:
    ```sql
    CREATE DATABASE hireme;
    ```
    *(Note: If you run the Spring Boot app, it will attempt to automatically create the database if it doesn't exist, using JDBC URL config parameters).*

---

### Step 2: Launch Backend
1.  Navigate into the backend project folder:
    ```cmd
    cd Backend-SpringBoot
    ```
2.  Configure your database credentials in `src/main/resources/application.properties`. If you want to use the email sending feature, supply your `spring.mail.username` and `spring.mail.password` credentials as well.
3.  Build and run using the Maven Wrapper:
    ```cmd
    ./mvnw spring-boot:run
    ```
4.  The server starts at [http://localhost:8080](http://localhost:8080).
5.  **Optional (Seed Data)**: Populate your fresh database by accessing the seed endpoint via a browser or postman:
    [http://localhost:8080/load](http://localhost:8080/load)

---

### Step 3: Run Frontend
1.  Open a new terminal window/command prompt.
2.  Navigate to the frontend folder:
    ```cmd
    cd Frontend-React
    ```
3.  Install dependencies:
    ```cmd
    npm install
    ```
4.  Launch the React local development server:
    ```cmd
    npm start
    ```
5.  Your browser automatically opens to [http://localhost:3000](http://localhost:3000).

---

## 🔒 Credentials & Testing

### Seeding Accounts
To try features out, register new users using the UI or sign up as:
1.  **Admin Account**: Select `ADMIN` role from the dropdown when registering to access dashboard configurations, add/edit jobs, and view candidate applications.
2.  **Candidate Account**: Select `USER` role from the dropdown when registering to search jobs, track countdown timers, and apply for roles.
