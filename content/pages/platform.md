---
title: "Platform"
description: "Every role in your billing operation gets a purpose-built dashboard showing only what they need. No clutter, no information overload, just their queue and their tools."
path: "/platform"
---

# One platform. Five dashboards. Zero confusion.

Every role in your billing operation gets a purpose-built dashboard showing only what they need. No clutter, no information overload, just their queue and their tools.

## Admin Dashboard

The admin has complete control over the system without touching operational workflows. Manage users, configure SLA thresholds, review full audit logs, and monitor system health. Admins can see everything but are deliberately separated from day-to-day claim processing to maintain segregation of duties.

Create, edit, deactivate, and assign roles to users View complete audit logs for all users and actions Configure workflow rules and SLA thresholds Monitor system health metrics and uptime Access hidden admin portal via secure route Cannot perform operational tasks (billing, payment, etc.)

User Management

Create & manage staff accounts

Audit Logs

Every action tracked & logged

SLA Config

Set thresholds per stage

System Health

Uptime & performance metrics

Role Assignment

5 roles with specific perms

Security

MFA, password policies

## Operations Manager

The nerve center of your billing operation. The operations manager sees all jobs across all departments, uploads new claims via Excel bulk import, monitors SLA compliance, handles escalations, and tracks staff performance. This is the only role that has visibility into every queue.

Excel bulk upload with smart column auto-detection Cross-department job monitoring and queue overview Real-time stuck jobs widget with severity alerts Staff performance tracker with per-user metrics Clearinghouse review: accept or reject submitted claims Handle escalated jobs from all departments All Jobs date-wise view for historical analysis Completed jobs bridge review queue

Ingestion Terminal

Drag & drop Excel upload with validation

SLA Thresholds

Stuck jobs with critical/warning severity

Staff Performance

Per-user task completion times

Data Command Center

All records with date filtering

Bridge Review Queue

Payment completed jobs review

Escalation Nodes

High priority intercepted jobs

AI Intelligence Panel

Neural routing, anomaly watch, and payer prediction status

## Billing Staff

Billing staff see only their queue: draft claims waiting to be submitted and rejected claims that need correction. The interface is streamlined to show claim details, rejection reasons (if any), and a clear submit action. No access to payment or AR data.

View all draft and rejected claims in their queue Submit claims to clearinghouse with one click See rejection reasons inline for quick correction Edit claim details before resubmission Patient info, insurance, DOS, amount fields Priority tagging (Normal, High, Urgent) Queue isolated — cannot see other departments

Draft SUBMIT

New claim created, awaiting submission

Submitted WAIT

Sent to clearinghouse for review

Rejected EDIT & RESUBMIT

Returned with reason, needs correction

Accepted COMPLETE

Approved, moves to payment queue

## Payment Staff

Payment staff see only accepted claims ready for payment posting. Three clear actions: post full payment (closes the claim), post partial payment (auto-calculates balance, routes to AR), or mark as denied (routes to denial management). Outstanding balances are computed automatically.

Post full payment — closes the claim immediately Post partial payment — auto-calculates outstanding balance Mark as denied — routes to denial management team Payment amount and notes tracking per transaction Claim amount vs. payment amount comparison Automatic routing based on payment outcome Queue isolated — only sees accepted claims

Paid in Full

Full amount received, claim auto-closes

Partial Payment

Balance auto-calculated, routes to AR team

Denied

Claim routed to denial team for appeal

## AR / Denial Team

The AR/Denial team handles denied claims, partial payment follow-ups, and aged receivables. They can file appeals (resubmitting to clearinghouse), write off uncollectable amounts, close resolved claims, or continue follow-up on outstanding balances. AR aging analysis helps prioritize high-value recovery efforts.

View all denied and partially paid claims Resubmit claims for appeal (returns to clearinghouse) Write off with custom amount and documented reason Close jobs as paid, adjusted, or written off Outstanding balance auto-calculation AR aging bucket analysis (0-30, 31-60, 61-90, 90+) Collection effort tracking and documentation Escalate complex cases to operations manager

Resubmit Appeal

Sends claim back to clearinghouse for re-review with updated documentation

Write Off

Document uncollectable amount with reason, close the claim

Close - Paid

Mark as fully resolved after successful collection

Escalate

Flag for operations manager review with priority override

## Reporting Dashboard

Available to admins and operations managers via the Intelligence toggle. Aggregates key performance indicators across the entire billing operation with visual charts and progress indicators. Custom date-range filtering allows point-in-time analysis.

Total claims, revenue, collections, outstanding AR Completion rate, denial rate, collection rate KPIs Status distribution pie/bar charts Priority distribution breakdown Queue distribution across departments Date-range filtering for custom reports

## Enterprise-grade stack

React 19

Vite + Tailwind CSS 4

Modern SPA with real-time updates, responsive design, and blazing-fast HMR development.

Django 6.0

Django REST Framework

Battle-tested Python backend with token auth, serializers, viewsets, and automatic API documentation.

PostgreSQL 14+

PGCrypto Encryption

ACID-compliant relational database with field-level encryption for PHI and full-text search.

Celery + Redis

Celery Beat Scheduler

Background task processing for bulk uploads, eligibility checks, and nightly AR aging reports.

Docker + Compose

Container orchestration

Gunicorn + Nginx

Production-grade serving

Token-based + TOTP 2FA

django-auditlog

Full action tracking

## See the platform in action

Every role, every dashboard, every workflow — experience Patronum X with a guided demo.
