🇺🇸 English | 🇪🇸 [Español](README.es.md)

# La Granja Case Study: Redesign of a Cattle Ranch Management App

> Case study — redesign and second version of a daily-use cattle ranch management app (26 screens): price per kilo, auditable figures down to each entry, herd reconciliation, offline mode, server-verified roles, stocking rate per paddock, fire/rain map and an assistant (Ionic 8, Angular 18, Firebase/Firestore, Chart.js, PWA).

**I redesigned a daily-use app for a Bolivian cattle ranch and took it to a second version that went from being "a cash book with attachments" to a system that answers production questions.**

![Ionic 8](https://img.shields.io/badge/Ionic%208-3880FF?style=flat-square&logo=ionic&logoColor=white) ![Angular 18](https://img.shields.io/badge/Angular%2018-DD0031?style=flat-square&logo=angular&logoColor=white) ![Firebase / Firestore](https://img.shields.io/badge/Firebase%20%2F%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white) ![PWA offline](https://img.shields.io/badge/PWA%20offline-5A0FC8?style=flat-square&logo=pwa&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

> **Note:** project developed for a private client. This repository documents the case without source code or real data. **All screenshots come from the demo environment with fictitious data.**

Period: November – December 2026.

---

## Problem

- The app recorded how much money came in, but **not how many kilos left the ranch**: there was no price per kilo.
- The dashboard figures could not be audited and did not match the bank.
- A shortfall in head count was indistinguishable from a counting error.
- **With no signal the app opened empty**, exactly where it is needed most: out in the field.
- Any user could delete years of records, and a secret was exposed in the browser code.

## Solution

Work in **waves**, each deployed and verified before the next:

**Wave 0 — Reliable foundation**
- Firestore offline persistence with an "offline" banner.
- Read-only / Administrator / Manager profiles with **server-side security rules**.
- *Append-only* audit log: who changed what, when, and what it said before.
- Removal of the exposed secret and server-side filtered queries.

**Wave 1 — Production**
- **Price per kilo** for sales and purchases (derived values are computed, never stored).
- Opening balance per period so that the balance matches the bank.
- **Herd reconciliation**: previous + births + purchases − sales − deaths − consumption ≟ counted; if data is missing it says so instead of inventing a reconciliation.
- Costs grouped by concept, person in charge, account and ranch, drillable down to each entry.

**Also:** stocking rate per paddock, a **fire-hotspot and rainfall map** near each ranch (public satellite data), alerts and a conversational assistant for recording operations.

## Architecture

```mermaid
flowchart LR
    U["Users<br/>Read-only · Admin · Manager"] --> APP["Ionic 8 + Angular 18<br/>PWA"]
    APP <-->|"offline cache"| FS[("Cloud Firestore")]
    FS --- RG["Security rules<br/>by profile (server)"]
    APP --> CALC["Pure calculation modules<br/>livestock · herd · dashboard"]
    APP --> BIT["Append-only audit log"]
    APP --> MAPA["Fire/rain map<br/>public satellite data"]
    VER["Verifiers: real browser +<br/>Python cross-check + REST attack"] -.verify.-> APP
    VER -.verify.-> RG
```

## Screenshots (before → after, demo environment)

| Before | After |
|---|---|
| ![Previous menu](docs/capturas/login-antes-1440.png) | ![New dashboard](docs/capturas/ola0-tablero-1440.png) |
| ![Previous chart](docs/capturas/graficos-ingresoegreso-antes-1440.png) | ![Ranch map](docs/capturas/mapa-completo-1440.png) |
| ![Income and expenses before](docs/capturas/ingresos-egresos-antes-1440.png) | ![Income and expenses after](docs/capturas/ingresos-egresos-despues-1440.png) |

| Assistant | Offline mode (mobile) | Fire alerts (mobile) |
|---|---|---|
| ![Assistant](docs/capturas/v3-asistente-1440.png) | ![Offline](docs/capturas/ola0-sin-conexion-390.png) | ![Alerts](docs/capturas/alertas-390.png) |

## Results

- **76 automated checks, 0 failures** (progress report of December 2, 2026): scripts that click the buttons in a real browser, cross-checking of every figure against an independent calculation in Python, and REST API attacks against the security rules.
- Waves 0 and 1 finished, deployed and verified in the demo environment, without touching production.
- 5 pre-existing defects found and fixed (e.g. an unprotected admin route that opened eight screens without a session).

## My role

Diagnosis, UX redesign of 26 screens, development, security rules, automated verification and documentation (through IA FACIL BOLIVIA).

## Stack

Ionic 8 · Angular 18 · TypeScript · Firebase (Firestore and security rules) · Chart.js · PWA · Python and Node.js (verification scripts)

## Rights

© 2026 Ivan Fabricio Pedraza Araujo. **All rights reserved.** This repository is a documentary case study: it contains no source code, credentials or client data.
