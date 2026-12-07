# System Architecture

## 1. Overview

Vault is a full-stack SaaS password manager designed to securely store and manage users' credentials.

The application follows a **Modular Monolith** architecture. Its main components are:

- Frontend
- Backend
- Database
- External Services (when required)

The frontend is responsible for user interactions and client-side cryptographic operations. The backend manages authentication, authorization, business logic, and data persistence.

Sensitive vault data is intended to be encrypted on the client before being transmitted to the backend.

## 2. Functional Requirements

Functional requirements describe what the system must do.

### 2.1 Authentication

- User registration.
- User login and logout.
- Access token renewal.
- Account password management.
- Device and session management.

### 2.2 Vault Management

- Create and access a vault.
- Lock and unlock a vault.
- Create, read, update, and delete vault items.
- Support different item types:
  - Credentials
  - Secure notes
  - Payment cards
- Search and organize vault items.

### 2.3 Password Generator

- Generate random passwords.
- Configure password length.
- Include or exclude uppercase and lowercase letters.
- Include numbers and special characters.

### 2.4 Security Features

- Automatic vault locking.
- Password strength assessment.
- Detection of reused passwords.
- Device and session management.

These requirements describe the intended product behavior and may evolve during development.

## 3. Non-Functional Requirements

Non-functional requirements define how well the system should operate.

| Category        | Requirement                                                         |
| --------------- | ------------------------------------------------------------------- |
| Security        | Sensitive vault data must not be stored as plaintext on the backend |
| Performance     | Common operations should have reasonable response times             |
| Scalability     | The architecture should support increasing numbers of users         |
| Availability    | The service should remain accessible and recover from failures      |
| Maintainability | Modules should have clear responsibilities                          |
| Reliability     | Failures should not cause unintended data loss                      |
| Compatibility   | Support modern browsers                                             |

Additional security and reliability goals:

- Encryption and decryption should happen on the client.
- Encryption keys must not be transmitted to the backend.
- User data must be isolated through server-side authorization.
- Sensitive operations should be protected against replay and tampering where applicable.
- Network failures should not result in inconsistent or incomplete data operations.

## 4. High-Level Architecture

```text
+--------------------------------+
|            Frontend            |
|                                |
| React UI                       |
| Application Logic              |
| API Client                     |
| Crypto Engine                  |
+---------------+----------------+
                |
             HTTPS
                |
          REST API
                |
+---------------v----------------+
|             Backend            |
|                                |
| Routes                         |
| Middleware                     |
| Controllers                    |
| Services                       |
| Data Access Layer              |
+---------------+----------------+
                |
              Prisma
                |
+---------------v----------------+
|            Database            |
|                                |
|           PostgreSQL           |
+--------------------------------+
```

## 5. Frontend Responsibilities

The frontend is responsible for:

- Rendering the user interface.
- Managing application state.
- Handling authentication workflows.
- Communicating with backend APIs.
- Encrypting and decrypting vault data.
- Managing cryptographic keys during the active vault session.

### Crypto Engine

The Crypto Engine is a client-side component responsible for:

- Deriving encryption keys.
- Encrypting vault items.
- Decrypting vault items.
- Managing encryption metadata and versions.

## 6. Backend Architecture

The backend follows a layered structure.

```text
HTTP Request
     |
     v
   Router
     |
     v
 Middleware
     |
     v
 Controller
     |
     v
  Service
     |
     v
 Data Access
     |
     v
 Database
```

| Layer       | Responsibility                                     |
| ----------- | -------------------------------------------------- |
| Router      | Maps HTTP requests to handlers                     |
| Middleware  | Authentication, validation, and request processing |
| Controller  | Handles HTTP input and output                      |
| Service     | Implements business rules                          |
| Data Access | Communicates with the database                     |

### Initial Backend Modules

| Module | Responsibility                            |
| ------ | ----------------------------------------- |
| Auth   | Registration, login, and token management |
| User   | Account management                        |
| Vault  | Vault and encrypted item operations       |
| Device | Registered device management              |
| Audit  | Security-related event records            |

## 7. API Contracts

API contracts define how the frontend and backend communicate.

Each endpoint should specify:

- HTTP method and URL.
- Authentication requirements.
- Request schema.
- Response schema.
- Possible error responses.
- Authorization rules.

### Example: Create Vault Item

`POST /api/v1/vault/items`

Request:

```json
{
  "encryptedPayload": "base64-encoded-ciphertext",
  "cryptoVersion": 1
}
```

Response:

```json
{
  "id": "item-123",
  "createdAt": "2026-12-07T10:00:00Z"
}
```

The frontend encrypts the complete item before sending it to the backend.

### Example: Retrieve Vault Items

`GET /api/v1/vault/items`

Response:

```json
{
  "items": [
    {
      "id": "item-123",
      "encryptedPayload": "base64-encoded-ciphertext",
      "cryptoVersion": 1
    }
  ]
}
```

The frontend decrypts the received payload using the appropriate key.

### Standard Error Responses

| HTTP Status | Meaning                            |
| ----------- | ---------------------------------- |
| 400         | Invalid request                    |
| 401         | Authentication required or invalid |
| 403         | Access denied                      |
| 404         | Resource not found                 |
| 409         | Resource conflict                  |
| 429         | Too many requests                  |
| 500         | Internal server error              |

## 8. Architectural Principles

- Modular Monolith instead of Microservices for the initial version.
- Separation of concerns between application layers.
- REST API for frontend-backend communication.
- Client-side encryption for sensitive vault data.
- Server-side authorization for every protected resource.
- Explicit validation of incoming requests.

## 9. Current Status

This document describes the proposed architecture and requirements. It will be updated as implementation progresses and technical decisions become more concrete.
