# Target State Technical Design: Notification Services (CM-NOTE)

Provider Plus Modernization · Notification Services module · Target State v2.1 · Draft for review · 17 November 2026

## Document Information [Added for spec generation]

| Item | Value |
| --- | --- |
| Module | Notification Services (CM-NOTE) |
| Legacy repository | `mms-cms-note-delivered-r30.2609` (its live folders `components/bas`, `components/ux`, `components/db`; `components/api`, `components/batch`, `components/eai`, `components/reports` are README stubs only and are not a source) |
| Source | `CURRENT-STATE-notification.html`, `Email_Sms_CurrentState.html`, `Notification_API_Endpoint_Guide.html`, `Notifications_Database_DeepDive.html`, `Notifications-Batch-Jobs-Deep-Dive.html`, `Notifications-UI-Deep-Dive-v2.html`, `WCF-Services-mms-cms-note-delivered-r30.2609.html`, `mms-cms-note-consumers.html`, `NotificationEventService-CQRS-Relationship.html` (current state); `Proposed_Future_State_SMS_Email.html`, `ADR_Live_Document.txt`, `ARB-Provider-Plus-Summary.md` (target state) |
| Supersedes | `target-state-notification.md` (Target State v1.0, 5 November 2026) |
| Module path in the monorepo | `components/supporting-modules/notification/` (the screens and the BFF module live under `components/enrollment/`, Section 14) |
| Purpose of this file | The target state passed to spec generation (`--target-state`) for the Notification Services module |

This file follows the structure of `target-state-plan-management.md`. Its diagrams are Mermaid. Section 15 is
added for spec generation; it gives the deployables in the spec tool's terms, how the legacy code maps onto
them, and the points that need the architects' confirmation.

## Version History [New in V2]

| Version | Date | Summary |
| --- | --- | --- |
| v1.0 | 5 November 2026 | Initial target state for sign-off |
| v2.0 | 17 November 2026 | Four architecture changes (C1 – C4 below) |
| v2.1 | 17 November 2026 | Verified against `ARB-Provider-Plus-Summary.md`, `ADR_Live_Document.txt` and the `mms-cms-note-delivered-r30.2609` code; corrections and deviations recorded in Appendix G |

### Mandated design pointers [New in V2]

These three pointers are requirements of this target state. Every section of Part II is consistent with them.

**P1 — Entity Framework Core instead of Npgsql for data access in the .NET APIs** (§9.3).

**P2 — Separate SOAP and REST hosts over one shared CRUD application/business layer** (§8.7).

```text
SOAP caller → SOAP Host → SOAP contract adapter ──┐
                                                  ├→ Shared application/business layer (CRUD, no CQRS)
REST caller → REST Host → REST controller ────────┘       → EF Core → DB + Outbox (same transaction)
```

- Hosts are thin: the SOAP adapter and REST controllers only map contracts, faults and auth/tenant context. All validation, business rules and persistence live in the shared/application layer.
- The SOAP host calls the shared layer directly; it does not call the REST API.
- Data changes and their outbox events are saved in one transaction.
- SOAP is temporary: operations are retired one by one as callers move to REST.

**P3 — Glue jobs call Domain APIs; they do not write directly to the database. Domain APIs own the write to DB + outbox** (§11, §9.5, §10.3).

- A Domain API's write path to the backbone is outbox-only for any event that asserts a change to its own database.
- Domain APIs do not write directly to the Event Adapter / event backbone.

### Changes in V2

| # | Change | Sections affected |
| --- | --- | --- |
| C1 | **Entity Framework Core replaces hand-written Npgsql repositories** for data access in the .NET APIs. Npgsql remains only as the EF Core database provider underneath. | §5.1, §5.2, §5.5, §8.1, §8.3, §8.6, §9.3, §9.5, §14, §15 |
| C2 | **Separate SOAP and REST hosts over one shared CRUD application/business layer.** Hosts are thin; the SOAP host calls the shared layer directly (never the REST API); SOAP is temporary and retired operation by operation. | §0, §5.1, §5.3 – §5.5, §8.3, **§8.7 (new)**, §8.5, §12.1, §14, §15, Appendix A.6 |
| C3 | **Glue jobs call the Domain API; they never write to the database.** The Domain API owns every write to the database and the outbox. | §4.2, §4.5, §5.3, §5.5, §8.1, §8.4, §11, Appendix D, Appendix E |
| C4 | **The Domain API's only write path to the event backbone is the transactional outbox.** No Domain API code writes directly to the Event Adapter / backbone; only the Outbox Relay publishes. | §4.2, §5.1, §8.1, §8.5, §8.6, §9.5, §10, §12.1, §15.3 |

Sections not listed above are carried forward from v1.0 unchanged.

## 0. About This Document

This document is the single source for generating the Notification Services specifications. It states **what Notification Services must do** (Part I — Business) and **how it is built** (Part II — Technical), followed by the low level design (Appendices A – F) and the verification record (Appendix G).

Rules for using this document:

1.  **Behaviour comes from the legacy system.** The legacy `mms-cms-note` code is the source of the business behaviour to rebuild: event definitions, subscription matching, posted-event tracking, delivery, SLA monitoring and purging. Where this document states a rule, that rule applies; where it is silent, the legacy behaviour applies unchanged.
2.  **Interfaces and technology come from this document.** Legacy WCF on IIS, Service Fabric hosting, ASP.NET MVC/Razor, SSRS correspondence generation, the legacy Oracle DAO and the console batch host are not reproduced; they are replaced by the components defined in Part II. **[Changed in V2]** The legacy `INotificationService` SOAP contract is re-hosted **temporarily** on a CoreWCF SOAP host over the shared application layer (§8.7) so that existing SOAP callers keep working until they move to REST.
3.  **The contracts in Appendix F are authoritative** for request/response shapes, paths and operation ids. Part II §8.4 adds the endpoints that have no legacy equivalent.
4.  **The schema in Appendix B is authoritative** for tables. Tables listed without DDL mirror the legacy entity columns using the conventions of Appendix B §1.
5.  All examples use synthetic values.

------------------------------------------------------------------------

# PART I — BUSINESS

## 1. Purpose and Scope

### 1.1 Purpose

Notification Services lets platform modules (Provider Enrollment, Provider Management, Plan Management and the shared services) **define notification events**, **subscribe recipients** (email and SMS), **post event occurrences**, and have **notifications delivered** over email (SMTP) and SMS. It also performs **SLA monitoring** of scheduled events that fail to occur and **retention/purge** of aged tracking records. It keeps a full **delivery audit** of every message sent.

> Other modules decide **what happened** (an enrollment moved to screening, a provider was approved). Notification Services decides **who is told, over which channel, and whether it was delivered**, and keeps the record of it.

### 1.2 Capabilities in Scope

| **Capability** | **Description** |
|----|----|
| Event definitions | Named, subsystem-scoped notification events with a message template, category, SLA flag and a run schedule (day-of-week / day-of-month / expected run time) |
| Subscriptions | Recipient subscriptions to an event, matched by explicit event id or by subsystem / category / "event-name-contains" rule; per-subscription email and SMS channel selection |
| Subscribers | Reusable recipient records holding an email address and an SMS address |
| Posted events | Occurrences of an event ("event tracking"), posted by producers or by the SLA scan, with a custom message and the resolved template message |
| Email delivery | Delivery over **SMTP**, kept exactly as current state (same server and configuration), behind an `IEmailSender` abstraction |
| SMS delivery | Delivery over the existing **SMS gateway REST API** (`X-API-Key` / `X-App-Name`), behind an `ISmsSender` abstraction |
| Recipient allow-listing | Recipient domain allow-list filtering (`ALLOWED_EMAIL_DOMAINS`) carried forward |
| SLA monitoring | Detects scheduled SLA events that did not post within their window and raises a "failed to occur as scheduled" notification |
| Retention / purge | Deletes aged, non-archived tracking records on a retention window |
| Delivery audit | Per-message and per-recipient audit (`from`, `subject`, `message`, `to`, `mail type`, timestamps), queryable through an audit endpoint |
| Legacy SOAP compatibility **[New in V2]** | Temporary SOAP endpoint for the existing `INotificationService` callers, backed by the same business layer as REST, retired operation by operation (§8.7) |

### 1.3 Ownership Boundary

| **Correspondence Management (CM-CORE) owns** | **Notification Services (CM-NOTE) owns** |
|----|----|
| Templated **correspondence letters / documents** (formerly SSRS `ReportExecution2005.asmx`), rendered through CaaS (ADR-039, ADR-019/021) | Notification event catalogue |
| Notice templates in S3, tenant template selection | Subscriptions and subscribers |
| Document fulfilment and mail channel | Posted-event tracking and SLA monitoring |
|  | Email (SMTP) and SMS delivery of event notifications |
|  | Delivery audit |

Notification Services generates no SSRS/rendered correspondence documents itself. Where a notification needs a rendered letter, Notification Services raises the event and **CM-CORE Correspondence Service** produces and fulfils the document (ADR-039). Notification Services never writes provider, plan or enrollment business data.

### 1.4 Out of Scope

- Authoring the business meaning of an event (owned by the producing module).
- Correspondence **document rendering** and physical mail fulfilment (CM-CORE Correspondence Service / CaaS, ADR-039).
- Member/beneficiary communications and any PHI; the platform handles provider PII only (ARB §8.1).
- The legacy **CQRS event store** (`COMMITS`, `SNAPSHOTS`, `EVENT_AUDIT`) and aggregate/projection machinery — not reproduced (ADR-041).
- **[New in V2]** Re-hosting `INotificationCommandService`, `INotificationQueryService` and `IEventDistribution` on SOAP. No consumer of these contracts was found (`mms-cms-note-consumers.html`, `NotificationEventService-CQRS-Relationship.html`); see §8.7.6.

### 1.5 Business Objects

| **Object** | **Source** | **Purpose** |
|----|----|----|
| Event | Notification Services (seeded + maintained) | A named notification trigger with schedule and SLA metadata |
| Subscription | Notification Services | Binds a subscriber to an event (by id or match rule) and selects channels |
| Subscriber | Notification Services | A reusable recipient (email address, SMS address) |
| Posted Event (tracking) | Producers (events or legacy SOAP) or the SLA scan | A recorded occurrence of an event, awaiting or having completed notification |
| Notification Audit | Notification Services | The record of a sent message |
| Receiver Audit | Notification Services | The per-recipient record (to / cc / bcc, mail type) of a sent message |

Relationship chain: `Event → Subscription → Subscriber`, and `Event → Posted Event → Notification Audit → Receiver Audit`.

## 2. Notification Dispatch

### 2.1 Subscription Matching

When an event is posted, recipients are resolved from active subscriptions using the legacy three-rule match (any rule matching includes the subscriber), evaluated against the posted event's `event id`, `subsystem`, `category` and `event name`:

| **Precedence** | **Match rule** |
|----|----|
| 1 | Exact `event_id` subscription |
| 2 | `subsystem` + `category` subscription |
| 3 | `event_name_contains` text match |

A subscriber may be reached once per posted event even if more than one rule matches (de-duplicated by subscriber and channel). Only **Active** subscriptions, subscribers and events take part.

### 2.2 Channel Selection

- A subscription carries an email address and, when `send_sms = true`, an SMS address.
- Email is delivered over **SMTP** through `IEmailSender`; SMS is delivered over the **SMS gateway** through `ISmsSender`.
- Recipient email addresses are filtered against the **allow-list** (`ALLOWED_EMAIL_DOMAINS`, env/secret-sourced) before send; a recipient outside the allow-list is dropped and the drop is logged. If the allow-list removes every recipient, the send is skipped (no partial-send failure).
- Per-tenant **feature flags** (Tenant Registry `tenant_feature_flags`, ADR-007; `hpp_feature_flags_client`, ADR-025; channel selection per ADR-039) may enable or disable a channel for a tenant without redeployment.

### 2.3 Idempotency of Dispatch

- Each posted event is notified **once**: the dispatch marks `notification_created` on the tracking row in the same transaction that records the audit, so a re-run never re-sends.
- The dispatch worker is idempotent on `posted_event_id`; a replayed trigger returns the original result.

## 3. Notification Lifecycle

### 3.1 Lifecycle-Governed Records

The lifecycle applies to **posted events** (event tracking). **Events, subscriptions and subscribers** keep their legacy maintenance behaviour (add, update, validate, soft-delete / inactivate) and are not governed by the posted-event lifecycle.

### 3.2 Posted-Event Statuses

| **Status** | **Actor** | **Meaning** |
|----|----|----|
| Posted | Producer / SLA scan | Occurrence recorded in tracking; not yet notified (`is_notified = false`) |
| Notified | Dispatch worker | Notification sent; `notification_created` set |
| MissedSLA | SLA scan (Glue job → Domain API) | Marked when a scheduled SLA event did not occur in its window (`missed_sla`) |
| Archived | Retention | Flagged `archive = 'Y'`; excluded from purge |
| Purged | Purge (Glue job → Domain API) | Aged, non-archived tracking row deleted |

### 3.3 Transitions

```mermaid
stateDiagram-v2
    [*] --> Posted : PostEvent / SendAndPostSubscribedEvent / SLA scan
    Posted --> Notified : Dispatch (email/SMS sent, audit written)
    Posted --> MissedSLA : SLA scan via Domain API (no occurrence in window)
    MissedSLA --> Notified : Dispatch of the SLA-miss notification
    Notified --> Archived : Archive flag set
    Notified --> Purged : Purge via Domain API (retention passed, archive = 'N')
    Archived --> [*]
    Purged --> [*]
```

Lifecycle rules:

1.  A posted event is notified exactly once (§2.3); the notify mark and the audit write are in one transaction.
2.  Soft-deleted / inactive events, subscriptions and subscribers are never selected for dispatch.
3.  Records are never hard-deleted except by the purge operation (§3.4); history is preserved in the audit tables.
4.  Every delivery (success or failure) writes a `nt_notification_audit` row and its `nt_receiver_audit` rows.
5.  A scheduled SLA event with no occurrence within `expected run time + grace` is posted as a "failed to occur as scheduled" event and then dispatched.

### 3.4 Retention and Purge

| **Aspect** | **Rule** |
|----|----|
| Definition | Scheduled deletion of aged tracking rows, executed by the Domain API when the purge Glue job calls it (§11) |
| Window | Rows older than `DaysToKeepBeforePurge` (tenant setting) |
| Exclusion | Rows with `archive = 'Y'` are kept |
| Audit | Delivery audit (`nt_notification_audit`, `nt_receiver_audit`) is **not** purged; it is retained 7 years (ADR-016) |

### 3.5 Phase 1 Screens

| **Screen** | **Type** | **Backing data** |
|----|----|----|
| Event Notification Search / Tracking | Rebuilt from legacy | `nt_event`, `nt_event_tracking` through the query endpoints |
| Event (Service) Configuration — add / edit / inactivate | Rebuilt from legacy | `nt_event` |
| Subscription Details — add / edit | Rebuilt from legacy | `nt_event_subscription` |
| Subscriber Search — add / edit / inactivate | Rebuilt from legacy | `nt_subscriber` |
| Delivery Audit | New | `nt_notification_audit`, `nt_receiver_audit` |
| Dispatch / DLQ status | New | Outbox / dispatch status and the consumer DLQ |

