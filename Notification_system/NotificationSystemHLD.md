# Notification Service System Design
## Production-Grade System Design Interview Notes

---

# 1. Requirement Clarification

Before discussing the design, clarify the scope.

## Questions To Ask

### Channels Supported

Should the system support:

```text
✓ SMS
✓ Email
✓ Push / In-App Notification
```

---

### Notification Types

Should it support:

```text
✓ Real-Time Notifications
✓ Scheduled Notifications
```

---

### Templates

Can clients create reusable templates?

```text
Yes
```

---

### User Preferences

Can users configure:

```text
SMS
Email
Push
```

preferences independently?

---

### Status Tracking

Should clients see notification status?

```text
Pending
Delivered
Failed
```

---

### Reporting

Do clients need delivery reports and analytics?

```text
Yes
```

---

### Scale

Expected traffic?

```text
1 Million Notifications / Minute
```

---

# 2. Functional Requirements

## Notification Channels

Support:

```text
SMS
Email
Push Notification
```

---

## Real-Time Notifications

Examples:

```text
OTP
Banking Alert
Security Alert
```

---

## Scheduled Notifications

Examples:

```text
Marketing Campaign
Reminder Notifications
Promotional Messages
```

---

## Template Management

Clients can:

```text
Create Templates
Update Templates
Delete Templates
Version Templates
```

---

## User Preference Management

Users can configure:

```text
SMS Enabled
Email Enabled
Push Enabled
```

---

## Delivery Tracking

Track:

```text
Pending
Queued
Dispatching
Delivered
Failed
```

---

## Reporting & Analytics

Support:

```text
Delivery Rate
Failure Rate
Retry Count
Provider Performance
Average Delivery Time
```

---

## Retry & DLQ

Failed notifications should:

```text
Retry
Retry
Retry
```

Eventually:

```text
Move To DLQ
```

---

# 3. Non Functional Requirements

---

# 3.1 Availability Over Consistency

Notification systems should prioritize availability.

Example:

If user preference changes take 2 seconds to propagate:

```text
Acceptable
```

But if OTP cannot be sent:

```text
Not Acceptable
```

Therefore:

```text
Availability > Strong Consistency
```

---

# 3.2 Durability

Once API returns:

```json
{
  "status": "ACCEPTED"
}
```

Notification must never be lost.

---

# 3.3 Idempotency

Duplicate client retries should not create duplicate notifications.

Example:

```text
Client timeout

Client retries

Same notification should not be created twice
```

---

# 3.4 Valid State Transitions

Valid:

```text
PENDING
 ↓
QUEUED
 ↓
DISPATCHING
 ↓
DELIVERED
```

Invalid:

```text
PENDING
 ↓
DELIVERED
```

---

# 3.5 Latency Requirements

## Critical

Examples:

```text
OTP
Banking Alert
```

Expected:

```text
Sub-second to few seconds
```

---

## Standard

Examples:

```text
Order Updates
Booking Updates
```

Expected:

```text
Few seconds
```

---

## Promotional

Examples:

```text
Marketing Campaigns
```

Expected:

```text
5–10 seconds delay acceptable
```

---

# 4. Back Of The Envelope Estimation

---

# 4.1 Clarifying Assumptions

Questions:

```text
Is 1M/min average or peak?

What % is OTP vs Marketing?

Can one notification fanout to multiple channels?

How long should history be retained?

What is maximum campaign burst?
```

---

# 4.2 Assumptions

Traffic:

```text
1,000,000 notifications/minute
```

Distribution:

```text
70% Promotional
20% Standard
10% Critical
```

---

# 4.3 Requests Per Minute

Promotional:

```text
700,000/min
```

Standard:

```text
200,000/min
```

Critical:

```text
100,000/min
```

---

# 4.4 Requests Per Second

Promotional:

```text
700,000 / 60

≈ 11,667/sec
```

---

Standard:

```text
200,000 / 60

≈ 3,333/sec
```

---

Critical:

```text
100,000 / 60

≈ 1,667/sec
```

---

Total:

```text
≈ 16,667 notifications/sec
```

---

# 4.5 Storage Estimation

Assume:

```text
Average event size = 2 KB
```

Daily notifications:

```text
1M × 60 × 24

= 1.44 Billion notifications/day
```

Daily storage:

