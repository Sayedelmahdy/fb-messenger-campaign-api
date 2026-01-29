# Facebook Messenger Campaign API

Professional backend API to manage Facebook Messenger marketing campaigns, page connections, sender sync, and real-time notifications. Built with ASP.NET Core 8, EF Core, JWT auth, and Facebook Graph API integration.

---

## Project Summary

This project is a production-ready backend that enables a business to:
- Connect Facebook Pages securely through OAuth and long-lived Page access tokens.
- Sync Page conversations/senders into a local database for targeting.
- Create, schedule, and send Messenger campaigns with personalization and image support.
- Receive incoming Facebook messages via Webhooks and push real-time updates to the frontend via SignalR.
- Manage users (admin-driven), password flows, and email notifications with rate-limited delivery.
- Monitor system logs, troubleshoot issues, and keep messaging compliant with Facebook policies.

The API includes background services for scheduled campaign delivery and notification cleanup, and it is designed for secure, scalable deployment behind reverse proxies.

---

## Key Capabilities

- **Facebook OAuth + Page Connect** (token verification + auto webhook subscription)
- **Campaign Management** (draft, scheduled, send now, progress tracking)
- **Personalized Messages** with placeholders and time-zone aware scheduling
- **Image Handling** (multi-image uploads → optimized WebP storage)
- **Incoming Messages & Webhook Processing**
- **Real-time Notifications** via SignalR (messages + campaign progress + notifications)
- **Admin Tools** (user management, email quota, log viewer)
- **Rate Limits & Reliability** (Facebook + email quotas + retry/backoff)

---

## Tech Stack

- **Backend:** ASP.NET Core 8 (C#)
- **Auth:** JWT + ASP.NET Identity
- **Database:** SQL Server + EF Core
- **Realtime:** SignalR
- **Email:** Resend API with rate limiting
- **Logging:** Serilog (file + console)
- **Media:** ImageSharp (WebP conversion)
- **Facebook:** Graph API + Webhooks

---

## Architecture Overview

```mermaid
flowchart LR
    FE[Frontend App] -->|JWT + REST| API[ASP.NET Core API]
    FE -->|SignalR| HUB[Notifications Hub]
    FB[Facebook Graph API] -->|Webhooks| API
    API --> DB[(SQL Server)]
    API --> FB
    API --> EMAIL[Resend Email API]
```

---

## Core Flows

### 1) Facebook Page Connection
- User requests OAuth URL → connects Facebook account
- API exchanges code for user access token
- API fetches Page list + Page access tokens
- Page token is verified via `/debug_token`
- Page saved + auto-subscribed to webhook

### 2) Sender Sync
- API calls Facebook conversations endpoint
- Participants are stored as `Senders`
- Sender profiles cached and linked to Pages

### 3) Campaign Lifecycle
- Create campaign (JSON or multipart with images)
- Set scheduled time (UTC stored, client tz via `X-Timezone`)
- Scheduled campaigns auto-send every minute
- Sends enforce 24-hour messaging window
- Progress updates via SignalR + notifications

### 4) Incoming Messages
- Facebook Webhook sends messages/postbacks/reads
- API stores incoming messages
- Pushes real-time notifications to frontend

---

## Product Modules (High-Level)

- **Authentication & User Admin**: secure login, admin-managed users, password flows
- **Facebook Page Connect**: OAuth + verified Page tokens + webhook subscription
- **Sender Management**: sync and track Page conversations for targeting
- **Campaign Engine**: create, schedule, send, and track results
- **Inbox Intelligence**: inbound messages, read states, and notifications
- **Real-Time Hub**: live updates for messages and campaign progress
- **Operations**: logs, quotas, and diagnostics for admins

---

## Message Personalization

Supported placeholders inside campaign messages:
- `{{firstName}}`
- `{{lastName}}`
- `{{fullName}}`
- `{{current-time}}`
- `{{current-date}}`
- `{{current-datetime}}`

Client timezone can be passed via `X-Timezone` header (IANA or Windows ID).

---

## Configuration

Use environment variables or a secrets manager. Do NOT commit secrets to GitHub.

Typical configuration includes:
- Database connection
- JWT issuer/audience/secret
- Facebook App ID/Secret, Graph API version, webhook verify token
- Email provider API key
- Frontend URL (for OAuth redirects)

---

## Local Development (High-Level)

Requirements:
- .NET SDK 8
- SQL Server (local or remote)

Typical steps:
- Restore packages
- Apply migrations
- Run the API

Swagger UI is available in development, and secured in production.

---

## Database & Models

Core entities:
- `ApplicationUser` (Identity)
- `FacebookPage`
- `Sender`
- `Campaign`
- `CampaignRecipient`
- `IncomingMessage`
- `OutgoingMessage`
- `UserNotification`

---

## Background Services

- **CampaignSchedulerService**: sends scheduled campaigns every minute.
- **NotificationCleanupService**: deletes old notifications based on retention days.

---

## Logging & Monitoring

- Structured logging with Serilog
- Admin log tools for file discovery, search, stats, and cleanup

---

## Security Notes

- JWT is required for protected endpoints.
- Swagger UI is protected with Basic Auth in production.
- Facebook webhook signatures are verified (SHA-256/SHA-1).
- **Seeded Admin** user exists for bootstrap; change immediately in production.
- Secrets in `appsettings.json` should be moved to environment variables.

---

## Real-Time Events (SignalR)

Client receives events such as:
- `ReceiveNewMessage`
- `CampaignProgress`
- `CampaignCompleted`
- `ReceiveNotification`
- `NotificationUpdated`
- `NotificationBadgeUpdated`
