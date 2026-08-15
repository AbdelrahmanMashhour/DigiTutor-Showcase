<div align="center">

# DigiTutor

### A real-time e-learning platform for students and instructors

DigiTutor is a full-featured educational platform that supports live and recorded courses, real-time communication, online payments, assignments, grading, and secure role-based access.

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/aspnet/core/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![SignalR](https://img.shields.io/badge/SignalR-Real--time-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/aspnet/core/signalr/)

> The source code is private. This repository is a technical showcase of the product, architecture, and features.

</div>

## About the Project

DigiTutor connects students with instructors through a secure learning environment. Instructors can create and publish courses, schedule live sessions, upload recorded lessons and attachments, create assignments, review submissions, and grade students. Students can discover and purchase courses, join live sessions, communicate with instructors and classmates, submit assignments, rate courses, and track their grades.

The backend was designed as a layered ASP.NET Core application with clear separation between domain models, data access, infrastructure services, and API endpoints.

## Key Features

### Accounts and Security

- Student and instructor registration
- JWT access-token authentication
- Refresh-token lifecycle management
- Role-based authorization
- Email verification codes
- Password recovery and password updates
- Profile and profile-picture management
- Secure sign-out and token revocation

### Course Management

- Live and recorded course types
- Course creation, publishing, and deletion
- Course descriptions, categories, stages, academic years, and terms
- Lesson creation and removal
- Course schedules and learning attachments
- Course search and filtering
- Top-rated and best-selling course discovery
- Student favorites and course ratings

### Assignments and Grading

- Instructor assignment creation
- Student solution uploads
- Attachment management
- Submission review
- Instructor grading
- Student grade retrieval

### Real-Time Experience

- Course-based group chat using SignalR
- Online/offline presence tracking
- WebRTC signaling for live communication
- Course-room participant discovery
- Persistent course messages with pagination

### Payments

- Paymob payment integration
- Course purchase and enrollment workflow
- HMAC-based payment callback validation
- Order tracking and payment confirmation

## User Roles

| Role | Main capabilities |
| --- | --- |
| **Student** | Discover and purchase courses, join course rooms, access lessons, submit assignments, view grades, rate courses, and manage favorites |
| **Instructor** | Create and publish courses, add lessons and attachments, schedule live sessions, create assignments, review solutions, and grade students |

## Technology Stack

- **Language:** C#
- **Framework:** .NET 8 and ASP.NET Core Web API
- **Database:** SQL Server
- **Data access:** Entity Framework Core with lazy-loading proxies
- **Architecture:** Layered Architecture, Repository Pattern, and Unit of Work
- **Authentication:** JWT bearer authentication and refresh tokens
- **Real-time communication:** ASP.NET Core SignalR
- **Live-session signaling:** WebRTC
- **Payments:** Paymob
- **Email:** MailKit and SMTP
- **Mapping:** Mapperly
- **API documentation:** Swagger / OpenAPI
- **Performance:** Brotli and Gzip response compression

## Architecture

```text
Client Applications
       |
       v
ASP.NET Core Web API
  |-- Account and Course Controllers
  |-- JWT Authentication and Role Authorization
  |-- SignalR Chat and WebRTC Signaling Hubs
  |-- Payment and Email Services
       |
       v
Core Layer
  |-- Domain Models
  |-- DTOs and Returned Models
  |-- Repository and Service Interfaces
       |
       v
EF Core Infrastructure
  |-- DbContext and Entity Configuration
  |-- Repository and Unit-of-Work Implementations
  |-- Paymob, Email, Mapping, and Token Services
       |
       v
SQL Server
```

## Solution Structure

```text
Digitutor-Backend-/
|-- Digitutor/                  # API, controllers, hubs, middleware, and configuration
|   |-- Controllers/
|   |-- SignalRHubs/
|   |-- PayingForCourseService/
|   |-- ApplicationStartUp/
|   `-- wwwroot/
|-- RepositoryPattern.Core/     # Domain models, DTOs, enums, and interfaces
|-- RepositoryPattern.EfCore/   # EF Core, repositories, migrations, and services
`-- README.md
```

## Main API Areas

| Area | Responsibilities |
| --- | --- |
| **Account API** | Registration, login, email verification, password recovery, profile updates, token refresh, and sign-out |
| **Course API** | Discovery, course details, publishing, lessons, attachments, assignments, solutions, grades, ratings, and favorites |
| **Chat Hub** | Authenticated real-time messaging inside course groups |
| **WebRTC Hub** | Presence tracking and WebRTC session-description exchange |
| **Payment Service** | Paymob order creation, payment processing, and enrollment confirmation |

## Running the Private Source Locally

### Prerequisites

- .NET 8 SDK
- SQL Server or SQL Server Express
- SMTP credentials
- Paymob test credentials

### Configuration

The application expects the following configuration sections. Keep their values in .NET user secrets or environment variables and never commit production credentials.
