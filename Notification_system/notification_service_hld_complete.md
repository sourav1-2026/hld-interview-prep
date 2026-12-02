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

## Basic HLD

At this stage, show the main business services and their primary data stores.
Treat the Notification Service as a black box: it accepts a request and handles the internal delivery workflow. Do not show Kafka, dispatch consumers, cache-updater events, outbox, retries, or the analytics event pipeline yet.

```text
                                  +----------------+
                                  |     Client     |
                                  +--------+-------+
                                           |
                                           v
                                  +----------------+
                                  |  API Gateway   |
                                  +--------+-------+
                                           |
             ----------------------------------------------------------------
             |                    |                    |                    |
             v                    v                    v                    v
    +----------------+   +----------------+   +----------------+   +----------------+
    | Template       |   | User Preference|   | Notification   |   | Reporting      |
    | Service        |   | Service        |   | Service        |   | Service        |
    +--------+-------+   +--------+-------+   +--------+-------+   +--------+-------+
             |                    |                    |                    |
             v                    v                    v                    |
    +----------------+   +----------------+   +----------------+            |
    | Template DB    |   | Preference DB  |   | Notification   | <----------+
    +----------------+   +----------------+   | DB             |
                                              +--------+-------+
                                                       |
                                                       v
                                              +----------------+
                                              | Notification   |
                                              | Providers      |
                                              +--------+-------+
                                                       |
                                -------------------------------------------
                                |                    |                    |
                                v                    v                    v
                          SMS Provider         Email Provider        Push Provider
```

### Basic HLD: key explanation

- Reporting Service reads the Notification DB for operational queries such as current status, pending notifications, and failures today.
- The Notification Service is intentionally a black box here. Its internal event pipeline and the analytics store are introduced in the deep dives.
- User Preference Service owns preference updates and the Preference DB. The cache is omitted from this basic diagram because it is an implementation detail introduced in the preference deep dive.
- The diagram is a logical view: the API Gateway routes requests to the relevant service; it does not mean every service calls every other service.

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

## Problem

A user's preference can change after the notification has been accepted but before delivery. If we check only when the request is created, a channel that has since been disabled might still receive the notification.

## Responsibility: where is the preference checked?

The respective channel Dispatch Service performs the final channel-specific check immediately before calling its provider:

- SMS Dispatch checks `sms_enabled`.
- Email Dispatch checks `email_enabled`.
- Push Dispatch checks `push_enabled`.

The Notification Service may perform an earlier validation if needed, but dispatch-time validation is the final safeguard because it happens closer to sending.

## How the Preference Cache is populated

```text
                  Preference Update
                         |
                         v
              User Preference Service
                         |
                         v
                   Preference DB
                         |
             PreferenceUpdated event
                         |
                         v
                  Cache Updater
                         |
                         v
                  Preference Cache
                         |
             -------------------------
             |           |           |
             v           v           v
        SMS Dispatch  Email Dispatch  Push Dispatch
```

A simpler implementation can use read-through caching: on a cache miss, read the Preference DB, populate the cache, and continue. A production design can also publish a `PreferenceUpdated` event after the database update so a cache updater refreshes or invalidates the relevant cache entry. The database remains the source of truth.

## Dispatch-time decision

```text
Channel Dispatch Service
          |
          v
   Read Preference Cache
          |
          v
   Is this channel enabled?
       /          \
     Yes           No
      |             |
      v             v
Call Provider   Skip delivery
                    |
                    v
             Record skipped/
             suppressed outcome
```

Example preference:

```json
{
  "sms": false,
  "email": true,
  "push": true
}
```

If a notification targets all three channels, SMS Dispatch skips the SMS send, while Email and Push Dispatch can continue if their respective preferences are enabled.

## Cache freshness and failure policy

- Preference DB is the source of truth; the cache is a fast, derived copy.
- A preference update should refresh or invalidate the cache, and cache entries should also have a bounded TTL as a fallback.
- Define behavior for cache/DB unavailability explicitly. For marketing and consent-controlled messages, fail-closed (do not send when permission cannot be confirmed) is often the safer choice. Critical transactional or security notifications may have different product rules; do not silently assume one universal policy.
- A cache cannot make preference changes instantly consistent everywhere. State the acceptable propagation delay as an explicit trade-off.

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

