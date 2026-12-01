---
title: "HIPAA Compliance"
description: "Patronum X is engineered to meet the rigorous requirements of HIPAA. From field-level encryption to comprehensive audit logging, every component of our platform is designed to protect Protected"
path: "/hipaa"
---

# HIPAA Compliance

Patronum X is engineered to meet the rigorous requirements of HIPAA. From field-level encryption to comprehensive audit logging, every component of our platform is designed to protect Protected Health Information.

AES-256 ENCRYPTION AUDIT LOGGING RBAC BAA AVAILABLE ON-PREMISE OPTION

## Our Commitment to HIPAA

Patronum X is built from the ground up to comply with the Health Insurance Portability and Accountability Act of 1996 (HIPAA) and its implementing regulations, including the Privacy Rule, Security Rule, and Breach Notification Rule. As a platform that processes Protected Health Information (PHI) for healthcare billing operations, HIPAA compliance is not an afterthought -- it is a core architectural principle.

Technical Safeguards

Encryption, access controls, audit logging, and integrity verification at every layer.

Administrative Safeguards

Policies, procedures, workforce training, and designated security personnel.

Physical Safeguards

Infrastructure isolation, deployment controls, and facility access management.

Patronum X functions as a Business Associate under HIPAA when processing PHI on behalf of Covered Entities. We maintain comprehensive documentation of our compliance program and make it available to customers upon request.

## Technical Safeguards

Our technical safeguards address the HIPAA Security Rule requirements under 45 CFR 164.312. Every technical control is implemented in production and verified through regular testing.

### Field-Level PGCrypto Encryption

Patient names, dates of birth, Social Security numbers, and insurance member IDs are encrypted at the database column level using PostgreSQL PGCrypto with AES-256 symmetric encryption. Encryption keys are stored outside the database in environment variables, ensuring that even direct database access does not expose plaintext PHI.

### JWT Authentication & Session Management

All API access is authenticated via JSON Web Tokens (JWT) with short-lived access tokens and secure refresh token rotation. Tokens include role claims used for authorization decisions. Failed authentication attempts are rate-limited and logged. Session timeouts enforce automatic logout after periods of inactivity.

### Role-Based Access Control (RBAC)

Patronum X implements a five-role RBAC system: Super Admin, Admin/Manager, Team Lead, Billing Staff, and Payment Poster. Each role has precisely scoped permissions that limit access to only the data and functions required for their job duties. API endpoints enforce role checks on every request.

### Comprehensive Audit Logging

Every action in the system is logged with user attribution, timestamp, IP address, and the specific data accessed or modified. We use django-auditlog to track all changes to claim records, patient data, user accounts, and system configurations. Audit logs are immutable and retained for a minimum of six years.

### Transmission Security

All data in transit is encrypted using TLS 1.2 or higher through our Nginx reverse proxy. Internal service-to-service communication within the Docker network uses encrypted channels. API responses never include PHI in URL parameters or error messages.

### Data Integrity Controls

Database integrity is maintained through PostgreSQL transactional guarantees, foreign key constraints, and application-level validation. Status transitions follow a defined state machine that prevents invalid claim lifecycle progressions. All modifications are tracked through our audit system.

## Administrative Safeguards

Our administrative safeguards address the requirements under 45 CFR 164.308. These policies and procedures govern how our workforce interacts with PHI and how we manage security across the organization.

### Workforce Training

All Patronum X employees with access to systems containing PHI complete HIPAA security and privacy training upon hire and annually thereafter. Training covers PHI identification, proper handling procedures, incident reporting, and sanctions for violations.

### Security Officer

Patronum X has designated a Security Officer responsible for the development and implementation of our HIPAA security program. The Security Officer oversees risk assessments, policy updates, incident response, and compliance auditing.

### Incident Response Plan

We maintain a documented incident response plan that covers identification, containment, eradication, and recovery from security incidents. The plan includes escalation procedures, communication templates, and post-incident review requirements.

### Risk Assessment

Patronum X conducts comprehensive risk assessments annually and whenever significant changes are made to our systems. Assessments identify threats and vulnerabilities to PHI, evaluate current safeguards, and determine risk levels requiring remediation.

### Workforce Access Management

Access to PHI is granted based on the minimum necessary standard. Employee access is reviewed quarterly, and access is revoked immediately upon termination or role change. All access provisioning and de-provisioning is documented.

### Policy Documentation

