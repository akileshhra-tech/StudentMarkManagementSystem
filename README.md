# Student Mark Management System

## 1. Key Features

- Interactive dashboard for managing student marks.
- Add new student records.
- View all student records.
- Search students using Student ID.
- Update existing student details and marks.
- Delete student records with confirmation.
- Store student information in a MySQL database.
- Manage marks for different subjects.
- Display student names, subjects, marks and exam dates.
- REST API integration for student mark management.

## 2. Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java, Spring Boot |
| Database | MySQL |
| ORM | Spring Data JPA / Hibernate |
| Build Tool | Maven |
| IDE | Eclipse / Spring Tools |
| Version Control | Git and GitHub |
| Java Version | Java 17 |

## 3. Project Architecture

The application follows a layered architecture:

- **Presentation Layer:** Displays the user interface and accepts user input.
- **Controller Layer:** Handles incoming HTTP requests.
- **Service Layer:** Processes student mark management operations.
- **Repository Layer:** Communicates with the database using Spring Data JPA.
- **Entity Layer:** Represents student mark records.
- **Database Layer:** MySQL stores student information and marks.

## 4. Database Setup

### Prerequisites

- JDK 17 or later
- MySQL 8
- Eclipse IDE or Spring Tools
- Maven

### Create the Database

Start MySQL and execute:

```sql
CREATE DATABASE student_marks_db;
```

### Configure Database Connection

Configure the database connection in `src/main/resources/application.properties`.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_marks_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC

spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

**Security:** Do not upload actual database passwords or other secrets to GitHub.

## 5. How to Run the Project Locally

1. Install JDK 17 or later and MySQL.
2. Clone the GitHub repository:

```bash
git clone https://github.com/akileshhra-tech/StudentMarkManagementSystem.git
```

3. Open Eclipse or Spring Tools.
4. Select **File → Import → Maven → Existing Maven Projects**.
5. Select the cloned project folder and click Finish.
6. Configure the MySQL database connection.
7. Make sure MySQL Server is running.
8. Locate the main Spring Boot application class:

`StudentMarkManagementApplication.java`

9. Right-click and select **Run As → Spring Boot App**.
10. Open the application in your browser:

**http://localhost:8080**

## 6. Built-in Validations and Operations

- Users can add student details.
- Student records are stored in the database.
- Users can view all student records.
- Students can be searched using their Student ID.
- Existing student details can be updated.
- Student records can be deleted.
- The application handles student names, subjects, marks and exam dates.
- REST API operations are used to manage student information.

## 7. REST API Endpoints

Base URL: `/api/v1/marks`

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Add student | POST | `/api/v1/marks` |
| View all students | GET | `/api/v1/marks` |
| Get student by ID | GET | `/api/v1/marks/{id}` |
| Update student | PUT | `/api/v1/marks/{id}` |
| Delete student | DELETE | `/api/v1/marks/{id}` |

Note: These endpoint paths should be checked against the actual controller implementation.

## 8. Live Demo

**Deployed Application:** https://student-mark-management-fa2w.onrender.com?utm_source=chatgpt.com

**GitHub Repository:** https://github.com/akileshhra-tech/StudentMarkManagementSystem

## 9. Screenshots

1. Home Page
2. Add Student Page
3. View All Students
4. Search Student
5. Update Student
6. Delete Student

Add your actual screenshots inside the `screenshots/` folder.

## 10. Project Resources

- **Frontend files:** HTML, CSS and JavaScript.
- **Backend files:** Java and Spring Boot source code.
- **Database configuration:** `src/main/resources/application.properties`
- **Maven configuration:** `pom.xml`
- **Static web page:** `src/main/resources/static/index.html`
- **Screenshots:** `screenshots/`

## 11. Author Details

**Name:** AKILESH H R

**USN / Roll Number:** 4AL24CS019

















## Add Student
<img width="1280" height="832" alt="image1" src="https://github.com/user-attachments/assets/2cec180c-eae4-4f53-9866-ba771f0b4169" />

## View Student
<img width="1280" height="832" alt="image2" src="https://github.com/user-attachments/assets/c1984588-1e83-4323-9db5-49624ac151d4" />

## Delete Student
<img width="1280" height="832" alt="image3" src="https://github.com/user-attachments/assets/53027dbc-e31d-4c12-8a55-dfa8193371c1" />

## Search Studend
<img width="1280" height="832" alt="image4" src="https://github.com/user-attachments/assets/6eced29c-a20f-498b-8c89-c02522898c56" />

<img width="1280" height="832" alt="image5" src="https://github.com/user-attachments/assets/cf261069-2c79-4280-9363-872dfe9b56d1" />