```text
1.44 Billion × 2 KB

≈ 2.88 TB/day
```

---

# Why This Matters

Justifies:

```text
Kafka
Partitioning
Distributed Storage
Event Store
Horizontal Scaling
Async Processing
```

---

# 5. Core Entities

---

## Client

Organization using our platform.

Examples:

```text
Amazon
Uber
Flipkart
```

---

## User

Actual recipient.

---

## Template

Notification format.

---

## User Preference

Notification settings.

---

## Notification

Actual notification request.

---

## Notification Event

Lifecycle history.

---

# 6. Database Design

---

# Template Table

```sql
template_id
client_id
name
channel
content
version
is_active
created_at
updated_at
```

---

# User Preference Table

```sql
id

client_id
user_id

sms_enabled
email_enabled
push_enabled

updated_at
```

---

# Notification Table

Stores current state only.

```sql
notification_id

client_id
user_id

template_id

channel
priority

status

idempotency_key

payload_ref

created_at
updated_at
```

---

## Idempotency Key

Purpose:

```text
Prevent duplicate notifications.
```

Example:

```text
ABC-123
```

Retrying request returns existing notification.

---

## Payload Ref

Instead of storing huge content in DB.

Store:

```text
S3 Reference
Blob Reference
```

Example:

```text
s3://notification-bucket/object-123
```

---

# Outbox Table

Stores events waiting to be published.

```sql
outbox_id

notification_id

event_type

payload

published

created_at
```

---

# Notification Event Store

Append-only store.

Used for:

```text
Reporting
Analytics
Auditing
```

Schema:

```sql
event_id

notification_id

event_type

event_time
```

---

# 7. API Design

---

# Create Template

```http
POST /templates
```

Request:

```json
{
  "name": "order_shipped",
  "channel": "EMAIL",
  "content": "Hi {{name}}, your order has been shipped"
}
```

Response:

```json
{
  "templateId": "TMP-101"
}
```

---

# Create Notification

```http
POST /notifications
```

Request:

```json
{
  "templateId": "TMP-101",
  "userId": "USR-1001",
  "channel": "SMS",
  "priority": "CRITICAL",
  "idempotencyKey": "ABC-123"
}
```

Response:

```json
{
  "notificationId": "NOT-101",
  "status": "ACCEPTED"
}
```

---

# Update Preference

```http
PUT /preferences
```

Request:

```json
{
  "userId": "USR-1001",
  "sms": false,
  "email": true,
  "push": true
}
```

---

# Get Status

```http
GET /notifications/{id}
```

Response:

```json
{
  "notificationId": "NOT-101",
  "status": "DELIVERED"
}
```

---

# 8. Basic High Level Design

At this stage, focus only on business services.

Do NOT introduce:

```text
Kafka
CDC
Outbox
Consumers
Retry Queues
Priority Topics
```

Those come later.

---

## HLD

```text
                         +----------------+
                         |    Client      |
                         +--------+-------+
                                  |
                                  v
                         +----------------+
                         |  API Gateway   |
                         +--------+-------+
                                  |
       -------------------------------------------------------
       |                    |                |               |
       v                    v                v               v

+--------------+  +----------------+ +--------------+ +--------------+
| Template     |  | User Preference| | Notification | | Reporting    |
| Service      |  | Service        | | Service      | | Service      |
+------+-------+  +--------+-------+ +------+-------+ +------+-------+
       |                   |                |                |
       v                   v                v                |
+-------------+ +----------------+ +---------------+        |
| Template DB | | Preference DB  | | Notification  | <------+
+-------------+ +----------------+ |     DB        |
                                   +-------+-------+
                                           |
                                           v

                                +----------------------+
                                | Notification Provider|
                                +----------+-----------+
                                           |
                   ------------------------------------------------
                   |                     |                        |
                   v                     v                        v

             SMS Provider         Email Provider         Push Provider
```

---

# Responsibilities

## Template Service

```text
Create Template
Update Template
Delete Template
Version Template
```

---

## User Preference Service

```text
Manage Notification Preferences
```

---

## Notification Service

```text
Accept Notification Request
Apply Template
Populate Variables
Trigger Notification Flow
```

---

## Reporting Service

```text
Notification Status
Analytics
Reports
```

---

# 9. Deep Dive 1 - Durable Notification Acceptance

---