All HIPAA-related policies and procedures are documented, version-controlled, and reviewed annually. Policies cover data classification, acceptable use, password management, remote access, mobile device security, and data disposal.

## Physical Safeguards

Our physical safeguards address the requirements under 45 CFR 164.310. Patronum X provides flexible deployment options that allow organizations to maintain physical control over their data.

### On-Premise Deployment Option

Patronum X can be deployed entirely on your organization's own infrastructure, giving you complete physical control over servers, storage, and network equipment containing PHI. On-premise deployments use our Docker Compose configuration to run all services within your controlled environment. This eliminates third-party data center dependencies and allows you to apply your existing physical security controls.

### Docker Container Isolation

All Patronum X services run in isolated Docker containers with defined resource limits and network policies. The database container is never exposed to external networks. Inter-container communication occurs over a private Docker bridge network. Only the Nginx reverse proxy container has external port exposure (80/443), creating a single point of ingress that can be monitored and secured.

### Data Storage Controls

Database volumes are persisted to designated storage locations that can be encrypted at the filesystem level using your organization's disk encryption solution. Backup procedures are documented and can be customized to comply with your organization's backup and disaster recovery policies. Media disposal procedures ensure secure deletion of data from decommissioned storage.

## Business Associate Agreement (BAA)

Patronum X provides a Business Associate Agreement (BAA) to all customers whose use of our platform involves the processing of Protected Health Information. The BAA is required under HIPAA when a Business Associate (Patronum X) creates, receives, maintains, or transmits PHI on behalf of a Covered Entity.

Permitted uses and disclosures of PHI Obligation to implement appropriate safeguards Reporting requirements for security incidents and breaches Requirements for subcontractor agreements Return or destruction of PHI upon termination Access to PHI for amendment and accounting of disclosures Compliance with the HIPAA Security Rule Termination provisions for material breach

BAAs are included with all enterprise subscriptions. To request a BAA or review our standard BAA template, contact us at business@patronumx.com.

## Breach Notification Procedures

Patronum X maintains breach notification procedures in compliance with the HIPAA Breach Notification Rule (45 CFR Part 164, Subpart D). In the event of a breach of unsecured PHI, we follow a structured response process:

### Detection & Assessment

Our monitoring systems and audit logs enable rapid detection of potential breaches. Upon identification, our incident response team performs a risk assessment to determine whether the event constitutes a breach under HIPAA, applying the four-factor test prescribed by HHS.

### Containment & Remediation

Immediate steps are taken to contain the incident, including revoking compromised credentials, isolating affected systems, and patching vulnerabilities. Forensic evidence is preserved for investigation purposes.

### Covered Entity Notification

If a breach is confirmed, Patronum X notifies the affected Covered Entity without unreasonable delay and no later than 30 days after discovery. Notification includes the nature of the breach, types of PHI involved, steps taken to mitigate harm, and recommended actions.

### Documentation & Review

All breaches are thoroughly documented, including the investigation findings, number of individuals affected, remediation actions taken, and process improvements implemented. A post-incident review is conducted to identify lessons learned and prevent recurrence.

## Patient Rights

Patronum X supports Covered Entities in fulfilling their obligations under the HIPAA Privacy Rule regarding individual rights. Our platform is designed to facilitate the following patient rights:

Right to Access

Our data export capabilities enable Covered Entities to provide patients with copies of their PHI maintained in our system upon request.

Right to Amendment

Patronum X supports data correction workflows that allow authorized users to amend patient records, with all changes tracked in the audit log.

Right to Accounting of Disclosures

Our comprehensive audit logging tracks all access to and disclosures of PHI, enabling Covered Entities to provide an accounting of disclosures upon request.

Right to Request Restrictions

The RBAC system and workflow configuration allow Covered Entities to implement restrictions on the use or disclosure of PHI as requested by patients.

Right to Confidential Communications

Our role-based access controls ensure PHI is only communicated through authorized channels to authorized personnel.

Right to Complain

Patients may direct complaints about PHI handling to their healthcare provider (Covered Entity) or directly to the HHS Office for Civil Rights.

## Compliance Contact

For questions about our HIPAA compliance program, to request a BAA, to report a potential security incident, or to request our compliance documentation, please contact our Security and Compliance team:

business@patronumx.com

PATRONUM X (PRIVATE) LIMITED Islamabad, Pakistan

## Need our compliance documentation?

We are happy to share our full HIPAA compliance documentation, risk assessment summaries, and BAA template.
