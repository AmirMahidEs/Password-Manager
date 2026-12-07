# Security Architecture & Threat Model

## 1. Security Objectives

Security is a core design requirement of Vault.

The main objectives are:

- Protecting user authentication credentials.
- Protecting vault encryption keys.
- Preventing unauthorized access to vault data.
- Maintaining isolation between user accounts.
- Protecting sensitive information from backend exposure.

The project follows a defense-in-depth approach.

## 2. Zero-Knowledge-Oriented Architecture

Vault aims to follow a zero-knowledge-oriented architecture.

Sensitive vault data is encrypted on the client before being transmitted to the backend.

```text
Browser
  |
  | Plaintext Vault Data
  v
Crypto Engine
  |
  | Encryption
  v
Encrypted Payload
  |
  | HTTPS
  v
Backend
  |
  | Store Ciphertext
  v
Database
```

The backend should store and manage encrypted vault data without having access to its plaintext contents or encryption keys.

HTTPS protects data during transmission, while client-side encryption is intended to protect sensitive content from backend access.

## 3. Security Boundaries

The system has three primary trust zones.

### 3.1 Client Trust Zone — Browser

The browser handles:

- Plaintext vault data.
- Master password during unlocking.
- Cryptographic keys during an active session.
- Encryption and decryption operations.

The browser must be treated as a potentially vulnerable environment because of XSS, malicious extensions, and compromised devices.

### 3.2 Server Trust Zone — Backend

The backend handles:

- User authentication.
- JWT validation.
- Authorization.
- Business logic.
- Encrypted vault payloads.

The backend must not receive plaintext vault contents or encryption keys.

All client-provided data must be considered untrusted and validated.

### 3.3 Database Trust Zone — PostgreSQL

The database stores:

- User account records.
- Encrypted vault data.
- Encryption metadata.
- Refresh token records.
- Device records.
- Audit logs.

Database access must be restricted to authorized backend operations.

### Trust Boundary Diagram

```text
+-----------------------------+
|       Client Trust Zone     |
|                             |
| Browser                     |
| - Plaintext Vault Data      |
| - Master Password           |
| - Encryption Keys           |
| - Crypto Engine             |
+--------------+--------------+
               |
        Trust Boundary
       HTTPS / API / Auth
               |
+--------------v--------------+
|       Server Trust Zone     |
|                             |
| Backend                     |
| - Authentication            |
| - Authorization             |
| - Business Logic            |
| - Encrypted Payloads        |
+--------------+--------------+
               |
       Database Boundary
               |
+--------------v--------------+
|       Database Zone         |
|                             |
| PostgreSQL                  |
| - User Records              |
| - Token Records             |
| - Encrypted Vault Items     |
+-----------------------------+
```

## 4. Threat Modeling

Threat modeling identifies potential attackers, valuable assets, attack paths, and security controls.

### 4.1 Protected Assets

- User account credentials.
- Master password.
- Vault encryption keys.
- Plaintext vault contents.
- Authentication tokens.
- User account data.

### 4.2 Potential Threats

| Threat                  | Potential Impact                                | Planned Mitigation                                         |
| ----------------------- | ----------------------------------------------- | ---------------------------------------------------------- |
| XSS                     | Access to plaintext or cryptographic operations | CSP, safe DOM handling, dependency control                 |
| CSRF                    | Unauthorized authenticated requests             | SameSite cookies, CSRF tokens, Origin validation           |
| Brute Force             | Password guessing                               | Argon2id, rate limiting                                    |
| Token Theft             | Account impersonation                           | Secure token handling, rotation, revocation                |
| Unauthorized API Access | Access to another user's data                   | Server-side authorization and ownership checks             |
| Database Compromise     | Exposure of stored information                  | Client-side encryption, restricted database access         |
| Device Compromise       | Exposure of decrypted data                      | Auto-lock, reduced key lifetime                            |
| Supply Chain Attack     | Malicious code execution                        | Dependency auditing and controlled updates                 |
| Replay Attack           | Reuse of previously valid operations            | Token rotation, expiration, operation-specific protections |

### 4.3 STRIDE Threat Classification

STRIDE provides six categories for analyzing security threats.

| Category               | Meaning                           | Example                               |
| ---------------------- | --------------------------------- | ------------------------------------- |
| Spoofing               | Identity impersonation            | Stolen access token                   |
| Tampering              | Unauthorized data modification    | Modifying a vault item                |
| Repudiation            | Denying an action                 | Denying a sensitive account operation |
| Information Disclosure | Unauthorized information exposure | Database data exposure                |
| Denial of Service      | Making a service unavailable      | Excessive API requests                |
| Elevation of Privilege | Gaining unauthorized permissions  | Accessing another user's vault        |

### 4.4 Example Threat Analysis

**Threat: Unauthorized Vault Access**

Scenario:

An authenticated user attempts to access a vault belonging to another user.

Potential impact:

Unauthorized access to another user's encrypted data.

Planned controls:

- Validate the authenticated user on every protected request.
- Verify resource ownership in the backend.
- Never trust client-provided user or vault ownership information.
- Apply authorization checks in the service layer.

## 5. Cryptographic Approach

The proposed cryptographic components are:

| Component              | Proposed Approach |
| ---------------------- | ----------------- |
| Key Derivation         | Argon2id          |
| Data Encryption        | AES-256-GCM       |
| Key Hierarchy          | KEK / DEK         |
| Encryption Environment | Browser           |
| Cryptographic API      | Web Crypto API    |

### Proposed Key Hierarchy

```text
Master Password + Salt
          |
          v
       Argon2id
          |
          v
          KEK
          |
          v
      Unwrap DEK
          |
          v
 Encrypt / Decrypt Vault Data
```

- Master Password: Used to derive a key for vault unlocking.
- Salt: A unique random value used during key derivation.
- KEK: Key Encryption Key, used to protect the data encryption key.
- DEK: Data Encryption Key, used to encrypt vault contents.

The exact authentication and recovery design must be defined separately. In particular, account authentication and vault unlocking must not be assumed to be the same operation.

## 6. Authentication Security

Planned mechanisms include:

- Short-lived access tokens.
- Refresh token rotation.
- Refresh token revocation.
- Refresh token reuse detection.
- Secure HttpOnly cookies where applicable.
- Login rate limiting.
- Device-associated sessions.

JWT validation establishes the authenticated identity, but authorization must still be checked for every protected resource.

## 7. Known Security Limitations

Client-side encryption does not protect against every attack.

Examples:

- Active XSS may access plaintext data or invoke cryptographic operations.
- Malware may compromise the user's device.
- Malicious browser extensions may access sensitive information.
- Compromised application dependencies may execute malicious code.
- A compromised client may expose information before encryption.

Security controls reduce risk but do not guarantee absolute protection.

## 8. Security Validation

Security must be considered throughout development.

Planned validation includes:

- Authentication and authorization tests.
- Input validation tests.
- XSS and CSRF security checks.
- Token lifecycle tests.
- Cryptographic implementation tests.
- Dependency security reviews.
- Access isolation tests.

An independent security review will be required before using the application to store real sensitive credentials.

## 9. Current Status

This document describes the proposed security architecture and initial threat model. Security controls are not considered implemented until they have been developed and tested.