# Problem

A notification should never be lost after acknowledgement.

---

# Solution

Introduce:

```text
Notification Table
+
Outbox Table
```

inside same transaction.

---

## HLD

```text
Notification Service
         |
         |
   ----------------
   |              |
   v              v

Notification    Outbox
   Table         Table
```

---

Flow:

```text
Insert Notification
Insert Outbox
Commit Transaction
Return Success
```

---

# 10. Deep Dive 2 - Reliable Event Publishing

---

# Problem

How do events reach Kafka reliably?

---

# Solution

Introduce:

```text
CDC / Relay
Kafka
```

---

## HLD

```text
Notification Table
       +
   Outbox Table
         |
         v
     CDC Relay
         |
         v
       Kafka
```

---

Important:

```text
Kafka reads Outbox

NOT Notification Table
```

---

# 11. Deep Dive 3 - Queue & Topic Design

---

# Problem

OTP should never be blocked behind marketing traffic.

---

# Solution

Create topics based on:

```text
Priority + Channel
```

---

SMS

```text
sms-critical

sms-standard

sms-promotional
```

---

Email

```text
email-critical

email-standard

email-promotional
```

---

Push

```text
push-critical

push-standard

push-promotional
```

---

# Golden Rule

```text
Priority decides Topic

Topic decides Consumer

Consumer decides Scaling
```

---

# 12. Deep Dive 4 - Consumer Design

SMS:

```text
SmsCriticalConsumer
SmsStandardConsumer
SmsPromotionalConsumer
```

---

Email:

```text
EmailCriticalConsumer
EmailStandardConsumer
EmailPromotionalConsumer
```

---

Push:

```text
PushCriticalConsumer
PushStandardConsumer
PushPromotionalConsumer
```

---

Benefits:

```text
Independent Scaling
Independent Monitoring
Independent Backpressure
Priority Isolation
```

---

# 13. Deep Dive 5 - User Preference Flow

---

# Problem

Preferences may change after notification creation.

---

# Solution

Check preference during dispatch.

---

## HLD

```text
Consumer
    |
Preference Cache
    |
Send / Skip
```

---

# Example

```json
{
  "sms": false
}
```

SMS notification arrives.

```text
Skip SMS
```

---

# 14. Deep Dive 6 - Provider Integration

SMS:

```text
Twilio
MSG91
```

---

Email:

```text
Amazon SES
SendGrid
```

---

Push:

```text
FCM
APNS
```

---

# 15. Deep Dive 7 - Delivery Tracking

---

# Problem

How do we know notification reached user?

---

# Solution

Provider callbacks.

---

## HLD

```text
Provider
    |
Webhook
    |
Delivery Topic
    |
Delivery Consumer
```

---

# Delivery Consumer

Updates:

```text
Notification Table
```

and raises:

```text
Domain Events
```

---

# 16. Deep Dive 8 - Core Domain Events

Events represent notification lifecycle.

```text
NotificationAccepted

NotificationQueued

NotificationDispatchRequested

ProviderAccepted

DeliverySucceeded

DeliveryFailed

RetryScheduled

NotificationPermanentlyFailed
```

---

# 17. Deep Dive 9 - Notification Table vs Event Store

---

# Notification Table

Stores latest state.

Example:

```text
N101 → DELIVERED
```

---

# Event Store

Stores complete history.

Example:

```text
NotificationAccepted

NotificationQueued

ProviderAccepted

DeliverySucceeded
```

---

Think:

```text
Notification Table
=
Current Snapshot
```

```text
Notification Event Store
=
Complete History
```

---

# 18. Deep Dive 10 - Retry & DLQ

Retry flow:

```text
FAILED
  |
Retry
  |
Retry
  |
Retry
  |
DLQ
```

---

Topics:

```text
retry-sms

retry-email

retry-push
```

---

Backoff:

```text
1 min

5 min

15 min
```

---

Final state:

```text
PERMANENT_FAILURE
```

---

# 19. Deep Dive 11 - Idempotent Consumer

Problem:

```text
Event published twice
```

---

Solution:

Consumer tracks:

```text
notification_id
```

Already processed?

```text
YES → Ignore
```

---

Benefit:

```text
No Duplicate SMS

No Duplicate Email

No Duplicate Push
```

---

# 20. Why Kafka?

Benefits:

