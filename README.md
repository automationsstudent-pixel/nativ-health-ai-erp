# AI-ERP on n8n: course final project

Final project for the John Bryce **AI & Automations** course (53500).
An AI-powered mini ERP for **Nativ Health** (נתיב), a fictional Israeli importer of electronic home-health devices (blood pressure monitors, glucose meters, oximeters, thermometers, hearing aids and more). Its mission is to close gaps in access to care, at home and abroad: *"A path to care, wherever you live."*
Airtable is the database, n8n Cloud runs the automations, three AI agents talk to the owner, customers and leads, and a single-file admin app manages everything through one webhook.

**Live admin app:** https://automationsstudent-pixel.github.io/nativ-health-ai-erp/ (it asks for a key under *הגדרות חיבור*; the key is not in this repo, see [Admin app](#admin-app-dashboardhtml)).

> The business plays the role of the store in the course brief. The demo catalog is 8 home-health devices (`data/Products.csv`). The support bot's knowledge base is the Nativ Health FAQ (`docs/nativ-health-faq.md`, 134 questions in Hebrew plus an English summary), written for this business: home-health devices, shipping to five markets, hygiene rules for returns, warranty per device and no medical advice. On top of the graded course core, the system is **bilingual (Hebrew RTL / English LTR)** and has a **configurable multi-market tax engine**: tax rules for Israel, Canada (Ontario), the US (Texas), Germany and Kenya live in an Airtable table, are edited from the admin app, and are applied to every invoice by WF1. Hook: *one hearing aid, five tax answers*.

## Try the bots