Dropdown values (subsystem, category, run-schedule, channel) come from DataLists / Tenant Registry; they are never hard-coded.

## 4. Business Rules

### 4.1 Rules Placement

- Notification Services has **no InRule dependency**. Structural rules (required fields, valid enums, address format, match evaluation, schedule evaluation, allow-list filtering, idempotency) are implemented in the **shared `Notification.Domain` project** and orchestrated by the **shared `Notification.Application` layer** (§8.7). **[Changed in V2]** No rule is implemented in a host (REST controller, SOAP adapter, worker) or in a Glue job.
- Where a producing module's event requires conditional content or routing, that logic stays with the producer; Notification Services only matches subscriptions and delivers.

### 4.2 Business Rules Catalogue

Each rule is implemented in exactly one place in `Notification.Domain` / `Notification.Application`, with its id in a comment and in the name of at least one test.

| **ID** | **Rule** | **Enforced in** |
|----|----|----|
| BR-001 | An event requires a non-empty `event_name` and `subsystem` | Notification Service |
| BR-002 | An event's run schedule / SLA fields are internally consistent (a scheduled SLA event has a run time) | Notification Service |
| BR-003 | A subscription must reference a valid subscriber and either an `event_id` or a match rule (subsystem/category/name-contains) | Notification Service |
| BR-004 | A subscriber requires a valid email address; an SMS address is required when any subscription sets `send_sms = true` | Notification Service |
| BR-005 | Email and SMS addresses are validated for format before persistence and before send | Notification Service |
| BR-006 | Only Active events, subscriptions and subscribers take part in dispatch | Dispatch |
| BR-007 | Subscription matching follows the three-rule precedence (§2.1); a subscriber is reached once per posted event per channel | Dispatch |
| BR-008 | Recipient email addresses are filtered against `ALLOWED_EMAIL_DOMAINS`; excluded recipients are dropped and logged | Dispatch |
| BR-009 | If the allow-list removes all recipients, the send is skipped (not an error) | Dispatch |
| BR-010 | A posted event is notified exactly once; the notify mark and audit write are one transaction | Dispatch |
| BR-011 | Every send (success or failure) writes `nt_notification_audit` and `nt_receiver_audit` | Dispatch |
| BR-012 | A scheduled SLA event with no occurrence in its window is posted as "failed to occur as scheduled" and dispatched | Notification Service (SLA scan endpoint, called by the SLA Glue job) **[Changed in V2]** |
| BR-013 | Purge deletes only tracking rows older than `DaysToKeepBeforePurge` with `archive = 'N'` | Notification Service (purge endpoint, called by the purge Glue job) **[Changed in V2]** |
| BR-014 | Delivery audit is retained 7 years and is never purged | Notification Service (purge endpoint) **[Changed in V2]** |
| BR-015 | Soft-delete / inactivate preserves history; records are not hard-deleted outside retention | All services |
| BR-016 | Data of one tenant is never visible to another tenant | All services |
| BR-017 | Tenant and user come only from the authenticated context (JWT); any tenant field in a request body (REST) or operation parameter (SOAP) is never used to select data — a mismatching SOAP `tenantId` is rejected (§8.7.4) | All services |
| BR-018 | Exact duplicate event / subscriber records are rejected | Notification Service |
| BR-019 | Dispatch is idempotent on `posted_event_id`; consumers idempotent on `event_id` | Dispatch |
| BR-020 | A channel disabled by a tenant feature flag is not used | Dispatch |
| BR-021 **[New in V2]** | The same operation produces the same validation result, business outcome and persisted data whether called through SOAP or REST (all logic in the shared layer) | Shared application layer |
| BR-022 **[New in V2]** | A data change and the outbox event(s) that assert it are saved in **one** database transaction; no event asserting a change is published any other way | Shared application layer |
| BR-023 **[New in V2]** | Glue jobs never write to the tenant database or the outbox; every batch write is a Domain API call | Batch jobs / Notification Service |
| BR-024 **[New in V2]** | Batch endpoints are idempotent: repeating an SLA scan for the same window never posts a second "failed to occur" row; repeating a purge never deletes a row outside BR-013 | Notification Service |

### 4.3 Inbound Events Consumed

| **Event from other modules** | **Notification Services behaviour** |
|----|----|
| `enrollment.workflow.*` / `provider.*` / `plan.*` occurrence events (producers) | Post a tracking row for the mapped notification event (`nt_event_tracking`), then dispatch to matched subscribers |
| `correspondence.requested.*` (where a notification needs a rendered letter) | Publish/relay to CM-CORE Correspondence Service; Notification Services does not render the document (ADR-039) |

The 16 seeded `ProviderEnrollment` (`PEWrkflw*`) events are migrated as event definitions and continue to drive enrollment notifications: 14 from `SP78_01_EVENT_INSERT.sql`, plus `PEWrkflwScreeningCheckAged` (`SP91_01_EVENT_INSERT.sql`) and `PEWrkflwRTPSubmitted` (`SP92_01_EVENT_INSERT.sql`) (`components/db/oracle` and `components/db/mssql`, `Sql Scripts/Data`). `SP78` first deletes every `EVENT_NAME like 'PEWrkflw%'`, so the seed order is SP78 → SP91 → SP92.

### 4.4 Reference Data

Notification Services holds no national reference data. Subsystem, category, run-schedule and channel value lists come from the shared DataList / Tenant Registry surfaces.

### 4.5 Workflows and Operations

| **Workflow** | **Domain operation** | **Entry points [Changed in V2]** |
|----|----|----|
| WF-01 Define / update event | `CreateEvent`, `UpdateEvent`, `InactivateEvent` | REST, SOAP (temporary) |
| WF-02 Create / update subscriber | `CreateSubscriber`, `UpdateSubscriber`, `InactivateSubscriber` | REST, SOAP (temporary) |
| WF-03 Create / update subscription | `CreateSubscription`, `UpdateSubscription` | REST, SOAP (temporary) |
| WF-04 Post event occurrence | `PostEvent`, `SendAndPostSubscribedEvent` | REST, SOAP (temporary), occurrence-event consumer |
| WF-05 Dispatch notifications | `DispatchPostedEventNotifications` | Worker (consumer / dispatch) |
| WF-06 Send ad-hoc email | `SendEmail` | REST, SOAP (temporary) |
| WF-07 Send ad-hoc SMS | `SendSms` | REST, SOAP (temporary) |
| WF-08 SLA monitoring | `ScanScheduledEventSla` | REST, called by the SLA Glue job |
| WF-09 Retention / purge | `PurgeTrackedEvents` | REST, called by the purge Glue job |
| WF-10 Query delivery audit | `GetNotificationAudit` | REST |

Every operation above is one use case in the shared application layer; the entry points only map to and from it (§8.7).

------------------------------------------------------------------------

# PART II — TECHNICAL

## 5. Architecture Overview

### 5.1 Architecture Classification [Changed in V2]

**CRUD Architecture (no CQRS, ADR-041) + Shared Application/Business Layer behind thin REST and (temporary) SOAP hosts + Entity Framework Core 10 on a Single Aurora PostgreSQL Datastore (Database-per-Tenant, ADR-012) + Transactional Outbox as the only path to the event backbone + Event-Driven Notification Dispatch + Pluggable Delivery Channels (SMTP email behind `IEmailSender`; SMS gateway behind `ISmsSender`) + Event Adapter Eventing (Amazon SNS/SQS or Amazon MSK, ADR-002) + Scheduled SLA/Purge jobs that call the Domain API (AWS Glue + Airflow/MWAA, ADR-010) + NestJS 10 BFF + .NET 10 APIs (ADR-022, ADR-004).**

- **Pure CRUD, one shared layer.** All validation, business rules and persistence live in the shared `Notification.Application` / `Notification.Domain` / `Notification.Infrastructure` projects. The legacy CQRS aggregate / projection / event-store machinery is **not** reproduced (ADR-041).
- **Entity Framework Core (C1).** Data access is EF Core 10 (`NotificationDbContext`) over the tenant database (schema `note`). Npgsql is used only as the EF Core provider (`Npgsql.EntityFrameworkCore.PostgreSQL`); application code has no hand-written Npgsql/ADO.NET repositories.
- **Separate thin hosts (C2).** A **REST host** (ASP.NET Core controllers) and a **temporary SOAP host** (CoreWCF, legacy `INotificationService` contract) both call the shared layer in-process. The SOAP host never calls the REST API. A **worker host** runs the occurrence-event consumer, the Dispatch worker and the Outbox Relay over the same shared layer.
- **Glue calls the Domain API (C3).** SLA monitoring and purge are scheduled by Airflow and executed as Glue jobs that call REST endpoints; Glue has no write access to the database or the outbox.
- **Outbox-only publishing (C4).** Every state change writes its outbox row(s) in the same EF Core transaction. Only the Outbox Relay publishes to the Event Adapter. REST and SOAP hosts have no publish permission on the backbone.
- Delivery is **event-driven**: producing modules publish occurrence events; Notification Services consumes them, posts tracking rows and dispatches to matched subscribers.
- **SMTP is kept exactly as current state** (same server and configuration) behind `IEmailSender`; SMS keeps the existing gateway behind `ISmsSender`. Only the delivery plumbing is swapped (`Proposed_Future_State_SMS_Email.html`).
- No synchronous calls **to** other domains (ADR-002). Tenant Registry and Feature Flags are CM-CORE shared services (ADR-007, ADR-025; ARB §3.4).
- **No inbound access from systems outside the platform.** Inbound callers are: the BFF (REST), the module's own Glue jobs (REST), and — temporarily — the existing in-platform legacy SOAP callers (§8.7.6).

### 5.2 Technology Stack [Changed in V2]

| **Layer** | **Technology** |
|----|----|
| Frontend | Next.js 15.5, React 19.2, TypeScript 5.6, Module Federation (`@module-federation/nextjs-mf`), `@mms/ui-kit`, Tailwind CSS 3.4, TanStack React Query 5, React Hook Form 7 + Zod 3, OpenTelemetry JS, Jest + React Testing Library, Playwright, Node ≥ 20 |
| BFF | NestJS 10.4 on Express, TypeScript 5.6, `@nestjs/swagger`, class-validator, class-transformer, jose (JWT), AWS SDK v3 + `aws4` (SigV4), Redis 4.7 client (Amazon ElastiCache), OpenTelemetry Node SDK, Jest + Supertest |
| Domain API — shared layer | .NET 10 (`net10.0`) class libraries `Notification.Application`, `Notification.Domain`, `Notification.Infrastructure`; **Entity Framework Core 10** with the **`Npgsql.EntityFrameworkCore.PostgreSQL`** provider; **`IEmailSender`** (MailKit or `System.Net.Mail.SmtpClient`) and **`ISmsSender`** (`IHttpClientFactory`); OpenTelemetry .NET; build settings: `Nullable` enabled, `ImplicitUsings` enabled, `TreatWarningsAsErrors`, analyzers at `latest-recommended` |
| Domain API — REST host | ASP.NET Core Web API (controllers), Swashbuckle (Swagger/OpenAPI), ProblemDetails |
| Domain API — SOAP host (temporary) | **CoreWCF** on ASP.NET Core, `BasicHttpsBinding`, legacy `INotificationService` contract and data contracts |
| Worker host | .NET 10 Generic Host (`BackgroundService`): occurrence-event consumer, Dispatch worker, Outbox Relay; Event Adapter used **only** by the Outbox Relay (publish) and the consumer (receive) |
| Native AOT | **Not used** for the three hosts: CoreWCF and EF Core are not supported under .NET Native AOT for production use, so the hosts run as JIT container images on EKS Auto Mode (ADR-004). This deviates from the ARB "Native AOT by default" stance and is recorded against risk T-004 (Appendix G) |
| Email transport | **SMTP** — unchanged server / port / credentials / `FromAddress`; client library swappable behind `IEmailSender` (MailKit recommended, `SmtpClient` acceptable for lift-and-shift) |
| SMS transport | Existing **SMS gateway REST API** over HTTPS (`X-API-Key`, `X-App-Name`), via `IHttpClientFactory` behind `ISmsSender` |
| Schema migrations | **Alembic** (authoritative, ADR-007/ADR-013), applied per tenant database; EF Core migrations are **not** used (§9.4) |
| Database | Amazon Aurora PostgreSQL, Database-per-Tenant (ADR-012) |
| Messaging | Enterprise Event Backbone through the Event Adapter; transports **Amazon SNS/SQS** and **Amazon MSK (Kafka)** (ADR-002) |
| Batch | AWS Glue Spark (Python 3.12) jobs that call the Domain API over HTTPS, orchestrated by Apache Airflow (Amazon MWAA) (ADR-004, ADR-010); job type is an open item (§15.4) |
| Runtime | Amazon EKS Auto Mode (shared cluster, `notification` namespace), AWS API Gateway + AWS WAF, KEDA; frontend on Amazon S3 + CloudFront (ADR-005, ADR-011) |
| Identity | **IRM broker** — OIDC identity broker (not the identity provider), federating to state IdPs and the Gainwell IdP (Microsoft Entra ID); issues JWTs with `tenant_id`, `sub` and `roles`; FAPI 2.0 (Authorization Code + PKCE + PAR) for users; client-credentials tokens for Glue jobs (ADR-014) |
| Observability | OpenTelemetry → Amazon CloudWatch (logs, metrics, traces); PII redacted by `hpp_observability` (ADR-016) |
| Delivery | GitHub Actions, Terraform, Docker + Amazon ECR, JFrog Artifactory (ADR-015). ADR-015's SAM / CodeDeploy canary + linear covers Lambda only; the EKS release and rollback tool is an open item (ARB §4.9 gap, §15.4) |

> **Open item (architects):** ADR-039 states that platform notification/correspondence **email** is fulfilled by the CM-CORE Correspondence Service through **CaaS**. The provided `Proposed_Future_State_SMS_Email.html` requires **keeping SMTP** in the Notification module. This document follows the proposal (SMTP behind `IEmailSender`) and treats CaaS fulfilment as an alternative delivery provider selectable per tenant by feature flag. See §15.4.

### 5.3 Request and Event Flow [Changed in V2]

```text
SOAP caller (legacy module) → SOAP Host (CoreWCF) → SOAP contract adapter ──┐
                                                                            ├→ Shared application/business layer (CRUD, no CQRS)
REST caller (BFF, Glue jobs) → REST Host (ASP.NET Core) → REST controller ──┘        → EF Core → DB + Outbox (same transaction)

Producing module → occurrence event (Event Adapter) → Worker: occurrence consumer ──→ Shared layer → EF Core → DB + Outbox
                                                      Worker: Dispatch worker ─────→ Shared layer → IEmailSender → SMTP (unchanged)
                                                                                                  → ISmsSender  → SMS gateway
                                                      Worker: Outbox Relay ─────────→ Event Adapter → SNS/SQS or MSK (notification.* events)

Airflow (MWAA) → Glue job → REST Host (/v1/sla-scans, /v1/posted-events:purge) → Shared layer → EF Core → DB + Outbox
```

