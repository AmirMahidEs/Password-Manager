# Domain Model

## 1. Overview

The domain model describes the main concepts, entities, relationships, and business rules of Vault.

It represents the application's business structure independently of its database implementation.

## 2. Core Entities

### User

Represents an individual account in the system.

Responsibilities:

- Identifying the account owner.
- Managing account-related information.
- Owning vaults and registered devices.

### Vault

Represents a collection of encrypted user data.

Responsibilities:

- Belonging to a specific user.
- Organizing vault items.
- Maintaining vault-level encryption metadata.

### VaultItem

Represents an individual item stored inside a vault.

A VaultItem may represent different types of sensitive information.

Initial item types:

- Credential
- SecureNote
- Card

The complete item content is intended to be encrypted on the client.

### Credential

Represents login information for a website or service.

Potential fields before encryption:

- Title
- Username
- Password
- Website URL
- Notes

### SecureNote

Represents a private text-based note.

### Card

Represents payment card information.

### Device

Represents a device associated with a user account.

Responsibilities:

- Identifying registered devices.
- Supporting device management.
- Allowing users to revoke device access.

### RefreshToken

Represents a refresh token associated with an authenticated device or session.

Responsibilities:

- Renewing access tokens.
- Supporting token rotation.
- Tracking expiration and revocation.

### AuditLog

Represents a record of relevant account and security events.

## 3. Entity Relationships

```text
User
 |
 | 1:N
 |
 +---------- Vault
 |             |
 |             | 1:N
 |             |
 |             +---------- VaultItem
 |                            |
 |                            +-- Credential
 |                            +-- SecureNote
 |                            +-- Card
 |
 +---------- Device
 |
 +---------- RefreshToken
 |
 +---------- AuditLog
```

## 4. Relationship Definitions

| Relationship        | Type        |
| ------------------- | ----------- |
| User → Vault        | One-to-Many |
| Vault → VaultItem   | One-to-Many |
| User → Device       | One-to-Many |
| User → RefreshToken | One-to-Many |
| User → AuditLog     | One-to-Many |

Credential, SecureNote, and Card are conceptual item types belonging to VaultItem. They do not necessarily require separate database tables.

## 5. Business Rules

- Every vault must have an owner.
- A user can only access their own authorized vaults.
- Every vault item must belong to a valid vault.
- A vault item cannot be accessed through another user's vault.
- Sensitive item content must be encrypted before reaching the backend.
- Revoked refresh tokens must not be accepted.
- Device access must be revocable.

## 6. Vault Item Representation

Before encryption, a credential item may have the following structure:

```json
{
  "type": "credential",
  "title": "GitHub",
  "data": {
    "username": "example-user",
    "password": "example-password",
    "url": "https://github.com"
  }
}
```

A secure note may have a different structure:

```json
{
  "type": "secure-note",
  "title": "Private Notes",
  "data": {
    "content": "Private information"
  }
}
```

The complete object is intended to be encrypted on the client. The backend should not need to interpret its sensitive fields.

## 7. Domain Model vs. Database Schema

The domain model describes business concepts and their relationships.

The database schema defines how those concepts are physically stored, including:

- Tables and columns.
- Data types.
- Primary and foreign keys.
- Constraints and indexes.

The database design is documented separately in `database-schema.md`.

## 8. Current Status

This is an initial conceptual domain model. Entities, relationships, and business rules may be refined as the application develops.
