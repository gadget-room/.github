# Gadget Room

Gadget Room is a full-stack e-commerce platform for an online phone store, built around product discovery, secure authentication, shopping cart workflows, order processing, admin management, image storage, and a responsive client experience.

The project is developed as a serious team-based engineering initiative with a focus on clean backend architecture, modern frontend development, secure API design, production-oriented infrastructure, automated testing, and maintainable collaboration workflows.

## Engineering Focus

- Java and Spring Boot backend development
- REST API design with clear service boundaries
- Secure authentication with JWT access and refresh tokens
- Role-based authorization for customer and admin workflows
- Product catalog, filtering, sorting, pagination, and brand discovery
- Shopping cart and order management workflows
- Admin dashboard API for products, orders, customers, and analytics
- Image upload, storage, metadata handling, and binary file serving
- PostgreSQL persistence with Flyway database migrations
- Redis-based token revocation and state management
- Dockerized local and production-like environments
- CI/CD pipelines, automated testing, and code coverage quality gates
- Responsive React frontend with API integration
- Team-based development with pull requests, code review, and issue-driven work

## Platform Architecture

Gadget Room is currently structured as a full-stack application with a dedicated backend API and a dedicated frontend client.

The backend is built as a production-ready Spring Boot REST API with separated layers for controllers, services, repositories, DTOs, validation, security, storage, and infrastructure concerns.

The frontend is built as a modern React application focused on responsive user experience, product browsing, filtering, cart interactions, wishlist functionality, authentication flows, and communication with the backend API.

Core domains include:

- Identity and authentication
- User account management
- Product catalog
- Product images and storage
- Filtering, sorting, and search
- Shopping cart
- Wishlist
- Order creation and order history
- Delivery and payment details validation
- Admin product management
- Admin order management
- Customer management
- Email notifications
- API documentation and QA workflows

## Repository Structure

| Repository | Purpose |
|---|---|
| `backend` | Spring Boot REST API for authentication, catalog, cart, orders, admin workflows, image storage, email notifications, database migrations, testing, and CI quality gates |
| `web-gadget-room` | React frontend for the online phone store, including product listing, search, filtering, cart, wishlist, authentication, responsive UI, and backend API integration |

## Backend Highlights

- Authentication with registration, login, access tokens, refresh tokens, token revocation, and password reset flow
- Product catalog with listing, details, filtering, sorting, pagination, and brand discovery
- Authenticated shopping cart with add, remove, clear, and total recalculation operations
- Order creation with customer order history, delivery details, and payment details validation
- Admin API for product, order, customer, and dashboard-related workflows
- Product image upload and serving through MinIO object storage
- Email notifications for order-related workflows
- PostgreSQL database managed with Flyway migrations
- Redis integration for revoked JWT tokens
- OpenAPI documentation for local and development usage
- Docker and Docker Compose for reproducible environments
- Unit and integration testing with JUnit, Mockito, Testcontainers, and JaCoCo coverage checks

## Frontend Highlights

- Product cards and product listing pages
- Search and filtering functionality
- Cart and wishlist interactions
- User registration and authentication through the backend API
- Responsive design for desktop and mobile devices
- Async API request handling
- State management with Redux Toolkit
- Vite-based development setup
- Clean UI structure with React, TypeScript/JavaScript, HTML, CSS, and SCSS

## Tech Stack

### Backend

`Java 21` | `Spring Boot` | `Spring Security` | `Spring Data JPA` | `PostgreSQL` | `Flyway` | `Redis` | `MinIO` | `JWT` | `MapStruct` | `Lombok` | `Docker` | `JUnit 5` | `Mockito` | `Testcontainers` | `JaCoCo` | `OpenAPI`

### Frontend

`React` | `Redux Toolkit` | `Vite` | `Axios / Fetch` | `HTML` | `CSS` | `SCSS` | `Responsive Design`

## Development Principles

- Build real product workflows instead of isolated demo features
- Keep backend layers separated and easy to test
- Prefer readable, maintainable, and reviewable code
- Use DTOs, validation, mappers, and service boundaries intentionally
- Keep database changes explicit through migrations
- Protect sensitive workflows with authentication, authorization, and rate-limiting where needed
- Maintain frontend and backend as separate but connected applications
- Use pull requests and code review as part of the team workflow
- Treat documentation, QA, and local setup as part of the engineering process
- Improve the platform step by step toward production readiness

## Current Status

Gadget Room is under active development.

The current focus is on stabilizing the core e-commerce flow, improving backend production readiness, connecting frontend features with the API, polishing user and admin workflows, strengthening tests, and preparing the project for a clean public release.

The latest backend development is maintained on the `develop` branch, while the frontend development is maintained on the `dev` branch.