```mermaid
flowchart LR
    Users["Users (ops, config)"]
    CF["CloudFront + Next.js 15 shell"]
    UI["mfe-notifications"]
    BFF["NestJS 10 BFF / Notification module"]
    LEG["Legacy SOAP callers / Core, PE, FileTransfer, IM, INX, ADM"]
    REST["REST Host / ASP.NET Core controllers"]
    SOAP["SOAP Host (temporary) / CoreWCF adapter"]
    APP["Shared application / business layer / CRUD, no CQRS"]
    EF["EF Core 10 / NotificationDbContext"]
    DB[("Aurora PostgreSQL / db_{tenant_id}_note · schema note / business rows + audit + nt_outbox_event")]
    WRK["Worker host / consumer · dispatch · Outbox Relay"]
    EMAIL["IEmailSender → SMTP (unchanged)"]
    SMS["ISmsSender → SMS gateway"]
    EB["Event Adapter / SNS/SQS or MSK"]
    PROD["Producing modules / CM-PE · CMS-PM · CM-PL"]
    CORR["CM-CORE Correspondence (CaaS)"]
    MWAA["Airflow (MWAA)"]
    GLUE["Glue jobs / SLA scan · purge"]
    Users --> CF --> UI --> BFF --> REST
    LEG --> SOAP
    REST --> APP
    SOAP --> APP
    WRK --> APP
    APP --> EF --> DB
    APP --> EMAIL
    APP --> SMS
    PROD --> EB
    EB -->|"occurrence events"| WRK
    DB -->|"unpublished outbox rows"| WRK
    WRK -->|"Outbox Relay publishes"| EB
    EB --> CORR
    MWAA --> GLUE -->|"HTTPS + JWT"| REST
```

### 5.4 C1 — System Context [Changed in V2]

```mermaid
flowchart LR
    Ops["Operations / Config staff / (browser)"]
    NOTE["Notification Services (CM-NOTE) / events, subscriptions, posted events, / dispatch, SLA, purge, audit"]
    IdP["IRM broker (OIDC) / JWT with tenant_id, sub, roles"]
    Tenant["Tenant Registry / (tenant config, DB routing, feature flags)"]
    PROD["Producing modules / CM-PE · CMS-PM · CM-PL"]
    LEG["Legacy SOAP callers (temporary) / Core EAI + UX, PE, FileTransfer, IM, INX, ADM"]
    SMTP["SMTP server / (unchanged)"]
    GW["SMS gateway"]
    CORR["CM-CORE Correspondence / (CaaS)"]
    CW["Amazon CloudWatch / (logs, metrics, traces, alarms)"]
    Ops -->|"Maintain events, subscriptions; / view tracking and audit"| NOTE
    NOTE -->|"Sign-in, JWT validation"| IdP
    NOTE -->|"Resolve tenant DB and flags"| Tenant
    PROD -->|"occurrence events (Event Adapter)"| NOTE
    LEG -->|"INotificationService SOAP / (PostEvent, CRUD, SendEmail)"| NOTE
    NOTE -->|"email (SMTP)"| SMTP
    NOTE -->|"SMS (HTTPS)"| GW
    NOTE -->|"correspondence.requested.* (events, via outbox)"| CORR
    NOTE -->|"notification.* events (via outbox)"| PROD
    NOTE -->|"OpenTelemetry"| CW
```

| **External actor / system** | **Interaction with Notification Services** |
|----|----|
| Ops / config staff | Use `mfe-notifications` in the browser through the NestJS BFF |
| IRM broker | Brokers sign-in to the state IdP or Gainwell IdP; issues the JWT used on every call (ADR-014) |
| Tenant Registry | Resolves the tenant database, schema version and feature flags (ADR-007) |
| Producing modules | Publish occurrence events consumed by Notification Services (ADR-002) |
| Legacy SOAP callers **[New in V2]** | Call the temporary SOAP host with the unchanged `INotificationService` contract until each operation is retired (§8.7.6) |
| SMTP server | Receives email, unchanged server / config |
| SMS gateway | Receives SMS over HTTPS REST |
| CM-CORE Correspondence | Renders and fulfils letters when a notification needs a document (ADR-039) |
| CloudWatch | Receives all telemetry; raises alarms (ADR-016) |

### 5.5 C2 — Container View [Changed in V2]

```mermaid
flowchart LR
    subgraph Shared["Shared platform services"]
        IdP["IRM broker (OIDC)"]
        TR["Tenant Registry + Feature Flags"]
        CORR["CM-CORE Correspondence (CaaS)"]
        CW["CloudWatch"]
    end
    subgraph Batch["Batch"]
        MWAA["Airflow (MWAA)"]
        Glue["Glue jobs (Python 3.12) / SLA scan · purge / no DB credentials"]
    end
    subgraph Messaging["Enterprise Event Backbone"]
        EA["Event Adapter / SNS/SQS or MSK / pp.notification.events + DLQ"]
    end
    subgraph Data["Data"]
        TDB[("Aurora PostgreSQL / db_{tenant_id}_note · schema note / business + audit + nt_outbox_event")]
        Redis["ElastiCache Redis / BFF cache · idempotency keys"]
    end
    subgraph EKS["Amazon EKS (shared cluster)"]
        subgraph NS["notification namespace"]
            API["notification-api (REST host) / /v1/events, /v1/subscriptions, /v1/subscribers, / /v1/posted-events, /v1/notifications, / /v1/audit, /v1/sla-scans"]
            SOAPH["notification-soap-host (temporary) / CoreWCF · INotificationService"]
            WRK["notification-worker / occurrence consumer · Dispatch worker · / Outbox Relay"]
            LIB["Shared libraries (in each host) / Application · Domain · Infrastructure (EF Core) / IEmailSender · ISmsSender"]
        end
        BFF["NestJS 10 BFF / (shared, Notification module)"]
    end
    subgraph Edge["Edge (AWS)"]
        CF["CloudFront + S3 / Next.js 15 shell + mfe-notifications"]
        AGW["API Gateway + WAF"]
        IAGW["Private API Gateway / native JWT authorizer (ADR-008) / + regional WAF (ADR-031) / (legacy SOAP callers, Glue)"]
    end
    Browser["Browser"] --> CF
    Browser -->|"/api/notification/**"| AGW --> BFF
    BFF -->|"SigV4 + JWT"| API
    BFF --> Redis
    BFF --> IdP
    LegacyCallers["Legacy SOAP callers"] --> IAGW --> SOAPH
    MWAA --> Glue -->|"HTTPS + JWT"| IAGW --> API
    API -.->|"in-process"| LIB
    SOAPH -.->|"in-process"| LIB
    WRK -.->|"in-process"| LIB
    LIB -->|"EF Core"| TDB
    LIB --> TR
    LIB --> SMTP["SMTP server (unchanged)"]
    LIB --> GW["SMS gateway"]
    EA -->|"occurrence events"| WRK
    WRK -->|"Outbox Relay (only publisher)"| EA
    EA -->|"correspondence.requested.*"| CORR
    API --> CW
    SOAPH --> CW
    WRK --> CW
    Glue --> CW
```

| **Container** | **Technology** | **Responsibility** |
|----|----|----|
| Shell + `mfe-notifications` | Next.js 15, React 19, Module Federation, S3 + CloudFront | Notification admin / tracking / audit screens |
| NestJS BFF (shared) | NestJS 10, Express, jose, Redis, OpenTelemetry | Auth, aggregation, view models, orchestration, errors |
| `notification-api` (REST host) | .NET 10 ASP.NET Core | REST controllers only: map HTTP contracts, ProblemDetails, auth/tenant context; calls the shared layer |
| `notification-soap-host` (temporary) | .NET 10 CoreWCF | SOAP contract adapter only: map legacy SOAP contracts, faults, auth/tenant context; calls the shared layer; never calls the REST API |
| `notification-worker` | .NET 10 Generic Host | Occurrence-event consumer, Dispatch worker, Outbox Relay (the only backbone publisher) |
| Shared libraries | `Notification.Application`, `Notification.Domain`, `Notification.Infrastructure` (EF Core 10) | All use cases, validation, business rules, persistence, outbox writes, delivery senders |
| `IEmailSender` / `ISmsSender` | MailKit / `SmtpClient`; `IHttpClientFactory` | Pluggable email (SMTP) and SMS (gateway) delivery |
| Tenant database | Aurora PostgreSQL `db_{tenant_id}_note`, schema `note` | All tenant operational data, audit, outbox |
| Redis | Amazon ElastiCache | BFF response cache, idempotency keys |
| Event Backbone | Event Adapter over SNS/SQS or MSK | Inbound occurrence events and outbound `notification.*` events, DLQs |
| Batch | Airflow (MWAA), AWS Glue | SLA scan and purge jobs that call `notification-api` |

## 6. Frontend

- Notification screens are the Module Federation remote **`mfe-notifications`**, loaded at runtime by the shared Next.js shell alongside the other remotes. One deployment serves all tenants (ADR-011).
- The remote exposes `./App`, mounted by the shell under `/notifications/[[...slug]]` behind `RequireAuth`; sub-routes are internal to the remote.
- The remote calls **only** the NestJS BFF (`/api/notification/**`); it never calls the .NET API directly. Remotes never import each other; cross-remote interaction uses the shell event bus.
- Server state with TanStack React Query; forms with React Hook Form + Zod; shared components from `@mms/ui-kit`; styling with Tailwind CSS.
- Errors are RFC 7807 ProblemDetails; `400` shows field errors from `errors`.
- Static export to S3 + CloudFront with content-hashed `remoteEntry.js`.
- WCAG 2.2 AA and Section 508; axe-core and Lighthouse CI on every pull request; Playwright end-to-end tests (ADR-032).

## 7. BFF

### 7.1 Responsibilities

Notification Services uses the **shared NestJS 10 BFF** and adds a **Notification module** to it. There is no separate Notification BFF deployment. The BFF has no database access (ADR-011). The BFF calls only the REST host; it never calls the SOAP host.

| **\#** | **Responsibility** | **What the Notification module does** |
|----|----|----|
| 1 | Authentication & Authorization | Validates the JWT with jose (IRM broker JWKS); propagates `sub`, `roles`, `tenant_id`; CSRF guard on mutating calls; checks scopes before forwarding (Appendix D) |
| 2 | API Aggregation | Combines event, subscription, subscriber and audit responses into one screen response |
| 3 | View Model Transformation | Shapes Appendix F responses into screen view models |
| 4 | Orchestration | Coordinates multi-step operations (e.g. create subscriber → create subscription); business rules stay in the domain service |
| 5 | Error Handling | RFC 7807 ProblemDetails, correlation id on every request and response, errors reported through OpenTelemetry |

Pipeline: CorrelationIdMiddleware → SessionMiddleware (tenant resolution) → CsrfGuard / JwtAuthGuard → controller → ProblemDetailsExceptionFilter. Resiliency: retry with exponential backoff (3 attempts), circuit breaker per downstream client, 5 s timeout, rate limiting. Redis response cache with tenant-prefixed keys for event / DataList lookups.

### 7.2 Routes

| **BFF route** | **Methods** | **Forwards to** |
|----|----|----|
| `/api/notification/events/**` | GET, POST, PATCH | REST host `/v1/events` |
| `/api/notification/subscriptions/**` | GET, POST, PATCH | REST host `/v1/subscriptions` |
| `/api/notification/subscribers/**` | GET, POST, PATCH | REST host `/v1/subscribers` |
| `/api/notification/posted-events/**` | GET, POST | REST host `/v1/posted-events` |
| `/api/notification/notifications/**` | POST | REST host `/v1/notifications` (send email / SMS) |
| `/api/notification/audit/**` | GET | REST host `/v1/audit` |

The batch endpoints (`/v1/sla-scans`, `/v1/posted-events:purge`) are **not** exposed through the BFF; only Glue jobs call them (§11).

### 7.3 Contract Governance

- Every domain API has an OpenAPI 3.0 document in `api-specification/` (Appendix F), written before implementation (ADR-033).
- The BFF uses TypeScript clients generated from those documents; the .NET service implements them.
- CI runs an OpenAPI diff on every pull request; a breaking change fails the build unless the path version changes (`/v1/` → `/v2/`). Consumer contract tests run in addition (ADR-015, ADR-029).
- **[New in V2]** The SOAP host's WSDL is captured from the running legacy `NotificationService.svc` and checked into `api-specification/legacy-soap/`. CI compares the CoreWCF WSDL with it; any change other than the removal of a retired operation fails the build (§8.7.5).

## 8. Domain Services

### 8.1 Services [Changed in V2]

| **Service** | **Base routes** | **Owns** | **Model** |
|----|----|----|----|
| Notification Service | REST: `/v1/events`, `/v1/subscriptions`, `/v1/subscribers`, `/v1/posted-events`, `/v1/notifications`, `/v1/audit`, `/v1/sla-scans`, `/v1/dlq`; SOAP (temporary): `/NotificationService` (`INotificationService`) | Event catalogue, subscriptions, subscribers, posted-event tracking, dispatch, email/SMS delivery, delivery audit, SLA scan, purge | CRUD + event-driven dispatch |

The single Notification Service is built as **one shared layer and three hosts**, all .NET 10 on EKS (`notification` namespace):

| **Part** | **Kind** | **Contains** |
|----|----|----|
| `Notification.Domain` | Library | Entities, value objects, business rules (BR ids), match + schedule evaluation |
| `Notification.Application` | Library | One use case per operation (§4.5); validation; transaction boundary; outbox writes; tenant/user context abstraction |
| `Notification.Infrastructure` | Library | EF Core `NotificationDbContext` and entity configurations, `ConnectionRouter` (`hpp_db`) integration, `IEmailSender`, `ISmsSender`. It has **no** Event Adapter publish dependency |
| `notification-api` | REST host | Controllers, ProblemDetails mapping, JWT auth, OpenAPI |
| `notification-soap-host` | SOAP host (temporary) | CoreWCF service implementing `INotificationService`, data-contract mapping, fault mapping, auth/tenant context |
| `notification-worker` | Worker host | Occurrence-event consumer, Dispatch worker, Outbox Relay (the only code that references the Event Adapter publish API) |

| **Publisher** | **Events published (always through `nt_outbox_event` → Outbox Relay)** | **Events consumed** |
|----|----|----|
| Notification Service | `notification.event.updated.v1`, `notification.subscription.updated.v1`, `notification.posted.v1`, `notification.dispatched.v1`, `notification.delivery_failed.v1`, `notification.sla_missed.v1`, `correspondence.requested.v1` | `enrollment.workflow.*`, `provider.*`, `plan.*` occurrence events (worker) |
| Notification Service, on behalf of batch runs **[Changed in V2]** | `notification.sla_scan.completed.v1`, `notification.purge.completed.v1` — written to the outbox by the SLA-scan / purge use cases when the Glue job's final page completes | — |

Glue jobs publish nothing to the backbone (§11).

### 8.2 API Standards