Reporting needs two data sources because operational status and historical analytics answer different questions.

## A. Operational queries — Notification DB

```text
                 +------------------+
                 | Reporting Service|
                 +--------+---------+
                          |
                          v
                 +------------------+
                 | Notification DB  |
                 | Latest state     |
                 +------------------+
```

Use the Notification DB for:
- Current status of notification `N101`.
- Number of notifications currently pending.
- Notifications that failed today, when this can be answered from the stored current-state fields and timestamps.
- Looking up a notification by ID.

The Notification Table stores the latest snapshot, for example `N101 = DELIVERED`.

## B. Historical analytics — Notification Event Store / BigQuery

```text
Notification Lifecycle Events
            |
            v
      Event Consumer
            |
            v
 Notification Event Store / BQ
            ^
            |
   Reporting Service
```

Use the event store for:
- Average delivery latency.
- Provider success/failure rates.
- Number of retries and retry history.
- Failure distribution by provider/channel.
- OTP SLA and hourly notification volume.

These queries require lifecycle history, not only the latest status. BigQuery is an analytics store in this design; it is populated asynchronously from lifecycle events and may lag behind the operational database.

## Correct reporting relationship

```text
                    +------------------+
                    | Reporting Service|
                    +--------+---------+
                             |
                  +----------+-----------+
                  |                      |
                  v                      v
          +---------------+    +----------------------+
          | Notification  |    | Notification Event   |
          | DB            |    | Store / BigQuery     |
          | Current state |    | Historical events    |
          +---------------+    +----------------------+
```

The Reporting Service reads both stores, choosing the source according to the query. Do not use BigQuery as the source for a real-time status lookup, and do not expect the current-state Notification Table alone to provide full retry/latency history.

---

# 22. Final End-To-End Architecture

This is the expanded architecture after the deep dives. Unlike the basic HLD, it now shows asynchronous processing, the preference-cache update path, delivery callbacks, and both reporting data sources.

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
             --------------------------------------------------------------------------------
             |                         |                         |                          |
             v                         v                         v                          v
    +----------------+      +-------------------+      +----------------+       +------------------+
    | Template       |      | User Preference   |      | Notification   |       | Reporting        |
    | Service        |      | Service           |      | Service        |       | Service          |
    +--------+-------+      +---------+---------+      +--------+-------+       +--------+---------+
             |                        |                         |                          |
             v                        v                         v                 +--------+---------+
    +----------------+      +-------------------+      +----------------+        |                  |
    | Template DB    |      | Preference DB     |      | Notification   |<-------+                  |
    +----------------+      +---------+---------+      | DB             |        |                  |
                                       |                +--------+-------+        |                  |
                                       |                         |                |                  |
                                       v                         v                |                  |
                              +-------------------+      +----------------+       |                  |
                              | PreferenceUpdated |      | Outbox Table   |       |                  |
                              | event / invalidation|     +--------+-------+       |                  |
                              +---------+---------+               |               |                  |
                                        |                         v               |                  |
                                        |                 +---------------+       |                  |
                                        |                 | CDC / Relay   |       |                  |
                                        |                 +-------+-------+       |                  |
                                        |                         |               |                  |
                                        |                         v               |                  |
                                        |                    +--------+           |                  |
                                        |                    | Kafka  |           |                  |
                                        |                    +---+----+           |                  |
                                        |                        |                |                  |
                                        |         +--------------+-------------+  |                  |
                                        |         |              |             |  |                  |
                                        |         v              v             v  |                  |
                                        |   +-----------+  +-----------+  +-----------+              |
                                        |   | SMS topic |  | Email     |  | Push      |              |
                                        |   | by priority| | topic by  |  | topic by  |              |
                                        |   +-----+-----+  | priority  |  | priority  |              |
                                        |         |        +-----+-----+  +-----+-----+              |
                                        |         |              |              |                    |
                                        |         v              v              v                    |
                                        |   +-----------+  +-----------+  +-----------+              |
                                        |   | SMS        |  | Email     |  | Push      |              |
                                        |   | Dispatch   |  | Dispatch  |  | Dispatch  |              |
                                        |   +-----+------+  +-----+-----+  +-----+-----+              |
                                        |         |              |              |                    |
                                        |         +--------------+--------------+                    |
                                        |                        |                                   |
                                        |                        v                                   |
                                        |                 External Providers                         |
                                        |              (SMS / Email / Push)                          |
                                        |                        |                                   |
                                        |                        v                                   |
                                        |                 Provider Webhooks                          |
                                        |                        |                                   |
                                        |                        v                                   |
                                        |                 +--------------+                           |
                                        |                 | Delivery     |                           |
                                        |                 | Topic/Queue  |                           |
                                        |                 +------+-------+                           |
                                        |                        |                                   |
                                        |                        v                                   |
                                        |                 +--------------+                           |
                                        |                 | Delivery     |                           |
                                        |                 | Consumer     |                           |
                                        |                 +------+-------+                           |
                                        |                        |                                   |
                                        |             +----------+-----------+                       |
                                        |             |                      |                       |
                                        |             v                      v                       |
                                        |      Update Notification DB   Lifecycle events              |
                                        |                                    |                        |
                                        |                                    v                        |
                                        |                              +-----------+                  |
                                        |                              | Core Event|                  |
                                        |                              | Topic     |                  |
                                        |                              +-----+-----+                  |
                                        |                                    |                        |
                                        |                                    v                        |
                                        |                              +-----------+                  |
                                        |                              | Event     |                  |
                                        |                              | Consumer  |                  |
                                        |                              +-----+-----+                  |
                                        |                                    |                        |
                                        |                                    v                        |
                                        |                         +-----------------------+            |
                                        +------------------------>| Notification Event    |<-----------+
                                                                 | Store / BigQuery      |
                                                                 +-----------------------+

