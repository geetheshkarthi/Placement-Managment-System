# 🎓 Placement Management System

![Node.js](https://img.shields.io/badge/Node.js-18.x-green.svg) ![Express.js](https://img.shields.io/badge/Express.js-5.x-blue.svg) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14.x-blue.svg) ![EJS](https://img.shields.io/badge/Templating-EJS-red.svg) ![License](https://img.shields.io/badge/License-ISC-yellow.svg)

A robust, full-stack web application designed to streamline and automate the campus placement process. This platform serves as a central hub for **Students**, **Companies**, and **Administrators**, simplifying everything from registration and job applications to placement tracking and data exportation.


---

## ✨ Key Features

This application provides a tailored experience for each user role, ensuring efficient interaction and data management.

### 🧑‍🎓 For Students
* **Secure Authentication**: Secure sign-up and login with password hashing.
* **Profile Management**: Create and update personal and academic details.
* **Resume Uploader**: Easily upload and manage resumes (PDF, DOCX).
* **Company Listings**: View a comprehensive list of registered companies and their job profiles.
* **Seamless Applications**: Apply to multiple companies with a single click.
* **Real-time Tracking**: Monitor the status of job applications in real-time.
* **Placement Status**: View final placement offers and details.

### 🏢 For Companies
* **Secure Registration**: Companies can register and log in to the portal securely.
* **Company Dashboard**: A central dashboard to view and manage applications.
* **Applicant Tracking**: Access a list of all students who have applied.
* **Resume Access**: View and download applicant resumes directly.
* **Update Application Status**: Easily update the status of applications (e.g., Accepted, Rejected).

### 👨‍💼 For Administrators
* **Admin Dashboard**: A powerful dashboard with a complete overview of the placement drive.
* **Comprehensive Views**: View all registered students, companies, and their applications.
* **Placement Management**: Mark students as "Placed" once an offer is accepted.
* **Data Export**: Export critical data (students, applications, placements) to CSV files for reporting and analysis.
* **Secure Admin Login**: Protected routes and a separate login for administrators.

---

## 💻 Tech Stack & Dependencies

This project is built with modern, efficient, and scalable technologies.

* **Backend**: Node.js, Express.js
* **Database**: PostgreSQL
* **Templating Engine**: EJS (Embedded JavaScript)
* **Authentication**: `bcrypt` for password hashing, `express-session` for session management.
* **File Handling**: `multer` for handling multipart/form-data (resume uploads).
* **Data Utilities**: `json2csv` for converting JSON data to CSV format.

---

## 📂 Project Structure

The codebase is organized logically to ensure maintainability and scalability.

```
/PROJECT_ROOT
├── node_modules/       # Project dependencies
├── public/             # Static assets (HTML, CSS for login/register pages)
│   ├── admin_login.html
│   ├── company_login.html
│   └── ...
├── uploads/            # Directory for storing uploaded resumes
├── views/              # EJS template files for dynamic rendering
│   ├── admin_dashboard.ejs
│   ├── student_dashboard.ejs
│   └── ...
├── db.js               # PostgreSQL database connection configuration
├── server.js           # Main application logic, server, and routes
├── package.json        # Project metadata and dependencies
└── README.md           # You are here!
```

---

## 🚀 Getting Started

Follow these steps to set up and run the project locally.

### Prerequisites

* **Node.js**: Version 18.x or higher.
* **npm**: Included with Node.js.
* **PostgreSQL**: A running instance of a PostgreSQL server.

### 1. Clone the Repository

```bash
git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
cd your-repository-name
```

### 2. Install Dependencies

Install all the required npm packages.
```bash
npm install
```

### 3. Database Setup

You need to set up your PostgreSQL database.

1.  Connect to your PostgreSQL instance and create a new database.
    ```sql
    CREATE DATABASE postgres; -- Or your preferred database name
    ```
2.  Connect to your new database and run the following SQL scripts to create the necessary tables.

    ```sql
    -- Students Table
    CREATE TABLE Student (
        student_id SERIAL PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        email VARCHAR(100) UNIQUE NOT NULL,
        department VARCHAR(100),
        cgpa DECIMAL(3, 2),
        password VARCHAR(255) NOT NULL
    );

    -- Companies Table
    CREATE TABLE Company (
        company_id SERIAL PRIMARY KEY,
        name VARCHAR(100) UNIQUE NOT NULL,
        role_offered VARCHAR(100),
        package VARCHAR(50),
        eligibility_criteria TEXT,
        password VARCHAR(255) NOT NULL
    );

    -- Resume Table
    CREATE TABLE Resume (
        resume_id SERIAL PRIMARY KEY,
        student_id INT UNIQUE REFERENCES Student(student_id),
        file_path VARCHAR(255) NOT NULL
    );

    -- Applications Table
    CREATE TABLE Application (
        application_id SERIAL PRIMARY KEY,
        student_id INT REFERENCES Student(student_id),
        company_id INT REFERENCES Company(company_id),
        status VARCHAR(50) DEFAULT 'Pending'
    );

    -- Placements Table
    CREATE TABLE Placement (
        placement_id SERIAL PRIMARY KEY,
        student_id INT UNIQUE REFERENCES Student(student_id),
        company_id INT REFERENCES Company(company_id),
        date_of_offer DATE NOT NULL
    );

    -- Admin Table
    CREATE TABLE Admin (
        admin_id SERIAL PRIMARY KEY,
        username VARCHAR(50) UNIQUE NOT NULL,
        password VARCHAR(255) NOT NULL
    );
    ```

### 4. Configure Database Connection

Open the `db.js` file and update the connection details to match your PostgreSQL configuration.

```javascript
// db.js
const { Pool } = require('pg');

const pool = new Pool({
    user: 'your_postgres_username',
    host: 'localhost',
    database: 'your_database_name',
    password: 'your_password',
    port: 5432,
});

module.exports = pool;
```
**Pro Tip**: For better security, consider using environment variables (e.g., with a `.env` file and the `dotenv` package) instead of hardcoding credentials.

### 5. Run the Application

Start the server using the `start` script defined in `package.json`.
```bash
npm start
```
Your application should now be running at `http://localhost:3000`. 🎉

---

## 📜 API Routes Overview

Here are the primary routes that power the application:

| Method | Route                       | Description                                         | User Role  |
|--------|-----------------------------|-----------------------------------------------------|------------|
| POST   | `/register`                 | Registers a new student.                            | Student    |
| POST   | `/login`                    | Logs in a student.                                  | Student    |
| GET    | `/dashboard`                | Renders the student dashboard.                      | Student    |
| POST   | `/upload-resume`            | Uploads a student's resume file.                    | Student    |
| GET    | `/companies`                | Lists all available companies.                      | Student    |
| GET    | `/apply/:id`                | Submits an application to a company.                | Student    |
| POST   | `/company_register`         | Registers a new company.                            | Company    |
| POST   | `/company_login`            | Logs in a company representative.                   | Company    |
| GET    | `/company_dashboard`        | Renders the company's dashboard.                    | Company    |
| GET    | `/company_applications`     | Shows all student applications for the company.     | Company    |
| POST   | `/admin_login`              | Logs in an administrator.                           | Admin      |
| GET    | `/admin`                    | Renders the main admin dashboard.                   | Admin      |
| POST   | `/admin/mark_placement`     | Marks a student as placed with a company.           | Admin      |
| GET    | `/admin/export/:type`       | Exports data (students, apps, placements) to CSV.   | Admin      |


---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 📄 License

This project is licensed under the **ISC License**. See the `LICENSE` file for more details.

```
