# Senior Developer Exercise: Patient Portal MVP

## Theme & Overview

This exercise is to build a Minimal Viable Product (MVP) for a secure **Patient Portal**. A patient should be able to view their list of medical providers and the details of their past appointments.

**Focus:** This task is designed to evaluate architectural choices, security implementation, code structure, and overall design patterns. Completing the core requirements is the goal, but the approach and code quality are the primary evaluation criteria.

**Estimated Time Commitment:** ~20-25 hours (approx. 1 week of extra work).

## Tech Stack

*   **Backend:** C#, ASP.NET Core Web API, Entity Framework Core (Code-First)
*   **Database:** SQL Server (or SQLite for easier setup)
*   **Frontend:** React with TypeScript
*   **Testing:** xUnit or NUnit (backend unit tests)

## Core Requirements

### Backend (C# Web API)

1.  **Data Models:** Create at least two main entities:
    *   `Patient` with `Id`, `FirstName`, `LastName`, `DateOfBirth`, and a list of `Appointments`.
    *   `Appointment` with `Id`, `PatientId`, `ProviderName`, `AppointmentDate`, `Reason`, `Diagnosis` (nullable), and `Status`.
2.  **API Endpoints:**
    *   `GET /api/patients/{patientId}` - Retrieves basic patient information.
    *   `GET /api/patients/{patientId}/appointments` - Retrieves a list of the patient's appointments.
    *   `GET /api/patients/{patientId}/appointments/{appointmentId}` - Retrieves details for a specific appointment.
3.  **Data Access:** Use Entity Framework Core with Code-First migrations to generate the database schema. Seed the database with sample data for at least 2 patients.

### Frontend (React + TypeScript)

1.  **Simulated Login:** A simple login page with a dropdown to select a patient user (e.g., "John Doe (ID: 1)"). No real authentication is required.
2.  **Dashboard:** Upon "login," display a dashboard that welcomes the patient by name.
3.  **Appointment List:** A page to view a paginated list of appointments, showing at least Date, Provider, and Reason.
4.  **Appointment Detail:** A page/dialog to view the detailed notes of a specific selected appointment, including Diagnosis.

### Security & Authorization

*   The frontend must pass the selected `PatientId` (e.g., from the login dropdown) in a custom HTTP header (like `X-Patient-ID`) with every API request.
*   The backend **must authorize** every request by validating that the `{patientId}` from any route parameter **exactly matches** the `PatientId` extracted from the `X-Patient-ID` header. A patient must only be able to see their own data.

## Evaluation Criteria

We will be looking for demonstration of senior-level skills in these areas:

1.  **Security:** Implementation of the authorization check (e.g., Authorization Filter, Custom Middleware), input validation, and SQL injection prevention.
2.  **Architecture:** Clean separation of concerns (Controllers, Services, Data Access Layer), proper use of Dependency Injection, and appropriate design patterns.
3.  **Data Handling:** Use of DTOs (Data Transfer Objects) to separate API contracts from entity models. Efficient database queries using `.Select()` and projections to avoid serializing unnecessary data.
4.  **Error Handling:** A consistent global exception handling strategy and standardized API response formats.
5.  **Testing:** Unit tests for core backend logic (e.g., service layer, authorization logic). An integration test for a key endpoint is a bonus.
6.  **Code Quality:** Meaningful commit history, clear naming conventions, and well-structured, readable code.

## Getting Started & Submission

1.  **Setup:** Create a new solution with an ASP.NET Core Web API project and a React project.
2.  **Database:** Configure your connection string and run EF Core migrations to create the database.
3.  **Seed Data:** Implement a data seed to populate the database with sample patients and appointments.
4.  **Delivery:** Please provide a link to a **private GitHub repository** containing your complete solution.

## Bonus Points (Optional)

*   **Caching:** Implement caching (e.g., in-memory) for the `GET /api/patients/{patientId}` endpoint.
*   **Pagination:** Implement server-side pagination on the appointment list endpoint.
*   **API Versioning:** Add versioning to your API endpoints.
*   **Docker:** Provide a `Dockerfile` or `docker-compose.yml` to run the application.

## Documentation

Please include a `README.md` (in your repo) that explains:
*   How to build and run your application.
*   **Your architectural choices and reasoning** (Why did you structure the code the way you did?).
*   Any assumptions you made or shortcuts taken due to time constraints.

Good luck! We are excited to see your solution.