- URI versioning (`/v1/...`); contract-first OpenAPI 3.0 (ADR-004 §4.4).
- `Authorization: Bearer <JWT>` on every call; **tenant and user come only from the JWT**. Any `tenantId`, `TenantId` or `Requestor` field in a request body is ignored (ADR-023).
- `X-Correlation-Id` optional inbound, always returned.
- `X-Idempotency-Key` required on every endpoint that creates or changes state; duplicates within 24 h return the original result (Redis).
- Errors are `application/problem+json` (RFC 7807) with `errors: { "<field>": ["..."] }` for validation.
- Request validation runs before business logic.
- SOAP-specific standards are in §8.7 and Appendix A.6.

### 8.3 Legacy Interface Replacement [Changed in V2]

| **Legacy surface** | **Target** |
|----|----|
| `UX.Services` Web API 2 controllers, `UX.Providers` WCF proxies, `UX.Presentation` MVC/Razor | NestJS BFF Notification module + `mfe-notifications` |
| `INotificationService` (WCF `.svc` on IIS / CoreWCF / Service Fabric) | **REST** `/v1/events`, `/v1/subscriptions`, `/v1/subscribers`, `/v1/posted-events`, `/v1/notifications` (ADR-022) **and**, temporarily, the same SOAP contract on `notification-soap-host`; both call the same shared use cases (§8.7) |
| `INotificationCommandService` / `INotificationQueryService` (CQRS WCF) | Collapsed into the shared CRUD layer (ADR-041). **Not** re-hosted on SOAP: no consumer found in `mms-cms-note-consumers.html` |
| `IEventDistribution` / `NotificationEventService` | Occurrence events through the Event Adapter (§10); the in-process distributed-event framework is retired. **Not** re-hosted on SOAP: no publisher found in any analysed repository (`NotificationEventService-CQRS-Relationship.html`) |
| `CorrespondenceNotificationCommandHandler` + `SSRSProvider` (SSRS `ReportExecution2005.asmx`) | Letter rendering moves to **CM-CORE Correspondence Service / CaaS** (ADR-039, ADR-019/021); Notification Services raises `correspondence.requested.v1` (via outbox) and sends the covering email over SMTP |
| `HPP.NotificationServices.Main` (Service Fabric host) + CoreWCF host + IIS `.svc` host | Three containerized .NET 10 hosts on EKS Auto Mode — REST, SOAP (temporary), worker — over one shared layer (ADR-005, ADR-022) |
| `HPP.NotificationServices.ConsoleApp` batch jobs (notify / SLA / purge) | Dispatch becomes the worker's Dispatch worker; SLA monitoring and purge become Glue jobs on an Airflow DAG that **call the REST host** (§11) |
| `OracleDAOBase<T>` ADO.NET stored-proc path, EF Core `NotificationsDbContext` (net8.0 `HPP.*` projects; EF6 in the .NET Framework Service Fabric host), raw `CommandType.Text` audit insert | **EF Core 10 `NotificationDbContext`** on Aurora PostgreSQL (Npgsql EF Core provider), one model, one provider (§9.3) |
| `PKG_SYS_EVENTING.POST_EVENT`, `PKG_SYS_EVENTING.CREATE_NOTIFICATION_AUDIT` (Oracle PL/SQL) | Shared-layer use cases persisting through EF Core in one transaction with their outbox rows |
| `SmtpClient` in Library `NotificationService` | `IEmailSender` over SMTP (MailKit or `SmtpClient`) — same server/config (`Proposed_Future_State_SMS_Email.html`) |
| `SendSmsNotification` (`new HttpClient()` + `Task.Run(...).Result`, `#if DEBUG` cert bypass) | `ISmsSender` using `IHttpClientFactory`, async, no cert bypass |

### 8.4 Endpoints Without a Legacy Equivalent [Changed in V2]

These endpoints follow §8.2; their contract is Appendix F.

| **Method** | **Path** | **Caller** | **Purpose** |
|----|----|----|----|
| GET | `/v1/audit?eventId=&from=&to=` | BFF | Query delivery audit (`nt_notification_audit` ⋈ `nt_receiver_audit`) |
| GET | `/v1/posted-events/{id}/dispatch-status` | BFF | Dispatch / delivery status for a posted event |
| POST | `/v1/notifications/email` | BFF | Send an ad-hoc email (replaces `SendEmail`) |
| POST | `/v1/notifications/sms` | BFF | Send an ad-hoc SMS (replaces `SendSmsText`) |
| POST | `/v1/posted-events` | BFF, migrated SOAP callers | Post an occurrence (replaces `PostEvent` / `SendAndPostSubscribedEvent`) |
| GET | `/v1/dlq` | BFF | Occurrence-consumer dead-letter view |
| POST | `/v1/dlq/{eventId}:replay` | BFF | Replay a dead-lettered occurrence event |
| POST | `/v1/sla-scans` **[New in V2]** | SLA Glue job | Evaluate scheduled SLA events for a window; post "failed to occur as scheduled" rows (MissedSLA) with `notification.sla_missed.v1` outbox rows; paged (`batchSize`, `continuationToken`); idempotent per event and window (BR-024) |
| POST | `/v1/posted-events:purge` **[New in V2]** | Purge Glue job | Delete aged, non-archived tracking rows per tenant `DaysToKeepBeforePurge` (BR-013); paged; writes `notification.purge.completed.v1` to the outbox on the final page |

### 8.5 Security [Changed in V2]

- Every request carries a JWT; the BFF validates user sessions and the REST host validates the JWT again. Systems outside the platform have no inbound route to Notification Services (ADR-031).
- **Glue jobs** authenticate with a client-credentials JWT from the IRM broker, one token per tenant (`tenant_id` claim) with the `cmnote.notification.batch` scope (Appendix D); client secrets rotate every 90 days through Secrets Manager (ADR-014). Glue jobs hold **no** database credentials and **no** Event Adapter publish permission.
- **SOAP host** callers authenticate per §8.7.4; the SOAP host establishes the same tenant/user context object as the REST host before calling the shared layer.
- **Backbone permissions (C4).** Only the `notification-worker` service account has publish rights on the notification topic (SNS publish / MSK produce), and only the Outbox Relay component uses them. `notification-api` and `notification-soap-host` service accounts have **no** publish permission; an architecture test also fails the build if any code outside the Outbox Relay references the Event Adapter publish API.
- Service-to-service calls use IAM-signed requests (SigV4) over the internal network; pods use EKS Pod Identity with least-privilege IAM roles; secrets come from AWS Secrets Manager (ADR-009, ADR-031).
- **All legacy hardcoded secrets are removed** (ADR-031, `Proposed_Future_State_SMS_Email.html` §7): `SmtpPassword`, `SmsAccountToken`, the Azure SQL tenant-config password, the Azure Storage key in log4net, the App Insights key, the `FLDDIEdi` decryption key and the endpoint certificate thumbprint move to Secrets Manager / are retired.
- The tenant database is selected by the `ConnectionRouter` (`hpp_db`) from the authenticated `tenant_id`; the EF Core `NotificationDbContext` is created with that tenant's connection for each unit of work (§9.3). No request can reach another tenant's database.
- Encryption at rest with per-tenant AWS KMS keys (Aurora and S3); TLS 1.3 in transit (TLS 1.2 only for legacy SOAP callers that cannot negotiate 1.3); PII (email, SMS address, recipient) is masked in logs and never returned in errors or SOAP faults (ADR-016, ADR-031).
- Scopes and roles are in Appendix D.

### 8.6 Resiliency [Changed in V2]

| **Pattern** | **Implementation** |
|----|----|
| Transactional outbox | Business/audit entities and the `nt_outbox_event` entity added to one `NotificationDbContext` and saved by one `SaveChangesAsync` (one database transaction); explicit `BeginTransactionAsync` only when a use case needs more than one `SaveChanges` |
| Outbox-only publishing | Only the Outbox Relay publishes; a failed publish leaves the row unpublished and it is retried; nothing is lost if the backbone is down |
| Idempotency | `X-Idempotency-Key` (Redis, 24 h); dispatch idempotent on `posted_event_id`; consumers idempotent on `event_id`; batch endpoints idempotent per BR-024 |
| Retry + circuit breaker | BFF → API; Dispatch → SMTP / SMS gateway; EF Core `EnableRetryOnFailure` (Npgsql execution strategy) for transient database errors (`hpp_resilience`) |
| Delivery failure handling | A failed send writes a `delivery_failed` audit row and a `notification.delivery_failed.v1` outbox row in one transaction; retried per policy |
| Dead-letter | The occurrence consumer has a DLQ (§10.2); alarm on depth \> 0 (ADR-037) |
| Health checks | `/health/live`, `/health/ready` on every host (REST, SOAP, worker); readiness includes database connectivity |

### 8.7 SOAP and REST Hosts over One Shared Layer [New in V2]

#### 8.7.1 Shape

```text
SOAP caller → SOAP Host → SOAP contract adapter ──┐
                                                  ├→ Shared application/business layer (CRUD, no CQRS)
REST caller → REST Host → REST controller ────────┘       → EF Core → DB + Outbox (same transaction)
```

```mermaid
flowchart LR
    SC["SOAP caller / (legacy module)"] --> SH["SOAP Host / CoreWCF (temporary)"] --> SA["SOAP contract adapter / contracts · faults · auth/tenant"]
    RC["REST caller / (BFF, Glue jobs)"] --> RH["REST Host / ASP.NET Core"] --> RCT["REST controllers / contracts · ProblemDetails · auth/tenant"]
    SA --> APP["Shared application / business layer / CRUD, no CQRS / validation · rules · persistence"]
    RCT --> APP
    APP --> EF["EF Core 10 / NotificationDbContext"]
    EF --> DB[("Aurora PostgreSQL / business rows + nt_outbox_event / one transaction")]
```

There is no edge from the SOAP host to the REST host: the SOAP host never calls the REST API.

#### 8.7.2 Key points

- **Hosts are thin.** The SOAP adapter and the REST controllers only:
  1. map the transport contract (SOAP data contract / JSON DTO) to and from the application request/response models;
  2. map application errors to SOAP faults or ProblemDetails (§8.7.5);
  3. establish the authenticated tenant/user context.
  
  All validation, business rules and persistence live in the shared application layer.
- **The SOAP host calls the shared layer directly** (in-process). It does **not** call the REST API, and it has no HTTP client for it.
- **Data changes and their outbox events are saved in one transaction** (BR-022, §9.5), whichever host the call came from.
- **SOAP is temporary.** Operations are retired one by one as callers move to REST (§8.7.6). When the last operation is retired, the `notification-soap-host` deployable is removed; the shared layer does not change.
- **Retirement deadline: Gate 3.** ADR-022 states that no WCF service or SOAP endpoint remains in the target state and that legacy WCF is retired at Gate 3. The SOAP host is therefore a transition component, not part of the end state. Because ADR-022 assumes the *legacy* WCF stays until Gate 3 rather than a new SOAP host, an ADR-022 addendum is required (§15.4).

#### 8.7.3 Layering rules (enforced by architecture tests in CI)

| **Rule** | **Check** |
|----|----|
| Hosts depend on `Notification.Application`; only their composition root references `Notification.Infrastructure` (for DI registration) | Hosts' controllers / adapters do not reference `NotificationDbContext`, `DbSet<>` or any EF Core type |
| `Notification.Application` and `Notification.Domain` reference neither ASP.NET Core MVC nor CoreWCF | No `Microsoft.AspNetCore.Mvc` / `CoreWCF` types in those assemblies |
| The SOAP host does not call the REST host | `notification-soap-host` has no reference to `notification-api` and no `HttpClient` for its routes |
| No business logic in hosts | Controllers and SOAP adapters contain only mapping; each action/operation makes exactly one use-case call |
| Only the Outbox Relay publishes | No type outside `Notification.Worker/OutboxRelay` references the Event Adapter publish API; `Notification.Application`, `Notification.Infrastructure`, `Notification.Api` and `Notification.SoapHost` do not reference it at all |

#### 8.7.4 Authentication and tenant context

| **Concern** | **REST host** | **SOAP host** |
|----|----|----|
| Authentication | `Authorization: Bearer <JWT>` (IRM broker) | `Authorization: Bearer <JWT>` on the HTTP transport, validated by the API Gateway native JWT authorizer (ADR-008). Service callers use OAuth 2.0 client credentials with mTLS client authentication and 90-day secret rotation (ARB §4.5, ADR-014). There is no anonymous or body-based fallback; callers that cannot obtain a JWT are an open item (§15.4) |
| Tenant | JWT `tenant_id`; body tenant fields ignored | JWT `tenant_id` held in `TenantContext` (`hpp_tenant_context`, ADR-025). Legacy operations carry a `tenantId` parameter (e.g. `PostEvent`, `DeleteEvent`, `SendEmail`); if it is present and differs from the JWT tenant the call fails with a fault; it is never used to select data or configuration (BR-017; ARB §4.1 "`tenant_id` is never a caller-supplied parameter"). Today the legacy `PostEvent` trusts it: `NotificationService.PostEvent` calls `InitializeAppConfigManager(tenantId)` with the caller's value (`HPP.BAS.NotificationServices/NotificationService.cs`) |
| User | JWT `sub` | JWT `sub`; legacy `userId` / `operatorId` parameters are recorded as the *legacy operator* in audit metadata only |
| Context object | Both hosts build the same `IRequestContext` (`tenant_id`, `sub`, `roles`, `correlation_id`) consumed by the shared layer |

#### 8.7.5 Contract and fault mapping (SOAP)

- The SOAP host keeps the legacy `INotificationService` contract: service/operation names, data-contract names and namespaces, parameter names and `[FaultContract(typeof(ServiceException))]`, so existing generated proxies only change their endpoint address.
- `INotificationService` inherits `IServiceAvailability` from the legacy `HPP.Core.BAS.CQRS` framework (not in the repository); its operation(s) are taken from the captured WSDL (§7.3) and answered from the host's readiness check.
- Binding: `BasicHttpsBinding` with the legacy large-message quotas (the legacy `SecuredHttpBinding_Large` / `BasicHttpBinding_Large` settings).

| **Shared-layer outcome** | **REST** | **SOAP** |
|----|----|----|
| Validation failure | `400` ProblemDetails with `errors` | `FaultException<ServiceException>` with the field messages |
| Not found | `404` ProblemDetails | `FaultException<ServiceException>` |
| Duplicate / conflict | `409` ProblemDetails | `FaultException<ServiceException>` |
| Forbidden (scope or tenant mismatch) | `403` ProblemDetails | `FaultException<ServiceException>` (security fault code) |
| Unexpected error | `500` ProblemDetails (correlation id, no details) | Generic `FaultException` (correlation id, no stack trace, no PII) |

#### 8.7.6 Operation map and retirement

The SOAP host exposes `INotificationService` only. Known callers come from `mms-cms-note-consumers.html` (all active consumers bind to `INotificationService`; the dominant operation is `PostEvent`).

