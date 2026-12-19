# YugiLight - a private social network for every event

**YugiLight** gives every event, from weddings and britot to family celebrations, its own short-lived private social network, with a design of its own: guests upload photos and videos, browse a shared feed, find photos of themselves, sign the guestbook, find their seat and send a cash gift. Hosts get an admin dashboard for the guest list, WhatsApp invitations and RSVPs, design and moderation. After the event, all media is archived to Google Drive and the live site winds down.

Beyond the host dashboard, which keeps the planning organized and the budget exact, YugiLight gives hosts **their event from their guests' point of view**.

**Website:** [yugilight.events](https://yugilight.events)

> The source code is private. This page describes the system, the engineering decisions behind it and its results.

<p align="center">
  <img src="yugilight-overview.gif" alt="Overview video" width="85%">
  <br>
  <sub><a href="yugilight-overview.mp4">Watch in full quality</a></sub>
</p>


**Role:** YugiLight is one of the products of the software development business I run with my partner. My areas: the face-recognition service and its admin review UI, the guest management screen, data-retention purging, request correlation across services and signed media URLs.

**Stack:** TypeScript · Next.js · NestJS · Python · FastAPI · Postgres with pgvector · GCP Cloud Run · Pub/Sub · Cloud Tasks · Cloud Scheduler · Terraform · Cloudflare · AWS Rekognition · WhatsApp Cloud API · pnpm and Turborepo monorepo

---

## The problem it solves

Running an event means juggling separate tools: a spreadsheet for the guest list, WhatsApp messages sent one by one for invitations and RSVPs, a separate budget, and gifts collected through several apps. During the event, the photos guests take end up scattered across hundreds of phones, and the hosts never see most of them.

YugiLight brings it into one place: a dashboard that keeps the planning organized and the budget exact, and a private guest app that collects every photo, blessing and gift, so the hosts get their event from their guests' point of view.

## By the numbers

| | |
|---|---|
| **283** | guests at the pilot event, each with a personal invite link |
| **5** | backend services and **3** web apps in one monorepo |
| **100%** | of original media verified by MD5 before the cloud copy was purged |
| **7 days** | until face data is purged automatically |

## Status

- **Pilot event run in production for 283 guests** - from WhatsApp invitations through the live guest feed to the post-event archive
- **Archive verified:** every original media file copied to Drive and checked by MD5 before the cloud copy was purged
- **Next:** a celebration layer above events, so one host can run a series of related events with overlapping guest lists

<p align="center">
  <img src="site-home.jpg" alt="The YugiLight website" width="49%">
  <img src="site-apps.jpg" alt="The host app and the guest app" width="49%">
</p>

---

## Architecture

Services are split by lifecycle and responsibility, not by load. Designed for a boutique scale of a few events a month, everything scales to zero between events.

```mermaid
flowchart LR
    G[Guest phone] --> CF[Cloudflare<br/>per-event subdomain]
    H[Host] --> CF
    CF --> GA[Guest app<br/>Next.js]
    CF --> AD[Admin dashboard<br/>Next.js]
    GA --> CA[core-api<br/>NestJS]
    AD --> CA
    GA -. gift checkout .-> PS[payments-service]
    CA --> FS[face-service<br/>FastAPI]
    CA --> PG[(Postgres + pgvector)]
    CA --> GCS[(Cloud Storage<br/>media)]
    PS --> PG
    FS --> PG
```

## Event-driven pipelines

```mermaid
flowchart LR
    CA[core-api] -->|domain events| PSUB{{Pub/Sub}}
    SCH[Cloud Scheduler] -->|invite waves| CT{{Cloud Tasks<br/>rate-limited}}
    PSUB --> MS[messaging-service]
    CT --> MS
    PSUB --> FI[face indexing]
    PSUB --> AJ[archival job]
    MS <-->|send · RSVP replies| WA[WhatsApp]
    AJ -->|verified copy, then purge| DR[Google Drive]
```

- **WhatsApp RSVP loop:** scheduled invitation and reminder waves through a rate-limited queue, with guests replying by button.
- **Gift payments** settle directly to the hosts; the platform never holds the money.
- **Archival:** media is copied to Drive, each file verified, and only then removed from cloud storage.

## Face recognition

Guests find photos of themselves without ever uploading a selfie.

```mermaid
flowchart LR
    UP[Photo uploaded] --> IDX[Index every face<br/>in the photo]
    IDX --> EDGE[Similarity edges<br/>between faces]
    EDGE --> CL[Clustering<br/>no extra provider calls]
    CL --> CAT[Catalogue of face crops]
    CAT --> CLAIM[Guest claims<br/>a face as herself]
    CLAIM --> MATCH[Her photos]
```

- **Consent at the moment of use:** the guest's tap on her own face is the consent moment, and the exact consent text and time are stored verbatim.
- **Privacy controls:** face data is biometric, so processing is confined to the EU, the provider is opted out of using the content for service improvement, and face data is purged automatically 7 days after indexing.
- Each event has its own face collection, so a guest only ever sees photos from events she was invited to.

## Engineering practice

- Monorepo with shared schemas between services, and per-stack engineering standards.
- Several coding agents worked in parallel, each in its own worktree with clearly owned paths and explicit locks on shared resources.
- Runbooks for every production operation: migrations, event day, data purge and wind-down.

<!-- screenshots: add images to assets/ and reference them here -->