```text
Fan-Out

Replay

Retention

Partitions

Consumer Groups

Independent Scaling

Priority Isolation
```

---

# 21. Reporting & Analytics

---

# Operational Status

Read from:

```text
Notification Table
```

Examples:

```text
Pending

Delivered

Failed
```

---

# Reporting & Analytics

Read from:

```text
Notification Event Store
```

Examples:

```text
Success Rate

Failure Rate

Provider Performance

Retry Metrics

Average Latency

OTP SLA
```

---

# 22. Final End-To-End Architecture

```text
                                                +----------------+
                                                |     Client     |
                                                +-------+--------+
                                                        |
                                                        v
                                                +----------------+
                                                |  API Gateway   |
                                                +-------+--------+
                                                        |
               ------------------------------------------------------------------------------------
               |                         |                           |                            |
               v                         v                           v                            v

      +----------------+       +-------------------+      +----------------+       +----------------+
      | Template       |       | User Preference   |      | Notification   |       | Reporting      |
      | Service        |       | Service           |      | Service        |       | Service        |
      +--------+-------+       +---------+---------+      +--------+-------+       +--------+-------+
               |                         |                         |                        |
               v                         v                         v                        |
      +----------------+      +-------------------+      +----------------+               |
      | Template DB    |      | Preference DB     |      | Notification   |<--------------
      +----------------+      +-------------------+      | Table          |
                                                         +--------+-------+
                                                                  |
                                                         +--------v-------+
                                                         | Outbox Table   |
                                                         +--------+-------+
                                                                  |
                                                                  v
                                                          +---------------+
                                                          | CDC / Relay   |
                                                          +-------+-------+
                                                                  |
                                                                  v
                                                              +--------+
                                                              | Kafka  |
                                                              +--------+
                                                                  |
     -----------------------------------------------------------------------------------------------------------------------
     |                    |                    |                    |                    |                    |
     v                    v                    v                    v                    v                    v

sms-critical      sms-standard      sms-promotional      email-critical      email-standard      email-promotional
push-critical     push-standard     push-promotional

     -----------------------------------------------------------------------------------------------------------------------
                                                                  |
                                   -------------------------------------------------------------------
                                   |                                 |                               |
                                   v                                 v                               v

                        +------------------+          +------------------+         +------------------+
                        | SMS Dispatch     |          | Email Dispatch   |         | Push Dispatch    |
                        | Service          |          | Service          |         | Service          |
                        +---------+--------+          +---------+--------+         +---------+--------+
                                  |                             |                            |
                                  v                             v                            v

                        +------------------+          +------------------+         +------------------+
                        | Preference Cache |          | Preference Cache |         | Preference Cache |
                        +---------+--------+          +---------+--------+         +---------+--------+
                                  |                             |                            |
                                  v                             v                            v

                              Twilio                    SES / SendGrid                 FCM / APNS

                                  \                           |                           /
                                   \                          |                          /
                                    -------- Provider Webhooks --------
                                                     |
                                                     v

                                             +---------------+
                                             | Delivery Topic|
                                             +-------+-------+
                                                     |
                                                     v

                                            +----------------+
                                            | Delivery       |
                                            | Consumer       |
                                            +-------+--------+
                                                    |
                      ------------------------------------------------------------------
                      |                                                                |
                      v                                                                v

             Notification Table                                           Core Event Topic
                                                                                  |
                                                                                  v

                                                                       +------------------+
                                                                       | Event Consumer   |
                                                                       +---------+--------+
                                                                                 |
                                                                                 v

                                                                       +------------------+
                                                                       | Notification     |
                                                                       | Event Store/BQ   |
                                                                       +---------+--------+
                                                                                 |
                                                                                 v

                                                                       +------------------+
                                                                       | Reporting Service|
                                                                       +------------------+
```

---

# Interview Summary

```text
Database = Source Of Truth
```

```text
Notification Table = Current State
```

```text
Notification Event Store = Complete History
```

```text
Outbox = Events Waiting To Be Published
```

```text
CDC = Moves Events To Kafka
```

```text
Priority decides Topic

Topic decides Consumer

Consumer decides Scaling
```

```text
Outbox guarantees durability
```

```text
Idempotency prevents duplicates
```

```text
Notification Service accepts requests

Dispatch Services deliver notifications
```