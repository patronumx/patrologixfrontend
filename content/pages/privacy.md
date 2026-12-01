---
title: "Privacy Policy"
description: "How Patronum X collects, uses, protects, and handles your data. We are committed to transparency and the protection of your personal information and Protected Health Information."
path: "/privacy"
---

# Privacy Policy

How Patronum X collects, uses, protects, and handles your data. We are committed to transparency and the protection of your personal information and Protected Health Information.

## 1. Information We Collect

Patronum X collects information necessary to provide our medical billing workflow management services. We collect information in the following categories:

- Full name and job title

- Business email address

- Organization name

- Role and department

- Login credentials (hashed)

- Patient demographics (encrypted)

- Insurance information (encrypted)

- CPT and ICD codes

- Claim status and history

- Payment and remittance data

- Login timestamps and IP addresses

- Feature usage patterns

- Browser and device information

- Audit trail actions

- Session duration metrics

## 2. How We Use Your Information

We use collected information solely for the purposes of delivering, maintaining, and improving our medical billing platform. Specifically:

Service Delivery

Processing and routing claims through our workflow engine, managing user accounts, and providing role-based dashboard access.

Security & Fraud Prevention

Monitoring for unauthorized access, enforcing multi-factor authentication, maintaining audit trails, and detecting anomalous activity.

Regulatory Compliance

Meeting HIPAA requirements for Protected Health Information (PHI), maintaining audit logs, and supporting breach notification obligations.

Platform Improvement

Analyzing aggregated, de-identified usage patterns to improve workflow efficiency, user interface design, and system performance.

Communication

Sending account-related notifications, security alerts, service updates, and responding to support requests.

## 3. Data Protection Measures

Patronum X employs industry-leading security measures to protect your data at every layer of our platform:

Encryption at Rest

All PHI fields are encrypted using PostgreSQL PGCrypto with AES-256 field-level encryption. Sensitive data is never stored in plaintext.

Encryption in Transit

All data transmitted between clients and servers is protected via TLS 1.2+ encryption through our Nginx reverse proxy.

Access Controls

Role-Based Access Control (RBAC) with five distinct roles ensures users only access data necessary for their function.

Infrastructure Security

Dockerized deployment with internal network isolation. Only the reverse proxy is exposed to the host network.

## 4. Protected Health Information (PHI)

As a platform that processes medical billing data, Patronum X handles Protected Health Information (PHI) in strict accordance with the Health Insurance Portability and Accountability Act (HIPAA).

Patient names, dates of birth, SSNs, and insurance IDs are encrypted at the field level using PGCrypto PHI is only accessible to users with appropriate RBAC permissions for their workflow stage All access to PHI-containing records is logged in our audit trail with user attribution and timestamps PHI is never included in system logs, error reports, or analytics data We execute Business Associate Agreements (BAAs) with all customers who process PHI through our platform Breach notification procedures comply with the HIPAA Breach Notification Rule (45 CFR Part 164, Subpart D)

For a comprehensive overview of our HIPAA compliance program, please visit our HIPAA Compliance page.

## 5. Data Retention

We retain data only as long as necessary to fulfill the purposes outlined in this policy, comply with legal obligations, and support legitimate business operations.

Active Account Data

All account, claims, and workflow data is retained while your subscription is active.

Claims & Billing Records

In accordance with healthcare record retention requirements and payer audit timelines.

Audit Logs

HIPAA requires audit logs to be retained for a minimum of six years.

Post-Termination Data

After termination, data is available for export for 90 days, after which it is securely deleted.

## 6. Third-Party Sharing

We do not sell your data. Period.

Patronum X will never sell, rent, lease, or trade your personal information or Protected Health Information to third parties for marketing or any other purpose.

We may share limited information only in the following circumstances:

Service Providers

We may engage subprocessors who assist in operating our platform (e.g., infrastructure hosting). All subprocessors are bound by BAAs and equivalent data protection obligations.

Legal Requirements

We may disclose information when required by law, subpoena, court order, or other legal process, or when necessary to protect the rights, property, or safety of Patronum X or others.

With Your Consent

We may share data with third parties when you have explicitly authorized such sharing, such as clearinghouse integrations or payer portal connections configured by your organization.

Business Transfers

In the event of a merger, acquisition, or sale of assets, your data may be transferred. We will notify you and provide options before any such transfer of PHI.

## 7. Your Rights

Depending on your jurisdiction and the nature of the data, you may have the following rights regarding your personal information:

Right to Access

Request a copy of the personal data we hold about you.

Right to Correction

Request correction of inaccurate or incomplete personal data.

Right to Deletion

Request deletion of your personal data, subject to legal retention requirements.

Right to Data Portability

Request your data in a structured, machine-readable format for transfer.

Right to Restrict Processing

Request that we limit how we use your data in certain circumstances.

Right to Withdraw Consent

Withdraw consent for optional data processing activities at any time.

To exercise any of these rights, please contact our Privacy Officer at business@patronumx.com. We will respond to all requests within 30 days.

## 8. Contact Us

If you have questions about this Privacy Policy, our data practices, or wish to exercise your privacy rights, please contact us:

business@patronumx.com

PATRONUM X (PRIVATE) LIMITED Islamabad, Pakistan

## Privacy questions?

Our team is here to answer any questions about how we handle your data.
