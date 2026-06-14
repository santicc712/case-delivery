# Delivery CRM

> **Case study** · Parcel-tracking CRM unifying CDEK + Russian Post + AI free-text parsing · production · Nuxt 3 + PostgreSQL

[![Status](https://img.shields.io/badge/status-production-22c55e)]()
[![Role](https://img.shields.io/badge/role-developer-blue)]()
[![Stack](https://img.shields.io/badge/stack-Nuxt%203%20%2B%20Prisma-00DC82?logo=nuxt.js&logoColor=white)]()
[![AI](https://img.shields.io/badge/AI-OpenRouter%20%2F%20GPT--4o-412991?logo=openai&logoColor=white)]()

**Code:** private — access on request

---

## TL;DR

An internal CRM that lets employees create shipment orders against **CDEK** and **Russian Post (Почта России)** APIs from a single UI, with an **AI free-text parser** that turns "send a 2kg box from Moscow to Saint-Petersburg, sender +7..., recipient +7..." into a fully filled form. Plus order history, search, filters, Excel export, employee earnings, audit log. Built end-to-end on Nuxt 3 + PostgreSQL.

## Why this exists

The client's operators worked between two browser tabs (CDEK web admin and Pochta web admin) plus a chat where customers pasted free-text orders. Each shipment took 3-5 minutes of context-switching, copy-pasting, and re-typing. The brief was: one UI, one workflow, both delivery services behind it, *and* let the operator paste raw text from a chat and have the form pre-filled.

## What I built

- **Single-form order creation** that fans out to CDEK OAuth or Pochta API depending on the chosen service
- **AI parsing pipeline** — free-text → structured order (`POST /api/ai/parse`) via **OpenRouter / GPT-4o**, fields validated against the order schema before pre-filling
- **CDEK integration** — OAuth token caching, city search (`/api/delivery/cdek/cities`), tariff calculation (`/api/delivery/cdek/tariff`), order creation
- **Pochta integration** — tariff calculation, order creation
- **Order history** with search, multi-field filters, sorting, **Excel export** via `exceljs`
- **Employee earnings** — per-order accruals, monthly stats, accruals ledger
- **Auth & audit** — session-based auth (`nuxt-auth-utils`), `AuditLog` model captures every state-changing action
- **Phone mask** RU format (`+7 (###) ###-##-##`) via `maska`
- **Server-side route guard** + client-side guard combined

## Outcome

| | |
|---|---|
| Status | Production, used by the client's operators |
| Role | Developer — full-stack on the AI + CDEK + Pochta modules |
| Throughput | One CRM replaced two-tab + chat workflow |

## Stack

- **Framework** — Nuxt 3 (Vue 3 + Nitro)
- **UI** — `@nuxt/ui` v3 + Tailwind, light theme
- **DB** — PostgreSQL 16 (Docker, port 5433)
- **ORM** — Prisma 6 with 4 models (`Employee`, `Order`, `Accrual`, `AuditLog`)
- **Auth** — `nuxt-auth-utils` (session-based) + server middleware on `/api/*`
- **AI** — **OpenRouter** + GPT-4o for free-text order parsing
- **External APIs** — CDEK (OAuth-cached), Russian Post
- **Excel** — `exceljs`
- **Deploy** — Docker + Postgres compose, Nuxt build → preview/PM2

## Architecture

```
Operator
   │
   ▼
Nuxt 3 frontend (Vue 3, @nuxt/ui)
   │
   ▼  /api/* (Nitro server, file-based routes)
auth middleware → blocks unauthenticated except /api/auth/*
   │
   ├── /api/auth          (login / logout / me)
   ├── /api/orders        (create / list / export to xlsx)
   ├── /api/delivery
   │       ├── cdek       (cities / tariff / OAuth-cached)
   │       └── pochta     (tariff)
   ├── /api/earnings      (accruals / stats)
   └── /api/ai/parse      ──► OpenRouter GPT-4o
                                 │
                                 ▼
                          structured order JSON
                                 │
                                 ▼
                          form pre-fill on UI
   │
   ▼
PostgreSQL via Prisma  (Employee · Order · Accrual · AuditLog)
```

## What I learned

- **A thin AI layer at the edge is the right shape for CRM** — the LLM doesn't talk to CDEK directly; it parses noisy input into a typed schema that the rest of the system already understands. One function, easy to test, easy to swap models
- **OpenRouter beats SDK lock-in for business apps** — the operator-side AI doesn't care if it's GPT-4o today and Claude tomorrow; one HTTP call, one prompt, model-agnostic
- **Always cache the OAuth token** — CDEK rate-limits aggressively; first-class token caching on the server (with refresh-on-401) cut p95 of every order creation in half
- **Audit log paid for itself in week one** — when something goes wrong, the operator wants a trail. `AuditLog` was the cheapest insurance I shipped
- **Prisma + Nuxt + server-routes is the sweet spot for solo-built internal tools** — file-based routing kills boilerplate, Prisma migrations keep schema honest, Nuxt's auth-utils + middleware handle session security correctly by default

## Code access

Source code is in a private repository. Happy to share read access with hiring teams on request — ping me on **[Telegram @santicc712](https://t.me/santicc712)**.

---

<details>
<summary><b>🇷🇺 По-русски</b></summary>

<br/>

**Case study** · CRM объединяет СДЭК + Почту России + AI-парсинг свободного текста · production · Nuxt 3 + PostgreSQL

### TL;DR

Внутренняя CRM, где операторы создают заказы через API **СДЭК** и **Почты России** в одном UI, с **AI-парсером свободного текста**, превращающим «отправь 2кг коробку из Москвы в Питер, отправитель +7..., получатель +7...» в полностью заполненную форму. Плюс история заказов с поиском, фильтрами, экспорт в Excel, начисления сотрудникам, audit log. End-to-end на Nuxt 3 + PostgreSQL.

### Зачем

Операторы заказчика работали между двумя вкладками браузера (СДЭК-админка и Почта-админка) плюс чат, куда клиенты вставляли свободный текст заказа. На каждый заказ уходило 3-5 минут переключений и копипасты. Задача: один UI, один воркфлоу, обе службы под капотом, *и* возможность вставить сырой текст из чата с предзаполнением формы.

### Что сделал

- **Единая форма создания заказа**, которая под капотом идёт в CDEK OAuth или Почту в зависимости от выбранной службы
- **AI-пайплайн парсинга** — свободный текст → структурированный заказ (`POST /api/ai/parse`) через **OpenRouter / GPT-4o**, поля валидируются по схеме перед префиллом
- **СДЭК-интеграция** — кеширование OAuth-токена, поиск городов, расчёт тарифа, создание заказа
- **Почта-интеграция** — расчёт тарифа, создание заказа
- **История заказов** с поиском, мультифильтрами, сортировкой, **Excel-экспорт** через `exceljs`
- **Начисления сотрудникам** — accruals по заказам, месячная статистика, реестр
- **Auth + audit** — session-based (`nuxt-auth-utils`), `AuditLog` пишет любое state-changing действие
- **RU phone-mask** (`+7 (###) ###-##-##`) через `maska`
- Двойной guard: server middleware + client middleware

### Результат

- Продакшн, используется операторами заказчика
- Я — разработчик, full-stack на модулях AI + СДЭК + Почта
- CRM заменил воркфлоу из двух вкладок + чата

### Стек

- **Framework** — Nuxt 3 (Vue 3 + Nitro)
- **UI** — `@nuxt/ui` v3 + Tailwind
- **DB** — PostgreSQL 16
- **ORM** — Prisma 6, модели `Employee · Order · Accrual · AuditLog`
- **Auth** — `nuxt-auth-utils` + server middleware
- **AI** — **OpenRouter** + GPT-4o для парсинга
- **External** — СДЭК (OAuth-cached), Почта России
- **Excel** — `exceljs`
- **Deploy** — Docker + Postgres compose, Nuxt build

### Что вынес

- **Тонкий AI-слой на границе — правильная форма для CRM** — LLM не говорит со СДЭКом напрямую; он парсит грязный ввод в типизированную схему, которую остальная система уже понимает. Одна функция, легко тестировать, легко менять модель
- **OpenRouter побеждает vendor lock-in для бизнес-приложений** — операторской стороне неважно GPT-4o сегодня или Claude завтра; один HTTP-call, один промпт
- **Всегда кешируй OAuth-токен** — СДЭК жёстко rate-лимитит; first-class token caching на сервере (refresh on 401) урезал p95 создания заказа вдвое
- **Audit log окупился на первой неделе** — когда что-то ломается, оператор хочет след. `AuditLog` — самая дешёвая страховка
- **Prisma + Nuxt + server routes — sweet spot для соло-built internal tools** — file-based routing убивает boilerplate, Prisma миграции держат схему в порядке, `nuxt-auth-utils` + middleware закрывают session-security по умолчанию

### Доступ к коду

Исходники в приватном репо. Готов дать read-доступ командам найма — пингуй в **[Telegram @santicc712](https://t.me/santicc712)**.

</details>
