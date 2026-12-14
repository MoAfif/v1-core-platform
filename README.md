# Core Platform

A centralized authentication and identity service built with **NestJS**. It serves as the single source of truth for user registration, login, and token verification across multiple integrated applications.

---

## Architecture Overview

Instead of duplicating authentication logic across every application, all client apps and external services delegate identity management to **Core Platform**:

1. **Authentication (`Core Platform`):** Handles user registration, password hashing, credential validation, and issues signed **JWT (JSON Web Tokens)**.
2. **Integration (`External Services`):** Integrated applications validate incoming requests by verifying the JWT issued by Core Platform or calling the user verification endpoint.

---

## Tech Stack

- **Framework:** [NestJS](https://nestjs.com/) (Node.js & TypeScript)
- **Authentication:** JWT (JSON Web Token) & Password Hashing
- **Configuration:** Environment-based config (`.env`)

---

## Planned API Endpoints (`Auth Module`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/auth/register` | Register a new user account | No |
| `POST` | `/auth/login` | Authenticate credentials and receive an access token | No |
| `GET` | `/auth/me` | Verify token and retrieve current authenticated user profile | Yes (Bearer) |

---

## Project Structure

```text
src/
├── auth/               # Centralized authentication module (Controller, Service, DTOs, Guards)
├── app.module.ts       # Root application module
└── main.ts             # Application entry point
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone [https://github.com/your-username/core-platform.git](https://github.com/your-username/core-platform.git)
cd core-platform
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy the example environment file and update the values with your local credentials:

```bash
cp .env.example .env
```

### 4. Run the Application

```bash
# Development mode (watch mode)
npm run start:dev

# Production mode
npm run build
npm run start:prod
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).