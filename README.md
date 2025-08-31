
# HomeService Spring Boot Project

This is a Spring Boot application developed as a final project for the SDA course. The project is a Home Service platform that connects users with service providers (such as plumbers, electricians, etc.), allowing users to request services, view provider profiles, and give feedback.

## Features

- User registration and login
- Service provider registration and login
- Browse and request home services (plumbing, electrical, maintenance, etc.)
- Service request management for users and providers
- Feedback and rating system for completed services
- Admin and user dashboards
- Responsive web UI using Thymeleaf and Bootstrap

## Technologies Used

- Java 17
- Spring Boot 3.2.6
- Spring Data JPA
- Spring Web MVC
- Thymeleaf
- MySQL
- Bootstrap, Font Awesome

## Project Structure

```
src/main/java/com/example/Project/
  ├── Beans/                # Entity classes (User, ServiceProvider, ServiceRequest, Feedback)
  ├── controller/           # Main controller for handling web requests
  ├── Repository/           # Spring Data JPA repositories
  └── service/              # Service layer for business logic
src/main/resources/
  ├── templates/            # Thymeleaf HTML templates
  └── static/               # Static assets (CSS, JS, images)
```

## Getting Started

### Prerequisites
- Java 17+
- Maven
- MySQL

### Setup
1. **Clone the repository:**
	```
	git clone <repo-url>
	cd HomeService-SpringBoot-Project
	```
2. **Configure the database:**
	- Create a MySQL database named `sda` (or update the name in `src/main/resources/application.properties`).
	- Update your MySQL username and password in `application.properties`:
	  ```
	  spring.datasource.username=YOUR_USERNAME
	  spring.datasource.password=YOUR_PASSWORD
	  ```
3. **Build and run the project:**
	```
	./mvnw spring-boot:run
	```
	or on Windows:
	```
	mvnw.cmd spring-boot:run
	```

4. **Access the application:**
	- Open [http://localhost:8081](http://localhost:8081) in your browser.

## Main Modules

- **User Management:** Register, login, view profile, and manage service requests.
- **Service Provider Management:** Register, login, manage offered services, view and respond to requests.
- **Service Requests:** Users can create, view, and track requests. Providers can accept and update status.
- **Feedback System:** Users can leave feedback and ratings for providers after service completion.

## Folder Overview

- `Beans/` - JPA entities: `User`, `ServiceProvider`, `ServiceRequest`, `Feedback`
- `controller/` - Main controller (`Maincontroll.java`) for routing and business logic
- `Repository/` - Spring Data repositories for CRUD operations
- `service/` - Service classes for business logic
- `resources/templates/` - Thymeleaf HTML templates for UI
- `resources/static/` - CSS, JS, images

