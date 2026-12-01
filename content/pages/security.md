---
title: "Security"
description: "Patronum X is built from the ground up for HIPAA compliance. Every layer — from database encryption to API authentication to audit logging — is designed to protect patient data and meet regulatory"
path: "/security"
---

# Healthcare-grade security. By default.

Patronum X is built from the ground up for HIPAA compliance. Every layer — from database encryption to API authentication to audit logging — is designed to protect patient data and meet regulatory requirements.

Full Protected Health Information safeguards with field-level encryption and access controls

Role-based permissions ensure users only see and access data relevant to their function

PGCrypto field-level encryption at rest, TLS in transit for all data communications

Complete audit trail infrastructure ready for SOC 2 Type II certification process

## Field-Level Encryption

Unlike application-level encryption that protects data only in transit, Patronum X uses PostgreSQL PGCrypto to encrypt sensitive fields at the column level in the database itself. Even if someone gains direct database access, patient data remains encrypted and unreadable.

All encryption/decryption happens transparently through Django's ORM layer, meaning application code works with plaintext while the database stores only ciphertext. No performance compromise, no code complexity.

Patient names encrypted at the database column level Patient IDs encrypted — no plaintext in storage Insurance provider information encrypted PGCrypto extension for PostgreSQL-native encryption Transparent encryption/decryption via Django ORM No plaintext PHI stored anywhere in the database

patient_name

TextPGPSymmetricKeyField

DB VALUE: \\xc30d04070302...

patient_id

TextPGPSymmetricKeyField

DB VALUE: \\xc30d04070302...

insurance_provider

TextPGPSymmetricKeyField

DB VALUE: \\xc30d04070302...

Direct SQL queries return encrypted ciphertext only. PHI is never exposed outside the application layer.

## Complete Audit Trail

Every single action in Patronum X is logged with full attribution. The JobHistory model captures who did what, when, what changed, and how long the previous stage took. Combined with django-auditlog for model-level tracking, you have a complete, tamper-evident record of every operation.

This level of audit trail is essential for HIPAA compliance audits, dispute resolution, and internal quality assurance. Every claim has a full lifecycle timeline showing exactly how it was processed.

User attribution on every action (who did it) Timestamp logging with timezone awareness Status transition tracking (from → to) Time spent in previous stage calculated automatically Free-text notes and reasons captured per action django-auditlog for User, Job, JobHistory, TimeTracking models IP address logging capability for enhanced traceability Full claim lifecycle timeline reconstruction

ACTION Status changed: submitted → accepted USER ops_manager_01 (Operations Manager) TIMESTAMP 2026-04-09 14:23:18 UTC TIME IN PREVIOUS STAGE 4h 12m (submitted) NOTES Verified insurance eligibility, approved for processing JOB ID CLM-2026-004821

4 Models Under Audit

User, Job, JobHistory, and TimeTracking are all registered with django-auditlog for comprehensive change tracking.

## Authentication & Access Control

Multi-layered authentication with JWT tokens, optional TOTP-based multi-factor authentication, enforced password complexity, and role-based access control at both the API and database query levels. Each role can only access their own queue — API endpoints enforce this at the viewset level.

JWT Tokens

Access + refresh token pairs with configurable expiry

Time-based one-time passwords with QR code setup

Password Policy

8+ chars, uppercase, lowercase, digits, special chars

Rate Limiting

django-ratelimit protects against brute force

Session Mgmt

Token refresh rotation and secure cookie handling

Role permission matrix:

| Permission | Admin | Ops Manager | Billing | Payment | AR/Denial |
| --- | --- | --- | --- | --- | --- |
| Manage Users | Yes | No | No | No | No |
| Upload Excel | No | Yes | No | No | No |
| Submit Claims | No | No | Yes | No | No |
| Accept/Reject Claims | No | Yes | No | No | No |
| Post Payments | No | No | No | Yes | No |
| Manage Denials | No | No | No | No | Yes |
| View All Queues | Yes | Yes | No | No | No |
| View Reports | Yes | Yes | No | No | No |
| View Audit Logs | Yes | No | No | No | No |
| Escalate Jobs | No | No | Yes | Yes | Yes |
| Hold Jobs | No | Yes | Yes | Yes | Yes |
| Change Password | Yes | Yes | Yes | Yes | Yes |

## Infrastructure Security

Patronum X is designed for on-premise deployment, giving your organization full control over where patient data lives. Docker containerization provides isolated, reproducible environments. No third-party cloud dependencies for core operations means your data never leaves your network.

Docker containerization with separate containers for each service Nginx reverse proxy with configurable SSL/TLS termination Gunicorn WSGI server for production-grade request handling Environment-based configuration — secrets never in code PostgreSQL with ACID compliance for data integrity Redis for Celery broker — no external message queue dependency Whitenoise for efficient static file serving On-premise deployment — your data stays on your infrastructure

django :8000

Application server (Gunicorn)

postgres :5432

Database (PGCrypto enabled)

redis :6379

Celery broker & cache

celery-worker :—

Async task processing

celery-beat :—

Scheduled tasks (AR aging)

nginx :80/443

Reverse proxy & SSL

All containers communicate via internal Docker network. Only Nginx is exposed to the host network.

## Every box checked

PGCrypto field-level encryption Encrypted PHI at rest TLS encryption in transit No plaintext PHI in database

JWT access + refresh tokens TOTP multi-factor auth Password complexity enforcement Rate limiting on auth endpoints

5-role RBAC system API endpoint guards Queue isolation by role Admin-only system config

Every action logged with user Status transition tracking Time-per-stage recording django-auditlog on 4 models

On-premise Docker deployment Internal Docker networking Environment-based secrets No cloud data dependency

Session management Password change enforcement User deactivation support Segregation of duties

### Business Associate Agreement

Patronum X provides a standard Business Associate Agreement (BAA) as part of enterprise deployments. Our BAA covers all aspects of PHI handling, including storage, transmission, access controls, breach notification procedures, and data retention policies.

Standard BAA template included with enterprise license Covers PHI storage, transmission, and access Breach notification procedures defined Data retention and disposal policies Subcontractor obligations documented Annual security assessment commitment

#### Administrative Safeguards

Role-based access, workforce training, security officer designation, incident response procedures

#### Physical Safeguards

On-premise deployment ensures physical control over data storage and access to server infrastructure

#### Technical Safeguards

Encryption at rest and in transit, audit controls, integrity controls, transmission security

## Security questions?

Our team is ready to walk through our security architecture and compliance documentation.