| Customer service bot | Manager bot |
|---|---|
| [@NativHealth_Support_bot](https://t.me/NativHealth_Support_bot) | [@NativHealth_Manager_bot](https://t.me/NativHealth_Manager_bot) |
| <img src="docs/bots/qr-support-bot.png" width="220" alt="QR code for @NativHealth_Support_bot"> | <img src="docs/bots/qr-manager-bot.png" width="220" alt="QR code for @NativHealth_Manager_bot"> |
| Open to anyone. Ask about shipping, returns, warranty or products, in Hebrew or English. Ask for a human ("נציג", "אפשר לדבר עם נציג", "talk to a human") to get one. | Answers only the owner's Telegram account. Anyone else gets "אין הרשאה" (no access). |

The bots run on the live n8n Cloud instance, so they answer only while the workflows are published.

## Screenshots

All screenshots are in [`docs/screenshots/`](docs/screenshots/). Personal emails and Telegram chat ids are blurred.

### Admin app (live data)

| Overview | Invoices |
|---|---|
| <img src="docs/screenshots/app-overview-he.png" alt="Overview: revenue, issued invoices, revenue by month and by market"> | <img src="docs/screenshots/app-invoices-he.png" alt="Invoices with market, tax label, currency and PDF link"> |
| **Tax engine (English)** | **Tax engine (Hebrew)** |
| <img src="docs/screenshots/app-tax-engine-en.png" alt="Tax engine: one product, five tax answers"> | <img src="docs/screenshots/app-tax-engine-he.png" alt="Tax engine matrix in Hebrew"> |
| **Products with the tax rate per market** | **Leads** |
| <img src="docs/screenshots/app-products-he.png" alt="Product catalog with tax rate per market"> | <img src="docs/screenshots/app-leads-he.png" alt="Leads with status filters"> |
| **Tasks (incl. handoffs from the bot)** | **Customer channels** |
| <img src="docs/screenshots/app-tasks-he.png" alt="Tasks"> | <img src="docs/screenshots/app-channels-en.png" alt="Customer channels in the settings"> |

| AI assistant (Hebrew) | AI assistant (Hebrew, leads) | AI assistant (English) |
|---|---|---|
| <img src="docs/screenshots/app-assistant-he.png" width="260" alt="Assistant answering invoice questions in Hebrew"> | <img src="docs/screenshots/app-assistant-he-leads.png" width="260" alt="Assistant answering lead questions in Hebrew"> | <img src="docs/screenshots/app-assistant-en.png" width="260" alt="Assistant answering a tax question in English"> |

### Bots, email and invoices

| Customer service bot (WF5) | Manager bot (WF9) |
|---|---|
| <img src="docs/screenshots/bot-support.png" width="320" alt="Customer service bot menu in Hebrew with an answer"><br><img src="docs/screenshots/bot-support-en.png" width="320" alt="Customer service bot menu in English"> | <img src="docs/screenshots/bot-manager.png" width="320" alt="Manager bot"> |
| **Sales email (WF4a)** | **Reply handling (WF4b)** |
| <img src="docs/screenshots/email-sales.png" alt="Sales cold email"> | <img src="docs/screenshots/email-reply.png" alt="Reply to a lead"> |
| **Invoice PDF in Drive (WF8)** | **Invoice template** |
| <img src="docs/screenshots/invoice-pdf.png" alt="Issued invoice PDF"> | <img src="docs/screenshots/invoice-preview.png" alt="Invoice template preview"> |

### Airtable

| Invoices | Products |
|---|---|
| <img src="docs/screenshots/airtable-invoices.png" alt="Airtable Invoices table"> | <img src="docs/screenshots/airtable-products.png" alt="Airtable Products table"> |

### n8n workflows

| WF1 Validate invoice + tax | WF3 Lead intake | WF4a Sales email |
|---|---|---|
| <img src="docs/screenshots/wf1.png" alt="WF1"> | <img src="docs/screenshots/wf3.png" alt="WF3"> | <img src="docs/screenshots/wf4a.png" alt="WF4a"> |
| **WF4b Check replies** | **WF5 Customer service bot** | **WF6 FAQ to Qdrant** |
| <img src="docs/screenshots/wf4b.png" alt="WF4b"> | <img src="docs/screenshots/wf5.png" alt="WF5"> | <img src="docs/screenshots/wf6.png" alt="WF6"> |
| **WF7 Products to Qdrant** | **WF8 Issue invoice** | **WF9 Manager bot** |
| <img src="docs/screenshots/wf7.png" alt="WF7"> | <img src="docs/screenshots/wf8.png" alt="WF8"> | <img src="docs/screenshots/wf9.png" alt="WF9"> |
| **WF13 App API** | **WF-ERR Error workflow** | |
| <img src="docs/screenshots/wf13.png" alt="WF13"> | <img src="docs/screenshots/wf-err.png" alt="WF-ERR"> | |

## Architecture

```
            dashboard.html (admin app)
                    │  POST {action, table, id, payload, key}
                    ▼
 Telegram #1 ──► WF9 Manager agent        WF13 App API ──► Airtable (Invoices, Leads, Products, Tasks)
 Telegram #2 ──► WF5 Customer service RAG ──► Qdrant (faq, nativ_catalog)  ◄── WF6 FAQ, WF7 Products
 Gmail      ◄──► WF4a cold email / WF4b replies (Sales agent)
 Airtable new invoice ─► WF1 validate + VAT ─► queue ─► WF8 numbered PDF invoice ─► Google Drive
 Airtable new lead    ─► WF3 validate + de-duplicate ─► WF4a
 Any crash ─► WF-ERR error workflow ─► Telegram alert + Airtable task
```

## Workflows (`workflows/`)

| File | Trigger | What it does | Error handling |
|---|---|---|---|
| WF1 - Validate invoice | Airtable: new row in Invoices | Checks Amount > 0 and CustomerId, computes VAT 18% and Total, sets `Validated` (enters the queue) | Invalid row → `Status=Error` + `ErrorNote` |
| WF3 - Lead intake and dedupe | Airtable: new row in Leads | Loops leads one by one, validates the email, finds the same email in another row (case-insensitive) | `Invalid` / `Duplicate` / `New` |
| WF4a - Sales cold email | Every 3 hours | Takes ONE `New` lead, Sales agent writes a Hebrew email with up to 2 in-stock catalog products, Gmail sends it in the branded RTL HTML template (`templates/sales-email.html`), lead → `Contacted` | Gmail retries 3×, then `Status=Error` + `ErrorNote` |
| WF4b - Sales check replies | Every 30 minutes | Looks for replies from `Contacted` leads, agent classifies `Interested` / `Not Interested` / `Question` and answers politely in the same branded template | Gmail retries 3× |
| WF5 - Customer service bot | Telegram #2 | Bilingual button menu (Hebrew/English inline keyboard: invoices, order status, returns, faults, shipping, products, talk to a person); RAG agent over Qdrant (`faq` = Nativ Health FAQ, `nativ_catalog` = products), memory per chat, answers in the customer's language | Handoff to a human (explicit request such as "נציג" / "talk to a human", or the agent's `[HANDOFF]`) → Airtable task + owner alert; agent failure → polite fallback |
| WF6 - Policies to vector store | Manual | Downloads the Google Doc *Nativ Health FAQ* (Drive: `Nativ Health / Knowledge Base`, an RTL copy of `docs/nativ-health-faq.md`) as Markdown and loads it into Qdrant collection `faq` | |
| WF7 - Products to vector store | Manual | Loads every Airtable product into Qdrant collection `nativ_catalog` | |
| WF8 - Issue invoice to Drive | Every 5 minutes | Takes ONE `Validated` invoice without a number (queue, oldest first, so numbers are chronological and never collide), gives it the next running number, renders the branded Hebrew RTL template, converts it to PDF (temporary Google Doc → Drive export), uploads `invoice-N.pdf` to the Drive folder `Nativ Health / Invoices`, saves the link, `Status=Issued` | Google Doc, PDF export and Drive upload retry 3×, then `Status=Error` + `ErrorNote` |
| WF9 - Manager bot | Telegram #1 | Owner-only. A Code node computes the same numbers as the admin app from all invoices (revenue = Issued + Paid, ≈ ₪ at indicative FX plus totals per currency, this and last month, awaiting payment, queue, errors); the agent phrases them in the language of the question | Non-owner chat → "no access" |
| WF13 - App API | Webhook `POST /webhook/erp` | Backend of the admin app: `list`, `create`, `update`, `chat` | Bad key → 401, write with the read-only demo key → 403, bad table → 400, unknown action → 400, Airtable/agent failure → 500 JSON |
| WF-ERR - Error handler | Error Trigger | Error workflow of every other workflow: Telegram alert to the owner + task in Airtable | Telegram failure doesn't stop the task |

All workflows are published (active) except WF6 and WF7. Those two are manual, one-time loaders that fill Qdrant: they have a manual trigger and no schedule, so there is nothing to publish. Run each once after setup.

## The three agents

1. **Manager agent** (WF9, Telegram #1): answers the owner about revenue, unpaid invoices and status counts from pre-computed numbers, so it can't invent figures.
2. **Customer service agent** (WF5, Telegram #2): greets with a Hebrew/English button menu (button presses become normal questions, so they use the same RAG and handoff path); RAG over the Nativ Health FAQ and the product catalog, with clear handoff rules (over ₪5,000, safety issues, legal threats, asked twice, no sure answer).
3. **Sales agent** (WF4a/WF4b, Gmail): writes the first email to new leads and classifies their replies.

## Airtable

Base `AI-ERP`, field names exactly as in the brief, plus `ErrorNote` on Invoices and Leads.

| Table | Fields |
|---|---|
| Invoices | InvoiceNumber, CustomerId, Amount, VatAmount, Total, Status (`Validated` → `Issued` / `Error`), PdfUrl, Created, ErrorNote |
| Leads | Name, Email, Company, Status (`New`, `Demo`, `Invalid`, `Duplicate`, `Contacted`, `Interested`, `Not Interested`, `Question`, `Error`), Created, ErrorNote |
| Products | Name, Category, Price (₪ incl. VAT), Description, InStock |
| Tasks | Title, Status (`Open`) |
| **TaxRules** (extension) | RuleName, Jurisdiction (`IL`, `CA-ON`, `US-TX`, `DE`, `KE`), TaxClass (`standard`, `hearing_aid`, `glucose_meter`, `test_strips`, `bp_monitor`), Rate (percent), ValidFrom, ValidTo, Label (printed on the invoice), Treatment (`standard`, `reduced`, `zero_rated`, `exempt`, `exempt_with_approval`), Active, Notes. Seed: [`data/TaxRules.csv`](data/TaxRules.csv) |

Extension fields are additive only (no brief field was renamed): Invoices `Market`, `TaxClass`, `TaxLabel`; Products `TaxClass`. An invoice without a Market is treated as Israel, so the course flow (₪1,000 → ₪180 VAT) is unchanged.

### Tax engine (WF1)

`Get tax rules` → `Apply tax rule` picks, for each new invoice, the active rule with the invoice's **Market + TaxClass + date** (newest `ValidFrom` wins, so Israel's 17% → 18% change on 01/01/2025 is just two rows). No rule for that product type → the market's `standard` rule. No rule at all → Israel falls back to 18%, any other market **fails closed** (`Status=Error`, `ErrorNote`). WF8 prints the rule's label and the market's currency on the PDF.

## Admin app (`dashboard.html`)

A single HTML file, no build step, hosted on GitHub Pages: **https://automationsstudent-pixel.github.io/nativ-health-ai-erp/** (`index.html` redirects to `dashboard.html`). It is already pointed at the live WF13 webhook; open *הגדרות חיבור* and enter a key. The key is kept only in that browser's localStorage, never in the page or the repo. It never holds the Airtable token: every read and write goes through WF13.

Two keys exist, both only inside the n8n node *Key ok?*: the owner key (full access) and a **read-only demo key** for reviewers (dashboard and chat work, create/update get `403 READ_ONLY`). The demo key is sent with the submission email, not published here.

![Admin app overview (Hebrew, live data)](docs/screenshots/app-overview-he.png)

What's in it:
- **Hebrew / English toggle** that flips the whole layout (RTL/LTR), dates and number formats, and is sent to the AI agent as `locale`.
- **Overview**: revenue this month (≈ ₪ across currencies), invoices issued (with queue and error counts), leads, open tasks, revenue by month and by market, leads by status, today's tasks, recent invoices, and a map of the 11 automations.
- **Tables** for invoices, leads, products and tasks with search, status filters, create forms (the writes trigger the n8n flows) and Drive PDF links. The new-invoice form previews the tax rule WF1 will apply.
- **Tax engine**: a market × product-type matrix (click a cell to edit or override a rule), the full rule list with validity dates, and the *one product, five tax answers* calculator with an as-of date.
- **AI assistant** (WF13 agent) that can also answer tax questions from the TaxRules table.
- **Demo data mode**: without a key the app shows clearly labelled sample data, so it can be explored before connecting.
- **Demo invoice history**: 20 invoices dated July–November (numbers `0901`–`0920`, customer ids `DEMO-…`, field `InvoiceDate`) so the monthly and per-market charts show a realistic trend across all five markets. They have no PDF and sort below the real numbers, so WF8 keeps numbering from 1005.
- **Read-only demo key**: emails are masked in list and chat responses (`s•••@gmail.com`); the assistant counts invoices from a computed summary, so its numbers match the dashboard (Issued / Error / Validated, no "open" status).
- **Customer channels** (in *Connection settings*): the live channels and agents (Telegram service bot with its button menu, sales email agent, manager bot, in-app assistant) and WhatsApp Business marked as planned for the next version.

![Tax engine: one product, five tax answers (English)](docs/screenshots/app-tax-engine-en.png)
![Tax engine (Hebrew)](docs/screenshots/app-tax-engine-he.png)
![Customer channels in the settings (English)](docs/screenshots/app-channels-en.png)

To run your own copy, open `dashboard.html` locally or on any static host and change the webhook URL in the same dialog.

API contract: request `{ action, table?, id?, payload?, locale?, key }`, response `{ ok, data?, error?: { code, message } }`. Chat replies come back in `data.reply`.

## Folders

- `workflows/` n8n exports (import with *Workflow → Import from File*)
- `templates/invoice.html` branded Hebrew RTL invoice template used by WF8 (`{{NUMBER}}`, `{{DATE}}`, `{{CUSTOMER}}`, `{{AMOUNT}}`, `{{VAT}}`, `{{TOTAL}}` are filled by the workflow; preview: `docs/screenshots/invoice-preview.png`)
- `templates/sales-email.html` branded Hebrew RTL email template used by WF4a/WF4b (`{{BODY}}` is filled by the workflow)
- `data/Products.csv` the 8 demo home-health products (import into the Products table)
- `docs/nativ-health-faq.md` RAG source: the Nativ Health FAQ. WF6 reads its RTL Google Doc copy from Drive (to reproduce: import it into Google Docs and set the Doc id in WF6 *Download FAQ*)
- `data/TaxRules.csv` seed rows of the Airtable TaxRules table (13 rules, 5 markets) that WF1 applies
- `dashboard.html` admin app, `index.html` GitHub Pages entry (redirects to the app)

## Google Drive layout

Everything the automations write lives in the project account's Drive under one folder:

- `Nativ Health/Invoices/` invoice PDFs from WF8 (`invoice-1001.pdf`, …)
- `Nativ Health/Knowledge Base/` *Nativ Health FAQ* (Google Doc, right-to-left), the source WF6 loads into Qdrant

## Setup

1. Create the Airtable base with the four tables above and a Personal Access Token (`data.records:read`, `data.records:write`, `schema.bases:read`).
2. In n8n create credentials: Airtable PAT, Google Gemini (API key from [Google AI Studio](https://aistudio.google.com/apikey), the free tier is enough), Qdrant, Telegram (two bots), Gmail OAuth2, Google Drive OAuth2.
3. Import the JSON files, pick your base and credentials in each red node.
4. Replace the placeholders: `123456789` = owner's Telegram chat id (WF-ERR, WF5, WF9), `CHANGE_ME_KEY` = your app key and `CHANGE_ME_DEMO_KEY` = a read-only key for reviewers (WF13). In WF8 *Upload to Drive* pick your own invoices folder.
5. In every workflow set *Settings → Error Workflow* to **WF-ERR - Error handler**, and publish WF-ERR itself. On this n8n Cloud version the error workflow did not fire until it was published.
6. Run WF7 and WF6 once each to fill Qdrant (a second run appends duplicate chunks, so delete the collection in the Qdrant dashboard before re-running; n8n creates the collections with the Gemini embedding size; if you switch embedding models, delete the `faq` and `nativ_catalog` collections first), then activate WF1, WF3, WF5, WF8, WF9, WF13 (and WF4a/WF4b when you're ready to send real emails). Before turning on WF4a, make sure every lead with `Status=New` is a real address you mean to email: the demo leads here use `example.com` and were moved to `Status=Demo`.

Never commit real chat ids, keys or tokens: export, then put the placeholders back.

## Tech

n8n Cloud · Airtable · Qdrant Cloud · Google Gemini (gemini-3.1-flash-lite chat, gemini-embedding-001 embeddings, free tier) · Telegram · Gmail · Google Drive