| **SOAP operation** | **Shared use case** | **REST replacement** | **Known callers** |
|----|----|----|----|
| `PostEvent` | `PostedEvents.Post` (creates the event first if it does not exist — legacy behaviour in `HPP.NotificationServices.DataAccess/Events/CreatePostedEventDataAccess.cs`, `ExecuteQuery`) | `POST /v1/posted-events` | Core (EAI EventRouter, UX), PE, FileTransfer, IM, INX, ADM; PL archived |
| `SendAndPostSubscribedEvent` | `PostedEvents.SendAndPost` | `POST /v1/posted-events` | None found |
| `CreateEvent` | `Events.Create` | `POST /v1/events` | Core UX |
| `UpdateEvent` | `Events.Update` | `PATCH /v1/events/{id}` | Core UX |
| `DeleteEvent` | `Events.Inactivate` | `PATCH /v1/events/{id}` (`isActive: false`) | None found |
| `GetEvents` | `Events.List` | `GET /v1/events` | Core UX |
| `SearchEvents` | `Events.Search` | `GET /v1/events` (paged, sorted) | None found |
| `GetEventNameDetails` | `Events.ListNames` | `GET /v1/events/names` | None found |
| `GetPostedEvents` | `PostedEvents.List` | `GET /v1/posted-events` | Core UX |
| `SearchPostedEvents` | `PostedEvents.Search` | `GET /v1/posted-events` (paged, sorted) | None found |
| `CreateSubscriber` | `Subscribers.Create` | `POST /v1/subscribers` | Core UX (subscription operations) |
| `UpdateSubscriber` | `Subscribers.Update` | `PATCH /v1/subscribers/{id}` | Core UX (subscription operations) |
| `DeleteSubscriber` | `Subscribers.Inactivate` | `PATCH /v1/subscribers/{id}` (`isActive: false`) | Core UX (subscription operations) |
| `GetSubscriberDetails` | `Subscribers.List` | `GET /v1/subscribers` | Core UX (subscription operations) |
| `SearchSubscriberDetails` | `Subscribers.Search` | `GET /v1/subscribers` (paged, sorted) | None found |
| `GetSubscriberEmailDetails` | `Subscribers.ListEmail` | `GET /v1/subscribers?channel=email` | None found |
| `GetSubscriberSMSDetails` | `Subscribers.ListSms` | `GET /v1/subscribers?channel=sms` | None found |
| `CreateSubscription` | `Subscriptions.Create` | `POST /v1/subscriptions` | Core UX (subscription operations) |
| `UpdateSubscription` | `Subscriptions.Update` | `PATCH /v1/subscriptions/{id}` | Core UX (subscription operations) |
| `GetSubscriptions` | `Subscriptions.List` | `GET /v1/subscriptions` | Core UX (subscription operations) |
| `SearchEventSubscriptions` | `Subscriptions.Search` | `GET /v1/subscriptions` (paged, sorted) | Core UX (subscription operations) |
| `SendEmail` | `Notifications.SendEmail` | `POST /v1/notifications/email` | Core UX |
| `SendSmsText` | `Notifications.SendSms` | `POST /v1/notifications/sms` | None found |
| `IServiceAvailability` (inherited) | Host readiness | `GET /health/ready` | Framework (all WCF clients) |

> **Behaviour note — `DeleteSubscriber`.** The legacy contract comment says "Inactivate", but the code physically deletes: `DELETE FROM EVENT_SUBSCRIPTION` then `DELETE FROM SUBSCRIBER` (`HPP.NotificationServices.Library/DataAccess/Subscribers/DeleteSubscribers.cs`). The target inactivates (BR-015). SOAP callers will see the subscriber remain as inactive instead of disappearing; this is entered in the ADR-029 known-difference register.

**Retirement process (per operation):**

1. **Measure.** The SOAP host records `soap.operation.calls{operation, caller, tenant_id}` (§12.3).
2. **Migrate.** The caller moves to the REST replacement (service callers with a client-credentials JWT; modernized producing modules may publish occurrence events instead, §4.3). Both paths reach the same use case, so results are identical (BR-021). A synchronous REST call from another domain is allowed only if Notification Services is classified as a CM-CORE shared service (ARB §3.1 rule 2); otherwise ADR-002 forbids it and the caller must publish an occurrence event instead (§15.4).
3. **Retire.** When an operation has had zero calls across all tenants for the agreed window and its callers have signed off, the operation is removed from the SOAP host in a normal release. The WSDL check (§7.3) allows only removals.
4. **Decommission.** When no operation remains, `notification-soap-host` and its ingress route are deleted.

Operations with "None found" are the first retirement candidates once telemetry confirms zero calls.

## 9. Persistence

### 9.1 Tenancy and Schema

- **Database-per-Tenant** on a shared Amazon Aurora PostgreSQL Multi-AZ cluster: each tenant has `db_{tenant_id}_note` (ADR-012).
- One schema **`note`** per tenant database holds all tenant business data, audit and outbox. It is the single datastore for every API operation.
- Every host connects with one tenant-scoped database credential resolved by the `ConnectionRouter` (`hpp_db`) from the Tenant Registry on every call. Glue jobs have no database credential (§11).
- Notification Services has **no shared `db_shared` tables** (it holds no national reference data).
- Table names use the `nt_` prefix. DDL is in Appendix B.

### 9.2 Operational Tables

| **Area** | **Tables** |
|----|----|
| Platform | `nt_outbox_event`, `nt_dispatch_status` |
| Events | `nt_event` (from legacy `EVENT`) |
| Tracking | `nt_event_tracking` (from legacy `EVENT_TRACKING`) |
| Subscriptions | `nt_event_subscription` (from legacy `EVENT_SUBSCRIPTION`) |
| Subscribers | `nt_subscriber` (from legacy `SUBSCRIBER`) |
| Audit | `nt_notification_audit` (from legacy `NOTIFICATION_AUDIT`), `nt_receiver_audit` (from legacy `RECEIVER_AUDIT`) |

Legacy → target table mapping (full column mapping in Appendix B §4):

| **Legacy (`UA3_NOTIFICATIONS`)** | **Target (`note`)** | **Notes** |
|----|----|----|
| `EVENT` | `nt_event` | `Y/N` flags → `boolean`; IDs → `uuid`; audit columns standardised |
| `EVENT_TRACKING` | `nt_event_tracking` | `is_notified`, `missed_sla`, `archive`, `notification_created`, `process_run` |
| `EVENT_SUBSCRIPTION` | `nt_event_subscription` | `send_sms boolean`, `event_name_contains_txt`, `category_cd` |
| `SUBSCRIBER` | `nt_subscriber` | `email_txt`, `sms_address_txt`, `is_active` |
| `NOTIFICATION_AUDIT` | `nt_notification_audit` | `from_address`, `subject`, `message`, `created_at`, `sent_at` |
| `RECEIVER_AUDIT` | `nt_receiver_audit` | `audit_id` FK, `to_address`, `mail_type`, `created_at` |

The Oracle `PKG_SYS_EVENTING.CREATE_NOTIFICATION_AUDIT` PL/SQL procedure is replaced by a shared-layer use case that adds the audit entity and its per-recipient entities (To/CC/BCC) to the `NotificationDbContext` and saves them in one transaction. The dual SQL Server / Oracle data path and `OracleDAOBase` are retired.

Every record carries `created_at`, `created_by`, `updated_at`, `updated_by`; soft-deletable records carry `is_active`. Keys are `uuid` (`gen_random_uuid()`).

### 9.3 Data Access — Entity Framework Core [Changed in V2]

- **One `NotificationDbContext`** (EF Core 10) in `Notification.Infrastructure`, used only by the shared application layer. Hosts never use it directly (§8.7.3).
- **Provider:** `Npgsql.EntityFrameworkCore.PostgreSQL`. Npgsql is the driver under EF Core; there are no hand-written Npgsql repositories, `NpgsqlCommand`s or ADO.NET data readers in application code.
- **Tenant connection:** for every unit of work, the `ConnectionRouter` (`hpp_db`) resolves the tenant connection from the authenticated `tenant_id`, and the context is created for that connection (`IDbContextFactory<NotificationDbContext>` or a scoped context whose connection is set per request). A context instance is never reused across tenants; DbContext pooling is not used unless the pooled lease always resets the tenant connection.
- **Mapping:** explicit Fluent API `IEntityTypeConfiguration<T>` per table; schema `note`; table and column names exactly as in Appendix B (snake_case); `uuid` keys; `timestamptz` timestamps; `boolean` flags. The EF model mirrors the Alembic schema; it does not define it (§9.4).
- **Writes:** a use case loads/attaches entities, applies domain rules, adds the matching `OutboxEvent` (and audit) entities, and calls `SaveChangesAsync` once. That single call is one database transaction (§9.5).
- **Reads:** `AsNoTracking()`, projection to response models with `Select`, server-side paging (`Skip/Take` with a stable order) and sorting/filtering through an allow-list of fields mapped to expressions. No lazy loading.
- **Raw SQL:** only where LINQ cannot express it, and always parameterized (`FromSql` / `ExecuteSql` interpolated forms): the Outbox Relay's row claim (`SELECT … FOR UPDATE SKIP LOCKED`). Set-based purge uses `ExecuteDeleteAsync`. No string-concatenated SQL.
- **Resilience:** `EnableRetryOnFailure` execution strategy for transient errors; use cases with an explicit transaction run inside the execution strategy.
- **Tests:** repository/use-case integration tests run against PostgreSQL (Testcontainers) with the Alembic migrations applied — not the EF in-memory provider.
- **Continuity with current state:** the net8.0 legacy data-access layer already uses EF Core (`NotificationsDbContext : DbContextBase`, `OnModelCreating(ModelBuilder)` in `HPP.NotificationServices.DataAccess/Entities/NotificationsDbContext.cs`), alongside an Oracle ADO.NET stored-procedure path in `HPP.NotificationServices.Library`. The target keeps EF Core and drops the ADO.NET path.
- **ADR fit:** no ADR or ARB section prescribes an ORM; ADR-007 (Alembic only for schema) and ADR-025 (`hpp_db` ConnectionRouter) are the binding constraints and are met.

### 9.4 Schema Migrations

- **Alembic** is the authoritative schema migration mechanism (ADR-007, ADR-013). Revisions live in `components/supporting-modules/notification/db/notification-service/` and run through the shared Alembic runner in the monorepo `db/` folder.
- Migrations are applied per tenant database by the deployment pipeline; a failure blocks only that tenant. The schema version per tenant is recorded in the Tenant Registry.
- Every migration is backward compatible with the previous application version (expand, then contract).
- **[New in V2]** EF Core migrations (`dotnet ef migrations`) are **not** used. A CI **schema-drift test** applies the Alembic revisions to a PostgreSQL container and fails if the EF Core model does not match the resulting tables and columns.

### 9.5 Transactional Outbox [Changed in V2]

- Business/audit entities and their `nt_outbox_event` rows are saved in the **same EF Core transaction** (one `SaveChangesAsync`, or one explicit transaction). This applies to every entry point: REST, SOAP, worker and the batch endpoints called by Glue.
- **The outbox is the only write path to the backbone (C4).** No REST controller, SOAP adapter, use case, consumer or Dispatch worker calls the Event Adapter publish API. Every event that asserts a change to the Notification database is written to `nt_outbox_event`; Notification Services has no event published any other way.
- After commit, the **Outbox Relay** (in `notification-worker`) claims unpublished rows with `SELECT … FOR UPDATE SKIP LOCKED`, publishes them through the Event Adapter on the configured transport, and sets `published_at`. Failed publications are retried; the relay is safe to run with several replicas.
- The relay iterates tenant databases from the Tenant Registry (one claim cycle per tenant database).
- **Not used:** the "publish right after commit and let the poller catch only the failures" compromise described in ARB §9.5. It would make Domain API request code write directly to the Event Adapter, which P3 forbids. Latency is kept within the 60-second propagation target (ADR-038) by the relay's polling interval (§13: commit → publish P95 ≤ 5 s).
- ARB §9.7 question 11 ("Is a transactional outbox the standard?") is answered **yes** for this module.

### 9.6 Audit

- `nt_notification_audit` and `nt_receiver_audit` record every send (success and failure) in the same transaction as the dispatch.
- Delivery audit is retained **7 years**; pgAudit and CloudTrail write to S3 Object Lock (WORM) (ADR-016).
- PII in audit (email, SMS address) is encrypted at rest and masked in logs.

### 9.7 Data Migration and Cutover

- **Sources:** the legacy SQL Server database and, for Oracle tenants, the legacy Oracle `UA3_NOTIFICATIONS` schema. Each tenant is migrated from the engine it runs in production.
- **One-time ETL** (AWS DMS + scripts, ADR-013) into the `nt_*` tables using the mapping in Appendix B §4; the 16 seeded `PEWrkflw*` events (§4.3) are migrated as event definitions.
- **Reconciliation:** row counts, keys and audit records per tenant; differences are recorded and resolved before cutover.
- **Parallel run:** legacy and target run side by side for one full business cycle; exit requires delivery parity (≥ 98% at Gate 3, ADR-029), business sign-off and operations sign-off.
- **Cutover:** final delta load, reconciliation sign-off, legacy SOAP callers re-pointed to `notification-soap-host` (endpoint address change only), producers switched to events where ready, legacy set read-only. No dual-write after cutover.

## 10. Eventing [Changed in V2]

### 10.1 Event Adapter

All cross-domain integration uses the **Enterprise Event Backbone** through the **Event Adapter** (`hpp_events`), the same adapter as Enrollment. The adapter supports two transports, **Amazon SNS/SQS** and **Amazon MSK (Kafka)**; the transport is environment configuration, so domain code is identical on both (ADR-002).

```text
Occurrence event (pp.enrollment / pp.provider / pp.plan) → Event Adapter → Worker: occurrence consumer
    → Shared layer → EF Core → Aurora (nt_event_tracking + nt_outbox_event, one transaction)
    → Worker: Dispatch worker → SMTP / SMS gateway (audit + outbox, one transaction)
    → Worker: Outbox Relay → Event Adapter → pp.notification.events (+ DLQ) → consumers (incl. CM-CORE Correspondence)
```

### 10.2 Transport Details

| **Concern** | **Amazon SNS/SQS** | **Amazon MSK (Kafka)** |
|----|----|----|
| Notification topic | SNS `pp-notification-events` (logical `pp.notification.events`) | `pp.notification.events` |
| Occurrence topics consumed | SQS queues subscribed to `pp-enrollment-events`, `pp-provider-events`, `pp-plan-events` | Consumer groups on `pp.enrollment.events`, `pp.provider.events`, `pp.plan.events` |
| Ordering | Not guaranteed; consumers idempotent | Partition key `tenant_id` + `aggregate_id` |
| Dead letter | SQS DLQ after 3 receives; redrive | DLQ topic `notification.dlq.v1`; replay |
| KEDA scaling signal | SQS queue depth | Consumer lag |
| Publish permission | `notification-worker` only (Outbox Relay) | `notification-worker` only (Outbox Relay) |
| Retention | 90 days (ADR-037) | 90 days (ADR-037) |

### 10.3 Event Rules

