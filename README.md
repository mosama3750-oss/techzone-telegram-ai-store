# TechZone — Intelligent Telegram AI Store System

![DEPI](https://img.shields.io/badge/DEPI-Graduation%20Project-1768A5?style=flat-square)
![n8n](https://img.shields.io/badge/Orchestration-n8n%20(5%20Workflows)-0EAA7C?style=flat-square)
![Telegram](https://img.shields.io/badge/Interface-Telegram%20Bot%20API-26A5E4?style=flat-square)
![OpenRouter](https://img.shields.io/badge/AI-OpenRouter%20(GPT--4o--mini)-D6B018?style=flat-square)
![Version](https://img.shields.io/badge/Version-2.0-1E2836?style=flat-square)

**TechZone** is an end-to-end computer hardware e-commerce and store-operations platform running entirely inside **Telegram** and orchestrated by **n8n** across 5 modular workflows (221 nodes).

Customers browse a live product catalog, manage a 5-slot shopping cart, submit validated checkout forms, or chat with a bilingual AI sales & support assistant. Store managers operate through a dedicated Manager Bot with one-click order approval/rejection, automatic inventory deduction, a private AI Manager assistant, and automated HTML Business Intelligence dashboards.

---

## Key Features

### Customer Bot
* **Dynamic Telegram Storefront:** Categories and product detail cards are generated dynamically from Google Sheets; the **Add to cart** button appears only when `Status = Available`.
* **5-Slot Smart Cart:** Add up to 5 products, view live totals, delete individual slots with recalculated totals, or clear the entire cart (`DLT-ALL`).
* **Validated Checkout Form:** Custom dark-themed checkout form validating Egyptian mobile numbers (`+201[0125]XXXXXXXX`) and all 27 Egyptian governorates.
* **Multilingual AI Sales & Support Agent:** Fluent in Egyptian Arabic, Modern Standard Arabic, English, and Franco-Arabic (replies in Arabic script), with 15 connected tools, Member vs. Guest privacy isolation, inventory privacy, and support ticket creation.
* **Redis Message Batching:** Merges rapid consecutive messages over an 8-second window so the AI responds once with full context.

### Store Manager Bot & Automation
* **Controlled Order Approval Pipeline:** Hourly pending-order alerts with inline **Approve** / **Reject** buttons; approving validates live stock, deducts inventory, marks zero-stock items `Unavailable`, and notifies the customer.
* **Private Manager AI Assistant:** Restricted to the authorized manager's Telegram ID, enabling natural-language business queries and verified sheet updates with immutable ID protection and no delete access.
* **Scheduled Operations & BI Dashboards (`Africa/Cairo`):**
  * **Every 15 min:** Idle AI chat reset (back to Bot menu mode) & abandoned cart expiry.
  * **Every 1 hour:** New pending-order alerts to the manager.
  * **Daily at 23:59:** Interactive Chart.js HTML Sales Dashboard (12 KPIs, 4 charts, product & governorate tables, and 6 data-quality checks).
  * **Daily at 09:00:** Low-stock inventory report (Out of Stock, Critical `1–2`, Low `3–5`).
  * **Every 6 hours:** Searchable, priority-filterable Open Support Tickets HTML Dashboard.
* **Centralized Error Monitoring:** Automatic Gmail alerts whenever any workflow encounters an unhandled failure.

---

## System Architecture

```mermaid
flowchart LR
    Cust["Customer (Telegram)"] <--> CB["Customer Bot"]
    CB <--> WF1["depi graduation project\n(124 Nodes)"]

    Mgr["Store Manager (Telegram)"] <--> MB["Manager Bot"]
    MB <--> WF3["Manager Agent\n(21 Nodes · AI + Router)"]
    WF3 -- "callback_query" --> WF2["orders Sub-Workflow\n(23 Nodes · Stock & Approval)"]
    WF2 --> CB

    CRON["6 Cron Schedules\n(Africa/Cairo)"] --> WF4["triggers\n(51 Nodes · Alerts & BI)"]
    WF4 --> MB

    WF1 & WF2 & WF3 & WF4 <--> DATA[("Google Sheets (10 Tabs)\nSupabase · Redis · OpenRouter")]
    WF1 & WF2 & WF3 & WF4 -. "On Error" .-> WF5["Error workflow\n(2 Nodes · Gmail Alert)"]
```

---

## Workflows Inventory (`workflows/`)

| File | Workflow Role | Trigger | Nodes |
| :--- | :--- | :--- | :---: |
| `depi-graduation-project.json` | Customer storefront, cart, checkout form, Redis batching & Customer AI Agent | Telegram (`message`, `callback_query`) | 124 |
| `triggers.json` | 6 scheduled jobs (session reset, cart expiry, order alerts, BI & ticket dashboards, low-stock report) | 6 Schedule Triggers | 51 |
| `orders.json` | Sub-workflow for order approval/rejection, stock validation, inventory deduction & customer notifications | Execute Workflow Trigger (`passthrough`) | 23 |
| `manager-agent.json` | Unified Manager Bot webhook: verifies manager ID, routes `callback_query` to `orders`, runs Manager AI Agent | Telegram (`message`, `callback_query`) | 21 |
| `error-workflow.json` | Dispatches Gmail notifications when any operational workflow fails | Error Trigger | 2 |

---

## Technology Stack

* **Orchestration:** n8n (visual workflows + JavaScript Code nodes)
* **Messaging Interface:** Telegram Bot API (2 Bots: Customer Bot & Manager Bot)
* **Operational Database:** Google Sheets (`Products`, `Cart`, `orders`, `order items`, `client data`, `Tickets`, `store settings`, `Policies`, `FAQS`, `Logs`)
* **Conversation State:** Supabase (`conversations` table)
* **Message Debouncing:** Redis (`buf:{chat_id}`, `last:{chat_id}`)
* **AI / LLM:** OpenRouter (`openai/gpt-4o-mini`)
* **Dashboards & Alerts:** HTML5 / CSS3 / Chart.js & Gmail

---

## Repository Structure

```text
techzone-telegram-ai-store/
├── workflows/
│   ├── depi-graduation-project.json
│   ├── manager-agent.json
│   ├── orders.json
│   ├── triggers.json
│   └── error-workflow.json
├── presentation/
│   └── TechZone_DEPI_Presentation_v2.pdf
├── docs/
│   └── TechZone_Technical_Documentation_v2.pdf
├── .gitignore
└── README.md
```

---

## Setup & Deployment

> **Security Notice:** All workflow JSON files in this repository are sanitized. Before activating, replace placeholders (`<YOUR_TELEGRAM_BOT_TOKEN>`, `<YOUR_GOOGLE_SHEET_ID>`, `<YOUR_MANAGER_TELEGRAM_ID>`, `<YOUR_EMAIL>`) and connect your own credentials in n8n.

1. **Provision External Services**
   * Create two Telegram bots via `@BotFather` (Customer Bot and Manager Bot).
   * Create a Google Sheets workbook with the 10 tabs listed above.
   * Create a Supabase table named `conversations` (`telegram_chat_id`, `handler`, `updated at`).
   * Set up a Redis instance and obtain an OpenRouter API key.
2. **Import into n8n**
   * Import all 5 JSON files from `workflows/` into n8n.
   * Bind credentials for Telegram (both bots), Google Sheets, Supabase, Redis, OpenRouter, and Gmail.
   * Set `timezone = Africa/Cairo` and assign `error-workflow` as the Error Workflow for the 4 operational workflows.
3. **Publish & Test**
   * Publish all 5 workflows. Because `orders` uses an `Execute Workflow Trigger` invoked by `Manager Agent`, both Manager AI chat and Approve/Reject buttons share a single Manager Bot webhook without collision.

---

## Project Team

* **Developers:** Mohamed Osama, Bola Fayez, Hanaa Abu El-Saoud
* **Testing & QA:** Asmaa El-Kashef, Ziad Anwar, Ziad Mamdouh
* **Supervisor:** Eng. Marwan Ahmed
* **Program:** Digital Egypt Pioneers Initiative (DEPI) — December 2026
