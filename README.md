<img src="./assets/docchase-logo.svg" alt="DocChase logo" width="236" />

# Telegram Mini App for Document Chasing

## Overview

DocChase is a Telegram-first internal operator console for small accounting, tax, and document-heavy teams.

It helps teams track missing client documents, move stalled cases forward, and keep the operational state visible without introducing a full CRM, client portal, or file vault.

The product uses a hybrid model: the Telegram bot is the launch point, digest and alert channel, and fallback interface; the Telegram Mini App is the primary workspace for operators.

## Product Context

The idea came from a recurring workflow gap: teams can request documents, but follow-up often ends up split across chat threads, email, spreadsheets, and memory.

The project focuses on the point where cases quietly stall because required documents do not arrive and nobody has one clear next action.

The app covers:

- scanning active, overdue, and escalated cases;
- creating a case from a repeatable checklist template;
- tracking document-level status;
- preparing reminder drafts for an operator to send through the approved channel;
- snoozing, escalating, or closing a case;
- keeping an immutable activity history.

The current scope is deliberately narrow: it stores operational metadata and contacts, not document files; automatic client delivery, OCR, billing, and a client portal are outside this release.

## My Role

This was a solo project.

I handled:

- product framing and workflow definition;
- Telegram bot and Mini App interaction model;
- screen structure and UI implementation;
- React + TypeScript frontend;
- FastAPI API and Telegram authentication boundary;
- Postgres persistence and action history;
- local deployment, HTTPS tunnel verification, and bot runtime setup.

## Gallery

> The screens use synthetic demo cases and a demo operator environment. They do not contain client data.

<img src="./assets/screenshots/dashboard.png" alt="DocChase dashboard" width="350"><img src="./assets/screenshots/case-queue.png" alt="Case queue with filters" width="350"><img src="./assets/screenshots/create-case.png" alt="Create case workflow" width="350"><img src="./assets/screenshots/case-detail.png" alt="Case detail and operator actions" width="350"><img src="./assets/screenshots/templates.png" alt="Checklist template catalog" width="350">

## Tech stack

![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

## Project architecture

The project uses a hybrid Telegram architecture. Domain rules remain server-side, while the Mini App provides a focused operator UI.

The bot and scheduled jobs use the same application service as the Mini App API, so a case has one source of truth regardless of where an operator acts.

```mermaid
flowchart LR
    Operator["Operator in Telegram"] --> Bot["Telegram Bot\nlaunch, alerts, fallback"]
    Operator --> MiniApp["React Mini App"]
    MiniApp --> API["FastAPI API"]
    Bot --> Service["Application Service"]
    API --> Service
    Jobs["Digest and reminder jobs"] --> Service
    Service --> Postgres[("Postgres")]
```

## What I Did

I implemented the project end to end, including:

- server-side Telegram `initData` validation and allowlist-based access;
- secure session cookies for the Mini App API;
- case creation, checklist expansion, filtering, and dashboard aggregation;
- document status updates, reminder drafts, snooze, escalation, and close flows;
- immutable action events and idempotent mutations;
- Telegram long polling, menu-button launch, and operator notifications;
- Postgres-backed persistence with Google Sheets retained as a demo/import-export path.

## What This Project Shows

This case is relevant for:

- Telegram bots and Telegram Mini Apps;
- internal B2B workflow tools;
- React and FastAPI full-stack applications;
- document-driven accounting, tax, onboarding, or operations workflows;
- products that need practical authorization, audit history, and idempotent server actions.

It also supports my positioning in product-minded internal tools where the interface, workflow, and backend reliability need to work as one system.

## Links

- **Project code**: https://github.com/ivn-srg/ADD-DOCCHASE-BOT-REPOSITORY-URL