- **Outbox-only (C4).** A Domain API's write path to the backbone is the outbox only, for every event that asserts a change to its own database. Domain API code (REST host, SOAP host, shared layer) never writes directly to the Event Adapter or the backbone. Only the Outbox Relay publishes.
- Envelope on every event: `tenant_id`, `event_name`, `event_version`, `event_id`, `occurred_at`, `correlation_id`, `trace_id`, `producer`, `payload`, `metadata` (Appendix C), per ADR-002. The envelope is built when the outbox row is written, so `event_id` is stable across relay retries.
- `tenant_id` comes from the JWT / event header, never from the payload; topics are environment-scoped, not tenant-scoped.
- Event names follow `<domain>.<stream>.<action>.<version>`.
- Payloads carry identifiers and changed business fields only; no PII in the envelope (addresses stay in the tenant DB and audit).
- Schemas are registered in AWS Glue Schema Registry (ADR-002a).
- Consumers are idempotent on `event_id`; failed events land in the DLQ, visible and replayable (ADR-037).
- Legacy in-process event chaining (`IEventDistribution`, aggregate → projection) is replaced by published events consumed by the owning module (ADR-041).

## 11. Batch Processing [Changed in V2]

The legacy console batch jobs are replaced by **AWS Glue (Python 3.12)** jobs orchestrated by **Apache Airflow (Amazon MWAA)** (ADR-004, ADR-010). Posted-event **dispatch** moves out of batch into the worker's Dispatch worker (event-driven, near-real-time); only SLA monitoring and purge remain scheduled. SLA: 99% of jobs complete within 4 hours.

**Glue jobs call the Domain API; they never write to the database (C3).** The Domain API owns every write to the database and the outbox. Glue jobs:

- hold **no** tenant-database credentials and **no** Event Adapter permissions;
- obtain a client-credentials JWT per tenant (scope `cmnote.notification.batch`) and call `notification-api` through the private API Gateway (native JWT authorizer, ADR-008);
- send `X-Idempotency-Key` = `{dag_run_id}:{tenant_id}:{step}:{page}` and `X-Correlation-Id` = the DAG run id;
- page through the work using `batchSize` / `continuationToken`, so each call stays within the API latency budget (§13);
- contain no business rules: SLA window evaluation (BR-002, BR-012) and purge eligibility (BR-013, BR-014) run in the shared layer.

| **Legacy job (`ConsoleApp`)** | **Target** |
|----|----|
| `ProcessPostedEventNotifications()` | Worker **Dispatch worker** triggered by occurrence events (not a batch job) |
| `ProcessScheduledEvent()` (SLA check) | Airflow DAG `notification_sla_scan` → Glue job → for each tenant: `POST /v1/sla-scans` until `continuationToken` is null. The API posts MissedSLA rows and `notification.sla_missed.v1` outbox rows; the worker dispatches them |
| `PurgeTrackedEvents()` | Airflow DAG `notification_purge` → Glue job → for each tenant: `POST /v1/posted-events:purge` until `continuationToken` is null. The API deletes eligible `nt_event_tracking` rows and writes `notification.purge.completed.v1` to the outbox on the final page; audit never purged |

```mermaid
sequenceDiagram
    participant AF as Airflow (MWAA)
    participant G as Glue job
    participant IRM as IRM broker
    participant API as notification-api (REST host)
    participant APP as Shared layer
    participant DB as Tenant DB (+ nt_outbox_event)
    participant W as notification-worker
    AF->>G: start (dag_run_id)
    loop each tenant (Tenant Registry)
        G->>IRM: client credentials (tenant_id, cmnote.notification.batch)
        loop until continuationToken = null
            G->>API: POST /v1/sla-scans {asOf, batchSize, continuationToken}
            API->>APP: ScanScheduledEventSla
            APP->>DB: MissedSLA rows + outbox rows (one transaction)
            API-->>G: {missedCount, continuationToken}
        end
    end
    W->>DB: Outbox Relay claims rows
    W->>W: Dispatch worker sends SLA-miss notifications
```

## 12. Infrastructure and Operations

### 12.1 Runtime [Changed in V2]

| **Component** | **Runs on** | **Scaling** |
|----|----|----|
| `mfe-notifications` | S3 + CloudFront | — |
| NestJS BFF (shared) | Existing BFF deployment on EKS | Existing BFF scaling |
| `notification-api` (REST host) | EKS Auto Mode, `notification` namespace | KEDA: request rate / CPU |
| `notification-soap-host` (temporary) | EKS Auto Mode, `notification` namespace | KEDA: request rate / CPU; minimum 2 replicas until decommissioned |
| `notification-worker` (consumer, Dispatch worker, Outbox Relay) | EKS Auto Mode, `notification` namespace | KEDA: SQS queue depth or Kafka consumer lag, and outbox backlog |
| Batch (SLA scan, purge) | AWS Glue + Amazon MWAA | Glue autoscaling |

- The `notification` namespace has ResourceQuota, LimitRange, PodDisruptionBudgets, EKS Pod Identity service accounts and NetworkPolicies:
  - `notification-api` accepts traffic only from the BFF and from the private API Gateway used by Glue;
  - `notification-soap-host` accepts traffic only from the private API Gateway used by the listed legacy SOAP callers;
  - `notification-worker` accepts no inbound traffic;
  - all three reach only Aurora, the Tenant Registry, the SMTP server and the SMS gateway; `notification-api` additionally reaches Redis (idempotency); only `notification-worker` reaches the messaging endpoints.
- IAM: only the `notification-worker` service account can publish to the notification topic and receive from the occurrence queues (§8.5).
- Ingress: AWS API Gateway with the native JWT authorizer is the single entry point for internal and public traffic (ADR-008). The public API Gateway serves the BFF; a private API Gateway serves Glue jobs and legacy SOAP callers. AWS WAF (OWASP Core Rule Set) is a regional web ACL on API Gateway and on the ALB in front of the EKS services; there is no WAF at CloudFront (ADR-031). TLS 1.3. Systems outside the platform have no inbound route.
- Delivery: GitHub Actions (trunk-based, protected `main`), Docker images to ECR with image scanning, Terraform for AWS resources (ADR-015). ADR-015's SAM / CodeDeploy canary + linear with alias rollback applies to Lambda only; CodeDeploy has no EKS support, so the gradual-release and rollback tool for the three EKS hosts is an open item (ARB §4.9 gap, §15.4). The three hosts are built from one solution and released together, so the shared layer is always the same version in all of them.
- Regions: primary us-east-1, disaster recovery us-west-2 (ADR-024).

### 12.2 Tenant Isolation Testing

A tenant isolation test suite runs as a **mandatory CI gate on every pull request and every merge to `main`**; any failure blocks the merge (ADR-023). Automated negative tests cover the seven boundaries, **through both the REST and the SOAP host [Changed in V2]**:

| **\#** | **Boundary** | **Negative test** |
|----|----|----|
| 1 | JWT `tenant_id` enforcement | A token for tenant A cannot read or change tenant B data; a token without `tenant_id` is rejected; a SOAP `tenantId` parameter for tenant B with a tenant-A token faults |
| 2 | Database routing (`hpp_db`) | A request for tenant A can open only `db_{tenant_A}_note`; a `NotificationDbContext` is never reused across tenants |
| 3 | S3 path prefix (batch, error files) | Tenant A cannot read/write/list tenant B's prefix |
| 4 | Event Backbone | An event carrying tenant A is never applied to tenant B; an event without `tenant_id` goes to the DLQ |
| 5 | Redis key prefix | A tenant A key is never returned for tenant B |
| 6 | CloudWatch namespace / dimensions | Tenant A metrics/logs are not visible in tenant B dashboards |
| 7 | Tenant Registry configuration | Tenant A cannot read or use tenant B configuration or feature flags |

In addition: an external **penetration test** against tenant boundary isolation is completed and passed before any state goes live; any cross-tenant access attempt raises an immediate security alert (CloudWatch / GuardDuty) (ADR-031).

### 12.3 Observability [Changed in V2]

| **Concern** | **Standard** |
|----|----|
| Instrumentation | OpenTelemetry in the remote, the BFF, all three .NET hosts and every Glue job; EF Core instrumentation for database spans; export to CloudWatch (ADR-016) |
| Tracing | W3C `trace_id` from UI / SOAP caller / Glue → host → shared layer → database, SMTP/SMS call and outbox row → event envelope; `tenant_id` on every span |
| Logging | Structured JSON with `tenant_id`, `correlation_id`, `service_name`, `host` (`rest` / `soap` / `worker`), `timestamp`, `severity`; PII (email/SMS address) redacted by `hpp_observability` |
| Metrics | Request rate, error rate, P50/P95/P99 latency per host; **SOAP calls per operation and caller** (`soap.operation.calls`, drives retirement §8.7.6); dispatch volume and delivery success rate per channel; queue depth / consumer lag; outbox backlog and age; Glue job success and duration |
| Dashboards | Per-tenant CloudWatch dashboards with a Notification section and a SOAP retirement panel |
| Alerts | DLQ depth \> 0; consumer lag \> 60 s; unpublished outbox rows older than 5 min; delivery failure rate above budget; API P95 \> 2 s; batch failure or SLA breach; SOAP fault rate above budget |

## 13. Non-Functional Requirements

| **Requirement** | **Target** |
|----|----|
| API response time (synchronous, REST and SOAP) | P95 ≤ 2 s (ADR-038) |
| Page load | P95 ≤ 3 s |
| Occurrence event → dispatch | P95 ≤ 60 s (cross-domain propagation) |
| Outbox commit → publish | P95 ≤ 5 s |
| Data write latency | P95 ≤ 500 ms per upsert |
| Throughput | ≥ 100 requests/s per tenant |
| Batch (SLA scan, purge) | 99% of jobs within 4 hours; each batch API call P95 ≤ 2 s |
| Availability | 99.99% monthly (API, BFF routes, Aurora, Event Backbone) |
| Recovery | RTO 15 min; RPO 10 min for Aurora, near-zero for S3 and events (ADR-024) |
| Retention | Delivery audit 7 years |
| Accessibility | WCAG 2.2 AA, Section 508 (ADR-032) |

## 14. Repository Structure [Changed in V2]

Paths are relative to the monorepo root `mmes-cms-prv/`.

```text
mmes-cms-prv/
├── components/
│   ├── enrollment/
│   │   ├── ux/components/
│   │   │   ├── shell/                     # Next.js 15 host
│   │   │   └── mfe-notifications/         # Notification remote (§6)
│   │   └── bff/                           # shared NestJS 10 BFF; Notification module lives here (§7)
│   ├── supporting-modules/
│   │   └── notification/                  # Notification module (below)
│   └── shared-libs/libs/                  # hpp_db, hpp_events, hpp_observability, hpp_resilience, …
├── db/                                    # shared Alembic environment and runner
└── iac/                                   # platform Terraform
```

```text
components/supporting-modules/notification/
├── services/
│   └── notification-service/              # one solution: shared layer + three hosts (below)
├── api-specification/                     # OpenAPI (Appendix F) + AsyncAPI for events
│   └── legacy-soap/                       # captured INotificationService WSDL/XSD (§7.3)
├── batch/
│   ├── glue-jobs/                         # SLA scan, purge (Python 3.12) — Domain API clients only
│   └── dags/                              # Airflow DAGs (§11)
├── db/notification-service/               # Alembic revisions (§9.4)
├── libs/                                  # module-shared libraries
├── deploy/                                # Argo/SAM overlays, observability
├── infra/                                 # Terraform for this module's AWS resources
├── local-dev/                             # docker-compose and stubs (incl. SMTP + SMS gateway stub)
├── Directory.Build.props                  # net10.0, Nullable, ImplicitUsings, TreatWarningsAsErrors
├── Directory.Packages.props
└── ProviderPlus.slnx
```

Inside the service:

```text
services/notification-service/
├── src/
│   ├── Notification.Domain/               # entities, business rules (BR ids), match + schedule evaluation
│   ├── Notification.Application/          # one use case per operation, validation, request context,
│   │                                      #   transaction boundary, outbox writes
│   ├── Notification.Infrastructure/
│   │   ├── Persistence/                   # NotificationDbContext, IEntityTypeConfiguration<T>, tenant connection
│   │   └── Delivery/                      # IEmailSender (SMTP), ISmsSender (gateway)
│   ├── Notification.Api/                  # REST host: Controllers/, ProblemDetails, auth, Program.cs
│   ├── Notification.SoapHost/             # SOAP host (temporary): Contracts/ (legacy data contracts),
│   │                                      #   Adapters/ (INotificationService), Faults/, Program.cs
│   └── Notification.Worker/               # worker host, Program.cs
│       ├── Consumers/                     # occurrence-event consumer
│       ├── Dispatch/                      # Dispatch worker
│       └── OutboxRelay/                   # the only Event Adapter publisher
├── tests/
│   ├── Notification.Domain.Tests/
│   ├── Notification.Application.Tests/    # incl. PostgreSQL (Testcontainers) integration tests
│   ├── Notification.Api.Tests/
│   ├── Notification.SoapHost.Tests/       # WSDL compatibility, SOAP ↔ REST parity (BR-021)
│   └── Notification.ArchitectureTests/    # layering rules (§8.7.3), outbox-only publishing (C4)
├── helm/                                  # one chart, three deployments (api, soap-host, worker)
└── Dockerfile                             # multi-target: api, soap-host, worker
```

## 15. Spec Generation Notes [Added for spec generation] [Changed in V2]

### 15.1 Deployables

| Deployable | Kind | Folder | Stack | Runs on | Legacy it replaces |
| --- | --- | --- | --- | --- | --- |
| `mfe-notifications` | `mfe` | `components/enrollment/ux/components/mfe-notifications/` | Next.js 15, React 19, Module Federation remote (§6) | S3 + CloudFront | `components/ux` MVC/Razor + Kendo screens |
| `bff-notification` | `bff` | `components/enrollment/bff/` (a Notification module inside the shared NestJS BFF; not a separate deployment) | NestJS 10 (§7) | Existing BFF deployment | `UX.Services` Web API 2 + `UX.Providers` WCF proxies (§8.3) |
| `notification-api` | `dotnet-service` | `components/supporting-modules/notification/services/notification-service/src/Notification.Api/` | .NET 10 ASP.NET Core REST host over the shared layer (EF Core 10) | EKS Auto Mode, `notification` namespace | `INotificationService` / `…CommandService` / `…QueryService` operations (§8.3, §8.7.6) |
| `notification-soap-host` (temporary) | `dotnet-service` | `components/supporting-modules/notification/services/notification-service/src/Notification.SoapHost/` | .NET 10 CoreWCF SOAP host over the shared layer | EKS Auto Mode, `notification` namespace | `NotificationService.svc` (IIS) and CoreWCF `/NotificationService` endpoint for existing SOAP callers (§8.7) |
| `notification-worker` | `dotnet-service` | `components/supporting-modules/notification/services/notification-service/src/Notification.Worker/` | .NET 10 Generic Host: occurrence consumer, Dispatch worker, Outbox Relay | EKS Auto Mode, `notification` namespace | Console dispatch job; `IEventDistribution` (§8.3) |
| `notification-glue-jobs` | `glue-job` | `components/supporting-modules/notification/batch/glue-jobs/` | Python 3.12 on AWS Glue; HTTPS client of `notification-api` only | AWS Glue | `ProcessScheduledEvent` (SLA) and `PurgeTrackedEvents` (§11) |
| `notification-dags` | `airflow-dag` | `components/supporting-modules/notification/batch/dags/` | Apache Airflow (Amazon MWAA) | MWAA | The console scheduler (§11) |
| Shared layer (not a deployable: libraries compiled into the three .NET hosts) | — | `services/notification-service/src/Notification.{Domain,Application,Infrastructure}/` | .NET 10, EF Core 10 (§8.7, §9.3) | — | Library `NotificationService`, business/DAO layers, CQRS handlers |
| Tenant schema (not a deployable: Alembic revisions used by the service) | — | `components/supporting-modules/notification/db/notification-service/` | Alembic on Aurora PostgreSQL (§9.4) | — | Legacy SQL Server / Oracle `UA3_NOTIFICATIONS` tables |