Preference cache update path:
Preference DB -> PreferenceUpdated event/invalidation -> Cache Updater -> Preference Cache
Preference Cache -> SMS Dispatch, Email Dispatch, and Push Dispatch (each checks its own channel)

Reporting Service reads:
1. Notification DB for current operational status.
2. Notification Event Store / BigQuery for historical analytics.
```

### End-to-end flow

1. Client sends a request through the API Gateway.
2. Notification Service validates the request, resolves the required template/data, and persists the notification and outbox record in one database transaction.
3. CDC/Relay publishes the outbox event to Kafka.
4. The event is routed to the relevant channel/priority topic and consumed by the corresponding Dispatch Service.
5. Each Dispatch Service checks its channel's preference using the shared Preference Cache. If enabled, it calls the relevant external provider; otherwise, it records a skipped/suppressed outcome.
6. Provider callbacks enter the delivery topic/queue. The Delivery Consumer updates the current status in the Notification DB and emits lifecycle events.
7. Lifecycle events are consumed and written to the Notification Event Store / BigQuery for analytics.
8. Reporting Service queries the Notification DB for current status and the event store for historical metrics.
9. When a user preference changes, Preference Service updates the Preference DB and emits an update/invalidation signal so the cache can be refreshed.

### Diagram boundaries to remember in an interview

- The basic HLD shows Reporting Service connected to Notification DB because status reporting is a core business requirement.
- The reporting-to-BigQuery connection is added in the analytics deep dive, once the event store has been introduced.
- Preference DB to Preference Cache is shown when the cache is introduced in the preference deep dive; it must not appear as a cache that is populated magically.
- The cache updater is an asynchronous implementation detail. A simpler read-through cache is also valid, but choose one approach and explain it consistently.
- Dispatch Services—not the external providers—own the preference check and delivery decision. Providers should not write directly into the Notification DB; provider callbacks are handled through the delivery pipeline.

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

Preference Service writes preferences; Dispatch Services check channel preferences before sending

Reporting Service reads Notification DB for current state and Event Store / BigQuery for historical analytics

Dispatch Services deliver notifications
```