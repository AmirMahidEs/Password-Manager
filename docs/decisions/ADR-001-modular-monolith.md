# ADR-001: Choosing a Modular Monolith Architecture

- **Status:** Accepted for initial development
- **Date:** December 2026

## 1. Context

Vault is planned as a full-stack SaaS password manager.

The application contains several areas of responsibility, including:

- Authentication
- User management
- Vault management
- Device management
- Audit logging

The architecture should support maintainability, testability, and clear separation of responsibilities without introducing unnecessary infrastructure complexity.

## 2. Decision

Use a Modular Monolith architecture for the initial version.

The backend will run as a single application while organizing business functionality into independent modules with clearly defined responsibilities.

## 3. Alternatives Considered

### Microservices

Advantages:

- Independent deployment.
- Independent scaling.
- Separate service ownership.

Disadvantages:

- Increased infrastructure complexity.
- Network communication between services.
- More difficult local development and debugging.
- Additional operational overhead.

### Modular Monolith

Advantages:

- Simpler deployment.
- Easier local development and testing.
- Clear module boundaries.
- Lower initial infrastructure complexity.
- Possibility of extracting modules into separate services in the future.

## 4. Consequences

- The initial backend will be deployed as one application.
- Business responsibilities will be separated into modules.
- Module dependencies will be controlled.
- Microservices will not be introduced without a concrete architectural need.

## 5. Reconsideration

This decision may be revisited if the application grows beyond the capabilities or operational requirements of a Modular Monolith.