`build` commands: `dotnet build <service folder>` for the .NET solution (all three hosts), `python -m compileall -q <folder>` for the
Glue jobs and DAGs, and for the BFF and the remote `pnpm install --frozen-lockfile` then
`pnpm --filter <package> run build`.

**Not generated in this module:** the Next.js shell and other remotes; the shared BFF's other modules; the
shared libraries in `components/shared-libs/libs/` (referenced, not rebuilt); IRM broker, the Tenant Registry,
CM-CORE Correspondence, the SMTP server and the SMS gateway, which are reached through their APIs / protocols
or events; the legacy SOAP callers in other repositories. SSRS correspondence rendering is removed from this module (ADR-019/021/039).

### 15.2 Where legacy code goes

| Legacy (in `mms-cms-note`) | Target |
| --- | --- |
| `components/bas` WCF / CoreWCF / Service Fabric services — business logic | `Notification.Application` use cases and `Notification.Domain` rules |
| `components/bas` `INotificationService` contract and data contracts | `Notification.SoapHost/Contracts` + `Adapters` (temporary, mapping only) and `Notification.Api/Controllers` (Appendix F) |
| CQRS command/query handlers, aggregates, projection writer, query executors, event store | Not reproduced (ADR-041): state is the `nt_*` tables; reads are EF Core queries in use cases |
| `IEventDistribution` / `*EventService` + in-process chaining | Outbox events through the Event Adapter and the worker's occurrence consumer (§10) |
| `CorrespondenceNotificationCommandHandler` + `SSRSProvider` | CM-CORE Correspondence Service / CaaS (ADR-039); Notification raises `correspondence.requested.v1` via the outbox |
| Library `NotificationService` SMTP send | `Infrastructure/Delivery/IEmailSender` (SMTP, same config) |
| `SendSmsNotification` HTTP gateway call | `Infrastructure/Delivery/ISmsSender` via `IHttpClientFactory` |
| `ConsoleApp` jobs | Worker Dispatch worker + `notification-glue-jobs` (API clients) scheduled by `notification-dags` (§11) |
| `OracleDAOBase`, EF Core `NotificationsDbContext`, dual SQL Server/Oracle, `CreateNotifyAuditDataAccess` raw SQL | `Infrastructure/Persistence/NotificationDbContext` (EF Core 10, PostgreSQL) (§9.3) |
| `UX.*` controllers and views | `bff-notification` routes (§7.2) and `mfe-notifications` screens (§3.5) |

### 15.3 Rules for generated code

1. CRUD over one tenant database, schema `note`, through **EF Core 10 (`NotificationDbContext`, Npgsql EF Core provider)**. No hand-written Npgsql/ADO.NET repositories, no MediatR, no command/query bus, no event store (§5.1, §9.3, ADR-041).
2. **One shared layer, thin hosts.** All validation, business rules and persistence are in `Notification.Application` / `Notification.Domain` / `Notification.Infrastructure`. REST controllers and SOAP adapters only map contracts, errors and auth/tenant context, and make one use-case call each (§8.7.2, §8.7.3).
3. **The SOAP host calls the shared layer directly**; it never calls the REST API. It keeps the legacy `INotificationService` contract unchanged except for retired operations (§8.7.5).
4. Every business rule `BR-xxx` lives in , via `hpp_tenant_context` / `hpp_auth` (ADR-025)`Notification.Domain` (or, for orchestration rules, `Notification.Application`), with its id in a comment and in at least one test name (§4.2).
5. Email delivery goes through `IEmailSender` over **SMTP with the existing server/config**; SMS through `ISmsSender` over the existing gateway; no `#if DEBUG` certificate bypass; async with `IHttpClientFactory` (§5.2, §8.3).
6. Config is bound through `IOptions` (tenant-scoped), not static `AppSettings`; secrets come from Secrets Manager (§8.5).
7. Tenant and user come only from the JWT, via `hpp_tenant_context` / `hpp_auth` (ADR-025). The database is chosen by `hpp_db` per unit of work; any tenant field in a REST body is ignored and a mismatching SOAP `tenantId` is rejected (§8.2, §8.7.4).
8. **Every state change writes its `nt_outbox_event` row(s) in the same EF Core transaction.** Only the Outbox Relay (in `notification-worker`) publishes, through the Event Adapter; no other code references the publish API; consumers are idempotent on `event_id` (§9.5, §10.3).
9. Dispatch is idempotent on `posted_event_id`; the notify mark and audit write are one transaction (§2.3, §3.3).
10. Schema changes are Alembic revisions in `db/notification-service/`, expand then contract; EF Core migrations are not used; the schema-drift test must pass (§9.4).
11. **Glue jobs are Domain API clients only**: no database connection, no outbox writes, no backbone publishing, no business rules; idempotency key per call; paging via `continuationToken` (§11).
12. Errors are RFC 7807 ProblemDetails (REST) or `FaultException<ServiceException>` (SOAP) per §8.7.5. Logs carry `tenant_id`, `correlation_id`, `trace_id`, `host`, with PII (email/SMS) redacted by `hpp_observability` (§8.2, §12.3).

### 15.4 Open items for the architects

- **Email delivery provider.** ADR-039 fulfils platform notification **email** through CM-CORE Correspondence / CaaS; `Proposed_Future_State_SMS_Email.html` requires keeping **SMTP** in this module. This document keeps SMTP behind `IEmailSender` and treats CaaS as a per-tenant-flag alternative. Confirm the primary provider.
- **SMTP client library.** `IEmailSender` can wrap MailKit (recommended) or `System.Net.Mail.SmtpClient` (lift-and-shift, deprecation-warned on .NET 10). Confirm the choice.
- **Correspondence boundary.** Confirm that SSRS letter rendering moves entirely to CM-CORE Correspondence (ADR-019/021/039) and that Notification Services only raises `correspondence.requested.v1` and sends the covering email.
- **Runtime model.** ADR-004 makes .NET 10 on EKS Auto Mode the API default; ADR-005 puts **integration event workers on Lambda consumer functions** (event source mapping); the ARB (§2.3) says "Lambda first, EKS per-service alternative". This document runs the REST and SOAP hosts on EKS (consistent with ADR-004/005) and the **worker on EKS**, which deviates from ADR-005 for the occurrence consumer and Dispatch worker. Confirm, or move those two to Lambda consumers (the Outbox Relay stays a poller).
- **CQRS.** ADR-026 and ARB §4.2 say CQRS is mandatory; ADR-041 (later) says CQRS is not implemented. This module follows ADR-041 (pure CRUD, P2). Confirm ADR-026 is superseded and that the module does not take `hpp_contracts`' MediatR base classes (ADR-025).
- **[New in V2] EF Core approval.** V1 followed an Npgsql-repository approach; no ADR or ARB section prescribes an ORM. Confirm EF Core 10 (Npgsql EF Core provider) for .NET APIs (P1), with Alembic authoritative for schema and EF Core migrations disabled (ADR-007; §9.3, §9.4).
- **[New in V2] Native AOT (risk T-004).** ARB §2.3 and §9.6 default to .NET 10 Native AOT. CoreWCF (P2) and EF Core (P1) are not supported under Native AOT for production use, so the hosts run as JIT containers on EKS. Confirm the exception.
- **[New in V2] BFF technology.** ADR-011 and ARB §2.2 define a **.NET 10 Native AOT BFF**; this document (carried from v1.0) uses the shared **NestJS 10** BFF. Confirm which BFF the Notification module joins.
- **[New in V2] Shared library names.** ADR-025 lists seven `hpp_*` packages (`hpp_tenant_context`, `hpp_auth`, `hpp_db`, `hpp_observability`, `hpp_feature_flags_client`, `hpp_contracts`, `hpp_tenant_registry_client`). `hpp_events` and `hpp_resilience`, referenced in this document, are not in that list. Confirm the package that wraps the Event Adapter and the resilience policies.
- **[New in V2] EKS release tool.** ADR-015 release (SAM, CodeDeploy, alias rollback) covers Lambda only (ARB §4.9 gap). Name the canary and rollback tool for the three EKS hosts.
- **[New in V2] ADR-022 addendum for the SOAP host.** ADR-022 retires all SOAP at Gate 3 and assumes legacy WCF runs until then; this document adds a new, temporary CoreWCF SOAP host over the shared layer instead (P2). Record the addendum and confirm Gate 3 as the hard retirement date.
- **[New in V2] Domain classification for migrated SOAP callers.** ARB §3.1 rule 1 / ADR-002 forbid synchronous calls between domains; rule 2 allows synchronous calls to CM-CORE shared services. The ARB does not list Notification Services in CM-CORE (§3.4 lists Correspondence). Confirm whether callers that leave SOAP may call the REST API synchronously (P2) or must publish occurrence events.
- **[New in V2] SOAP caller authentication.** The legacy SOAP callers (Core EAI/UX, PE, FileTransfer, IM, INX, ADM batches) use WCF bindings with no JWT today. ADR-008 requires the API Gateway JWT authorizer on all traffic, so each caller needs an IRM broker client-credentials JWT (with mTLS client authentication, ARB §4.5). Confirm each caller can do this before cutover; there is no compliant alternative without an ADR-008 exception (§8.7.4).
- **[New in V2] SOAP network path.** Confirm the network route from each legacy caller's hosting environment to the private API Gateway in front of `notification-soap-host`, and the TLS version they support (TLS 1.2 only for legacy inbound clients, ADR-031) (§12.1).
- **[New in V2] SOAP retirement window.** Agree the zero-call window and the sign-off owner for retiring each SOAP operation (§8.7.6).
- **[New in V2] `IServiceAvailability`.** This base contract comes from the legacy `HPP.Core.BAS.CQRS` framework, which is not in the repository. Capture its operation(s) from the live WSDL before building the SOAP host (§8.7.5).
- **[New in V2] Glue job type.** Because the jobs only call the Domain API (P3), a Glue Python shell job (or an MWAA task) may be sufficient instead of Glue Spark. ADR-010 mandates Glue Spark for batch-scale workloads, and ARB §10 notes the batch engine is "pending final batch-engine review". Confirm the job type (§11).
- **External SOAP consumers.** `mms-cms-note-consumers.html` lists only in-platform consumers of `INotificationService`. Confirm there is no consumer outside the analysed repositories before retiring SOAP (ADR-022, `Proposed_Future_State_SMS_Email.html` §5).

------------------------------------------------------------------------

# APPENDICES — LOW LEVEL DESIGN

## Appendix A — API Standards

### A.1 Versioning and base paths

- URI versioning: `/v1/...`
- Surfaces: `/v1/events`, `/v1/subscriptions`, `/v1/subscribers`, `/v1/posted-events`, `/v1/notifications`, `/v1/audit`, `/v1/sla-scans`, `/v1/dlq`.

### A.2 Authentication, tenanting, authorization

- `Authorization: Bearer <JWT>` required; tenant and user from JWT claims only; body `tenantId` / `Requestor` ignored.
- Authorization is scope-based (Appendix D).

### A.3 Correlation and idempotency

- `X-Correlation-Id` optional inbound; always returned.
- `X-Idempotency-Key` required for endpoints that create or mutate durable state (including the batch endpoints).

### A.4 Error model

- `application/problem+json` (RFC 7807) for non-2xx; validation errors return `errors: { "<fieldPath>": ["..."] }`.

### A.5 OpenAPI packaging

- `notification.openapi.yaml` (events, subscriptions, subscribers, posted-events, notifications, audit, sla-scans, dlq) and `notification-events.asyncapi.yaml` (consumed and published events).

### A.6 SOAP host standards [New in V2]

- Contract: legacy `INotificationService` (plus inherited `IServiceAvailability`), unchanged names and namespaces; WSDL/XSD stored in `api-specification/legacy-soap/`.
- Binding: `BasicHttpsBinding`, legacy large-message quotas.
- Authentication: `Authorization: Bearer <JWT>` on the HTTP transport (§8.7.4).
- Tenant: from the JWT; a differing `tenantId` operation parameter faults.
- Faults: `FaultException<ServiceException>` per §8.7.5; no stack traces or PII.
- Correlation: `X-Correlation-Id` HTTP header accepted and returned; logged with every operation.
- Idempotency: SOAP has no idempotency header; the shared layer's natural idempotency rules (BR-018, BR-019, BR-024) apply.

## Appendix B — Database Schema

### B.1 Conventions

- Aurora PostgreSQL, database-per-tenant; every table is in schema `note` of `db_{tenant_id}_note`.
- Table names use the `nt_` prefix; primary keys `uuid` (`gen_random_uuid()`); audit columns `created_at`, `created_by`, `updated_at`, `updated_by`; soft-delete via `is_active boolean`.
- Legacy `CHAR(1) Y/N` flags become `boolean`; Oracle `NUMBER` ids become `uuid`; `TIMESTAMP(6)` becomes `timestamptz`.
- **[New in V2]** The EF Core model maps these tables explicitly (Fluent API, exact snake_case names); it does not create or alter them.

### B.2 Tables (summary; DDL generated from this)

```sql
create table if not exists nt_event (
  event_id uuid primary key default gen_random_uuid(),
  event_name text not null,
  subsystem text not null,
  category_cd text,
  description text,
  message_template text,
  has_sla boolean not null default false,
  run_on_monday boolean, run_on_tuesday boolean, run_on_wednesday boolean,
  run_on_thursday boolean, run_on_friday boolean, run_on_saturday boolean, run_on_sunday boolean,
  run_first_of_month boolean, run_last_of_month boolean, run_day_of_month int,
  runtime_24hhmm text, run_schedule_cd text,
  is_active boolean not null default true,
  created_at timestamptz not null default now(), created_by text,
  updated_at timestamptz, updated_by text
);
-- nt_event_tracking(event_track_id, event_id, message, archive, event_created,
--   notification_created, process_run, missed_sla, previous_event_track, is_notified, is_active, audit…)
-- nt_event_subscription(event_subscription_id, event_id, subscriber_id, send_sms,
--   subsystem, event_name_contains_txt, category_cd, is_active, audit…)
-- nt_subscriber(subscriber_id, email_txt, sms_address_txt, is_active, audit…)
-- nt_notification_audit(audit_id, from_address, subject, message, created_at, sent_at)
-- nt_receiver_audit(receiver_id, audit_id, to_address, mail_type, created_at)
-- nt_outbox_event(event_id, event_type, occurred_at, aggregate_type, aggregate_id, payload, published_at)
-- nt_dispatch_status(posted_event_id, status, channel, attempts, last_error, updated_at)
```

