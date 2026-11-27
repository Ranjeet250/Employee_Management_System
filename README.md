# Employee Management System

A web application for keeping a simple employee directory. Add, view, update, and remove employee records through a browser-based interface.

## Features

- List employees with their name, email, department, and position
- Add new employee records
- Edit existing records
- Delete records with a confirmation prompt
- Validate required fields and email addresses
- Persist data locally in an H2 database

## Technology

- Java 21
- Spring Boot 4
- Spring MVC and Thymeleaf
- Spring Data JPA
- H2 database
- Maven Wrapper

## Requirements

- Java 21 or later
- Internet access on the first run so Maven can download dependencies

No separate Maven installation is needed; the project includes the Maven Wrapper.

## Run the application

Open PowerShell or Command Prompt in the project folder and run:

```powershell
cd C:\Users\ranje\Downloads\Employee_management_System
.\mvnw.cmd spring-boot:run
```

When the terminal reports that `EmployeeManagementApplication` has started, open [http://localhost:8080](http://localhost:8080).

To stop the application, press `Ctrl+C` in the terminal. If startup reports that port 8080 is already in use, stop the other application using that port or configure this application to use a different port.

## Run tests

From the project folder, run:

```powershell
.\mvnw.cmd test
```

## Data storage

Employee records are stored in the local H2 database under the `data` folder. The database is configured to persist between application runs.

The H2 browser console is available at [http://localhost:8080/h2-console](http://localhost:8080/h2-console) while the application is running. Use these connection details:

| Setting | Value |
| --- | --- |
| JDBC URL | `jdbc:h2:file:./data/employees` |
| User name | `sa` |
| Password | *(leave blank)* |

## Project layout

```text
src/
├── main/
│   ├── java/com/example/employeemanagement/
│   │   ├── controller/   # Web routes and form handling
│   │   ├── model/        # Employee entity and validation rules
│   │   ├── repository/   # Database access
│   │   └── service/      # Employee operations
│   └── resources/
│       ├── static/       # CSS
│       ├── templates/    # Thymeleaf pages
│       └── application.properties
└── test/
    └── java/             # Application tests
```
