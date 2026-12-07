# Database Schema

## 1. Overview

Vault uses PostgreSQL as its primary relational database.

The database schema is designed to support:

- User accounts.
- Vault ownership.
- Encrypted vault items.
- Device management.
- Refresh token lifecycle.
- Security audit records.

The database stores encrypted vault contents rather than plaintext credentials.

## 2. Initial Entity Relationship Diagram

```text
+-------------+
|    users    |
+-------------+
       |
       | 1:N
       |
       +--------------------+
       |                    |
       v                    v
+-------------+      +----------------+
|   vaults    |      |    devices     |
+-------------+      +----------------+
       |                    |
       | 1:N                | 1:N
       |                    |
       v                    v
+-------------+      +----------------+
| vault_items |      | refresh_tokens |
+-------------+      +----------------+

       users
         |
         | 1:N
         v
    +------------+
    | audit_logs |
    +------------+
```

## 3. Tables

### 3.1 users

Stores account-related information.

| Column        | Type      | Constraints                                                |
| ------------- | --------- | ---------------------------------------------------------- |
| id            | UUID      | Primary Key                                                |
| email         | VARCHAR   | Unique, Not Null                                           |
| password_hash | VARCHAR   | Not Null, if password-based account authentication is used |
| created_at    | TIMESTAMP | Not Null                                                   |
| updated_at    | TIMESTAMP | Not Null                                                   |

**Notes:**

- Email must be unique.
- Account authentication credentials must never be stored as plaintext.
- The account authentication password and vault Master Password are separate concepts in this proposed design.
- The exact authentication and zero-knowledge login protocol remains an architectural decision.

### 3.2 vaults

Stores vault-level information and encryption metadata.

| Column              | Type      | Constraints            |
| ------------------- | --------- | ---------------------- |
| id                  | UUID      | Primary Key            |
| user_id             | UUID      | Foreign Key → users.id |
| encrypted_vault_key | TEXT      | Not Null               |
| kdf_salt            | VARCHAR   | Not Null               |
| kdf_parameters      | JSONB     | Not Null               |
| crypto_version      | INTEGER   | Not Null               |
| created_at          | TIMESTAMP | Not Null               |
| updated_at          | TIMESTAMP | Not Null               |

**Notes:**

- Each vault belongs to a user.
- `encrypted_vault_key` stores the wrapped data encryption key.
- KDF metadata supports future changes to key derivation parameters.
- The database must not contain the plaintext encryption key.

### 3.3 vault_items

Stores encrypted vault items.

| Column            | Type      | Constraints             |
| ----------------- | --------- | ----------------------- |
| id                | UUID      | Primary Key             |
| vault_id          | UUID      | Foreign Key → vaults.id |
| encrypted_payload | TEXT      | Not Null                |
| crypto_version    | INTEGER   | Not Null                |
| created_at        | TIMESTAMP | Not Null                |
| updated_at        | TIMESTAMP | Not Null                |

**Notes:**

- The entire sensitive item object is encrypted on the client.
- The backend does not need to know whether an item represents a credential, secure note, or payment card.
- `crypto_version` supports future encryption format changes.

### 3.4 devices

Stores registered device information.

| Column       | Type      | Constraints            |
| ------------ | --------- | ---------------------- |
| id           | UUID      | Primary Key            |
| user_id      | UUID      | Foreign Key → users.id |
| device_name  | VARCHAR   | Nullable               |
| created_at   | TIMESTAMP | Not Null               |
| last_seen_at | TIMESTAMP | Nullable               |
| revoked_at   | TIMESTAMP | Nullable               |

**Notes:**

- A user can register multiple devices.
- Revoked devices must no longer be authorized to use associated sessions.
- Device metadata should be limited to what the application actually needs.

### 3.5 refresh_tokens

Stores refresh token records and their lifecycle information.

| Column     | Type      | Constraints              |
| ---------- | --------- | ------------------------ |
| id         | UUID      | Primary Key              |
| user_id    | UUID      | Foreign Key → users.id   |
| device_id  | UUID      | Foreign Key → devices.id |
| token_hash | VARCHAR   | Not Null                 |
| family_id  | UUID      | Not Null                 |
| expires_at | TIMESTAMP | Not Null                 |
| revoked_at | TIMESTAMP | Nullable                 |
| created_at | TIMESTAMP | Not Null                 |

**Notes:**

- Raw refresh tokens must not be stored in the database.
- Only a secure hash of each refresh token is stored.
- Token families support refresh token rotation and reuse detection.
- Revoked or expired tokens must not be accepted.

### 3.6 audit_logs

Stores relevant security and account events.

| Column     | Type      | Constraints            |
| ---------- | --------- | ---------------------- |
| id         | UUID      | Primary Key            |
| user_id    | UUID      | Foreign Key → users.id |
| event_type | VARCHAR   | Not Null               |
| metadata   | JSONB     | Nullable               |
| created_at | TIMESTAMP | Not Null               |

**Notes:**

- Audit logs should not contain plaintext passwords, encryption keys, or decrypted vault data.
- Sensitive metadata must be excluded.
- Access to audit records should be restricted.

## 4. Relationships

| Relationship             | Type        |
| ------------------------ | ----------- |
| users → vaults           | One-to-Many |
| vaults → vault_items     | One-to-Many |
| users → devices          | One-to-Many |
| users → refresh_tokens   | One-to-Many |
| devices → refresh_tokens | One-to-Many |
| users → audit_logs       | One-to-Many |

## 5. Constraints and Indexes

Initial database constraints:

- Unique constraint on `users.email`.
- Foreign key constraints for all entity relationships.
- Not-null constraints for required fields.
- Unique identifiers for all primary keys.

Potential indexes:

| Table          | Index               | Purpose                     |
| -------------- | ------------------- | --------------------------- |
| users          | email               | Efficient account lookup    |
| vaults         | user_id             | Retrieve a user's vaults    |
| vault_items    | vault_id            | Retrieve vault items        |
| devices        | user_id             | Retrieve registered devices |
| refresh_tokens | token_hash          | Find a refresh token        |
| refresh_tokens | family_id           | Token family management     |
| audit_logs     | user_id, created_at | Retrieve user activity      |

Additional indexes and constraints will be determined based on actual query patterns.

## 6. Transactions and Data Integrity

Database transactions should be used when multiple related database operations must succeed or fail together.

Examples:

- Creating a vault and its initial metadata.
- Rotating refresh tokens.
- Revoking a device and its associated refresh tokens.

The system should preserve referential integrity and prevent inconsistent state.

## 7. ORM and Migrations

Prisma will be used as the ORM.

Responsibilities include:

- Defining database models.
- Managing relations.
- Generating database migrations.
- Performing database queries.
- Maintaining schema changes over time.

The Prisma schema will be maintained separately in the project source code.

## 8. Important Design Considerations

- Domain entities do not necessarily map one-to-one to database tables.
- Credential, SecureNote, and Card are initially represented as encrypted payloads inside `vault_items`.
- The backend must not rely on client-provided ownership information.
- Every protected database operation must be scoped to the authenticated user's authorized resources.
- Encryption metadata must support future cryptographic version changes.
- Account authentication and vault unlocking require a carefully defined security design.

## 9. Current Status

This is a proposed initial database schema. Column types, constraints, indexes, relationships, and encryption metadata may change during implementation and security review.