Indexes: `nt_event(event_name)`, `nt_event_tracking(event_id)`, `nt_event_tracking(is_notified)`, `nt_receiver_audit(audit_id)`, `nt_outbox_event(published_at)`.

**[New in V2]** Unique index supporting BR-024: `nt_event_tracking(event_id, process_run) where missed_sla = true` — one "failed to occur" row per event and scheduled run.

### B.4 Legacy → target column mapping

Per-column mapping from `EVENT`, `EVENT_TRACKING`, `EVENT_SUBSCRIPTION`, `SUBSCRIBER`, `NOTIFICATION_AUDIT`, `RECEIVER_AUDIT` (§9.2 table) is the authoritative input to the DMS migration scripts (ADR-013). `Y/N` → `boolean`; `NUMBER` id → `uuid` (new surrogate, legacy id kept in a `legacy_id` column for reconciliation); the 16 seeded `PEWrkflw*` events (§4.3) migrated as `nt_event` rows.

## Appendix C — Event Catalogue

| **Event** | **Direction** | **Payload (identifiers + changed fields)** |
|----|----|----|
| `enrollment.workflow.*.v1`, `provider.*.v1`, `plan.*.v1` | Consumed (worker) | occurrence identifiers → mapped to `nt_event_tracking` |
| `notification.event.updated.v1` | Published (outbox) | `event_id`, changed fields |
| `notification.subscription.updated.v1` | Published (outbox) | `event_subscription_id`, changed fields |
| `notification.posted.v1` | Published (outbox) | `posted_event_id`, `event_name`, `subsystem` |
| `notification.dispatched.v1` | Published (outbox) | `posted_event_id`, channels, recipient count |
| `notification.delivery_failed.v1` | Published (outbox) | `posted_event_id`, channel, error code |
| `notification.sla_missed.v1` | Published (outbox) | `event_id`, `event_name`, window |
| `notification.sla_scan.completed.v1` **[New in V2]** | Published (outbox, final scan page) | `as_of`, `missed_count`, `dag_run_id` |
| `notification.purge.completed.v1` **[New in V2]** | Published (outbox, final purge page) | `as_of`, `deleted_count`, `dag_run_id` |
| `correspondence.requested.v1` | Published (outbox) | `module`, `report_name`, `locale`, recipient refs (no PII) |

All events carry the ADR-002 envelope; schemas registered in Glue Schema Registry. **Every published event is written to `nt_outbox_event` in the transaction of the change it asserts and published only by the Outbox Relay (C4).**

## Appendix D — Roles and Scopes [Changed in V2]

| **Scope** | **Grants** |
|----|----|
| `cmnote.notification.read` | Read events, subscriptions, subscribers, tracking, audit |
| `cmnote.notification.write` | Create/update events, subscriptions, subscribers |
| `cmnote.notification.send` | Post occurrences; send ad-hoc email / SMS |
| `cmnote.notification.admin` | DLQ view/replay; dispatch status |
| `cmnote.notification.batch` **[New in V2]** | `POST /v1/sla-scans`, `POST /v1/posted-events:purge` (Glue jobs only; client credentials) |

Roles map to scopes in the Tenant Registry; the service enforces scopes from the JWT. SOAP operations require the same scope as their REST replacement (§8.7.6).

## Appendix E — Batch Jobs [Changed in V2]

- **SLA scan** (Glue job, Airflow DAG `notification_sla_scan`): for each tenant, call `POST /v1/sla-scans` with `{ "asOf": "<run time>", "batchSize": 500, "continuationToken": null }` and repeat with the returned `continuationToken` until it is null. The Domain API evaluates `nt_event` rows with `has_sla = true`, posts one "failed to occur as scheduled" row per missed run (BR-012, BR-024) with its `notification.sla_missed.v1` outbox row, and on the final page writes `notification.sla_scan.completed.v1`. The worker dispatches the misses.
- **Purge** (Glue job, Airflow DAG `notification_purge`): for each tenant, call `POST /v1/posted-events:purge` with `{ "asOf": "<run time>", "batchSize": 1000, "continuationToken": null }` until the token is null. The Domain API deletes `nt_event_tracking` rows older than `DaysToKeepBeforePurge` with `archive = 'N'` (BR-013) using `ExecuteDeleteAsync`, never touches audit (BR-014), and writes `notification.purge.completed.v1` to the outbox on the final page.
- Glue jobs never connect to the database and never publish events (BR-023).

## Appendix F — OpenAPI Contracts

One document per module surface, written before implementation (ADR-033): `notification.openapi.yaml` covering `/v1/events`, `/v1/subscriptions`, `/v1/subscribers`, `/v1/posted-events`, `/v1/notifications`, `/v1/audit`, `/v1/sla-scans`, `/v1/dlq`; and `notification-events.asyncapi.yaml` for consumed and published events. Request/response shapes mirror the current-state DTOs (`Event`, `Subscription`, `PostEvent`, `SendMailRequestParams`, `SendAndPostSubscribedEventCriteria`, `Address`, `Attachments`) rendered as JSON with the standards of Appendix A.

**[New in V2]** The temporary SOAP surface is defined by the captured legacy WSDL/XSD in `api-specification/legacy-soap/` (Appendix A.6), not by OpenAPI.

## Appendix G — Verification against ARB, ADRs and Legacy Code [New in v2.1]

Sources checked: `ARB-Provider-Plus-Summary.md`, `ADR_Live_Document.txt` (ADR-001 – ADR-041), and the `mms-cms-note-delivered-r30.2609` repository. Status: **Aligned** — consistent; **Fixed** — corrected in v2.1; **Deviation** — conflicts with an ADR/ARB statement and is raised in §15.4; **Gap** — the ADR/ARB is silent or inconsistent.

### G.1 Mandated pointers

| Pointer | Where in this document | ADR / ARB check | Status |
|----|----|----|----|
| P1 EF Core instead of Npgsql | §5.1, §5.2, §9.3, §9.4, §15.3 rule 1 | No ADR/ARB prescribes an ORM. ADR-007 (Alembic only) met: EF migrations disabled. ADR-025 `hpp_db` met. Native AOT default (ARB §2.3, risk T-004) not met | Aligned; Native AOT **Deviation** |
| P2 Separate SOAP and REST hosts over one shared CRUD layer | §8.7 (diagram, key points, layering rules, auth, faults, operation map, retirement) | ADR-041 (no CQRS) met; ADR-026 / ARB §4.2 (CQRS mandatory) contradicted, but superseded by ADR-041. ADR-022 (no SOAP in target state, retire at Gate 3) requires an addendum for a new SOAP host. ADR-008 (API Gateway JWT authorizer for all traffic) applied to SOAP | Aligned with ADR-041; ADR-022 **Deviation** (addendum) |
| P2 key point: hosts thin | §8.7.2, §8.7.3, §15.3 rule 2 | — | Aligned |
| P2 key point: SOAP host calls shared layer, not REST | §8.7.2, §8.7.3 | — | Aligned |
| P2 key point: data change + outbox in one transaction | §8.6, §9.3, §9.5, BR-022 | ARB §9.5 outbox pattern | Aligned |
| P2 key point: SOAP temporary, retired per operation | §8.7.2, §8.7.6 | ADR-022 Gate 3 | Aligned (deadline Gate 3) |
| P3 Glue calls Domain API, no DB writes | §11, Appendix E, BR-023, §15.3 rule 11 | ADR-010 (Glue Spark + MWAA) met; ADR-020 pattern (only loader Glue jobs write `db_shared`) not affected | Aligned |
| P3 Domain API owns DB + outbox writes | §9.5, §11 | — | Aligned |
| P3 outbox-only path to backbone | §9.5, §10.3, §8.5, §8.7.3, §15.3 rule 8 | ADR-002 (Event Adapter only) met. ARB §9.5 "publish right after commit" compromise explicitly rejected | Aligned |
| P3 Domain APIs never write directly to Event Adapter | §8.1, §8.5 (IAM), §8.7.3 (architecture test), §12.1 | Relay moved out of the shared Infrastructure library into `notification-worker` | **Fixed** |

### G.2 ADR conformance

| ADR | Statement | This document | Status |
|----|----|----|----|
| ADR-002 | Event Adapter only; no synchronous cross-domain calls; canonical envelope; `pp.<domain>.<stream>` | Envelope (§10.3), `pp.notification.events`, outbox via Event Adapter. Migrated SOAP callers calling REST synchronously depend on Notification's domain classification | Aligned; caller path **Deviation** risk (§15.4) |
| ADR-002a | Glue Schema Registry | §10.3 | Aligned |
| ADR-004 | .NET 10 on EKS Auto Mode for APIs; Python 3.12 for Glue Spark | §5.2 | Aligned |
| ADR-005 | EKS for APIs; Lambda consumers for integration event workers | Worker (consumer, dispatch) on EKS | **Deviation** (§15.4) |
| ADR-007 | Tenant Registry tables; Alembic is the only migration tool | §9.4; feature flags now cited to ADR-007 | Aligned; citation **Fixed** (was ADR-018) |
| ADR-008 | API Gateway native JWT authorizer is the single entry for internal and public traffic | Glue and SOAP now enter through a private API Gateway with the JWT authorizer | **Fixed** (was "internal ingress") |
| ADR-009 | IAM-signed service-to-service | §8.5 | Aligned |
| ADR-010 | Glue Spark + MWAA, 99% within 4 h | §11, §13; Python shell idea raised | Aligned; job type open |
| ADR-011 | .NET 10 Native AOT BFF | NestJS 10 BFF (carried from v1.0) | **Deviation** (§15.4) |
| ADR-012 | Aurora PostgreSQL, database-per-tenant | §9.1 | Aligned |
| ADR-013 | DMS + scripts for data; Alembic for schema | §9.7 | Aligned |
| ADR-014 | IRM broker; client credentials, 90-day rotation | §5.2, §8.5, §8.7.4 | Aligned; rotation **Fixed** |
| ADR-015 | GitHub Actions, Terraform, SAM/CodeDeploy (Lambda) | EKS release tool unnamed | **Gap** (ARB §4.9); text **Fixed** |
| ADR-016 | OpenTelemetry, PII redaction, 7-year WORM audit | §9.6, §12.3 | Aligned |
| ADR-018 | InRule | Not used by this module; wrong citation for feature flags removed | **Fixed** |
| ADR-019 / ADR-021 | SSRS retired | §1.3, §8.3 | Aligned |
| ADR-022 | No WCF/SOAP in target state; retire at Gate 3 | Temporary CoreWCF SOAP host, Gate 3 deadline | **Deviation** (addendum, §15.4) |
| ADR-023 | Seven isolation boundaries on every PR | §12.2, both hosts | Aligned |
| ADR-024 | us-east-1 / us-west-2, RTO 15 min, RPO 10 min | §12.1, §13 | Aligned |
| ADR-025 | Seven `hpp_*` packages | `hpp_tenant_context`, `hpp_auth` added; `hpp_events`, `hpp_resilience` not in list | **Gap** (§15.4) |
| ADR-026 vs ADR-041 | CQRS mandatory vs not implemented | Follows ADR-041 | **Gap** in ADRs (§15.4) |
| ADR-029 | Parity ≥ 98% at Gate 3; known-difference register | §9.7; `DeleteSubscriber` difference registered | Aligned |
| ADR-031 | WAF on ALB / API Gateway, none at CloudFront; TLS 1.3 (1.2 legacy) | §8.5, §12.1 | **Fixed** (WAF placement) |
| ADR-033 | Spec-driven, OpenAPI first | §7.3, Appendix F; SOAP via captured WSDL | Aligned |
| ADR-037 | 90-day retention; DLQ per domain | §10.2 | Aligned; retention **Fixed** |
| ADR-038 | P95 ≤ 2 s API, ≤ 500 ms writes, ≤ 60 s propagation | §13 | Aligned |
| ADR-039 | Notification email via Correspondence / CaaS | SMTP kept behind `IEmailSender` | **Deviation** (open since v1.0) |

### G.3 Legacy code facts

| Claim in this document | Evidence in `mms-cms-note-delivered-r30.2609` | Status |
|----|----|----|
| `INotificationService` has 23 operations and inherits `IServiceAvailability`; operations declare `[FaultContract(typeof(ServiceException))]` | `components/bas/HP.NotificationServices/HPP.BAS.NotificationServices/INotificationService.cs` | Aligned |
| CoreWCF endpoints use `BasicHttpsBinding`; IIS WCF uses `SecuredHttpBinding_Large` | `HPP.BAS.NotificationServices/Startup.cs`; `HP.NotificationServices/Web.config` | Aligned |
| `PostEvent` creates the event if it does not exist | `HPP.NotificationServices.DataAccess/Events/CreatePostedEventDataAccess.cs` (`ExecuteQuery`: `eventId == null` → `InsertEventAndEventTrackingEntity`) | Aligned |
| Legacy `PostEvent` trusts the caller's `tenantId` | `HPP.BAS.NotificationServices/NotificationService.cs` (`InitializeAppConfigManager(tenantId)`) | Added |
| `DeleteSubscriber` physically deletes | `HPP.NotificationServices.Library/DataAccess/Subscribers/DeleteSubscribers.cs` (`DELETE FROM EVENT_SUBSCRIPTION`, `DELETE FROM SUBSCRIBER`) | **Fixed** (evidence now cited from code) |
| Current data access already uses EF Core | `HPP.NotificationServices.DataAccess/Entities/NotificationsDbContext.cs` (`OnModelCreating(ModelBuilder)`); EF6 only in the .NET Framework `HPP.NotificationServices.Main` | **Fixed** (§8.3, §9.3) |
| Seeded `PEWrkflw*` events | 14 in `SP78_01_EVENT_INSERT.sql` + 1 in `SP91` + 1 in `SP92` = 16 (oracle and mssql) | **Fixed** (was "15 in SP78") |
| `PKG_SYS_EVENTING.POST_EVENT`, `PKG_SYS_EVENTING.CREATE_NOTIFICATION_AUDIT` | `HPP.NotificationServices.Library/DataAccess/PostedEvents/CreatePostedEvent.cs`, `.../Audit/CreateNotifyAudit.cs` | Aligned |
| `ALLOWED_EMAIL_DOMAINS` allow-list | `HPP.BAS.NotificationServices/NotificationService.cs` | Aligned |
| SMS gateway `X-API-Key` / `X-App-Name`, `SmsAccountToken`, `#if DEBUG` certificate bypass, `Task.Run(...)` | `HPP.NotificationServices.Library/Business/NotificationService.cs` | Aligned |
| `DaysToKeepBeforePurge` | `HPP.NotificationServices.DataAccess/Events/PurgeTrackedEventsDataAccess.cs` | Aligned |
| Console jobs `ProcessPostedEventNotifications`, `ProcessScheduledEvent`, `PurgeTrackedEvents` | `HPP.NotificationServices.ConsoleApp/Program.cs` | Aligned |
| `INotificationCommandService`, `INotificationQueryService`, `IEventDistribution` have no consumer | Not provable from this repository alone; based on `mms-cms-note-consumers.html` and `NotificationEventService-CQRS-Relationship.html` | Aligned (external evidence) |
