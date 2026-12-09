# 🧾 Telegram Receipt Expense Assistant (n8n + Gemini)

An AI agent that tracks company expenses through Telegram. Send it a photo of a receipt (or describe an expense in text), and it:

- 📸 **Extracts** the vendor, date, currency, total, tax and category from the image using Gemini vision
- 📊 **Logs** the expense as a row in Google Sheets, skipping duplicates
- 📧 **Emails the CFO** when an expense is over $500
- 💬 **Answers questions** about your spending ("How much did we spend on travel this month?")

Built with [n8n](https://n8n.io) using an **agentic design**: a single AI agent decides which tools to use instead of following hard-coded if/then branches.

---

## 🏗️ Architecture

```
Telegram Trigger → Workflow Configuration → Expense Processing Agent
                                                    │
                                            Connected to:
                                            ├── Gemini Flash (brain)
                                            ├── Conversation Memory
                                            ├── Google Sheets – Append (write)
                                            ├── Google Sheets – Read (query)
                                            ├── Gmail – CFO Alert
                                            └── Telegram – Reply
```

| Node | Role |
|---|---|
| **Telegram Trigger** | Starts the workflow when a message or photo is sent to the bot |
| **Workflow Configuration** | Stores settings (CFO email, threshold, sheet ID) in one place |
| **Expense Processing Agent** | The AI agent: reads the message and decides which tools to call |
| **Gemini Flash** | Multimodal LLM that reads receipt images and text |
| **Conversation Memory** | Remembers the last 10 messages per Telegram user |
| **Google Sheets – Append** | Writes or updates an expense row (matched on `MessageId`) |
| **Google Sheets – Read** | Reads expenses for duplicate checks and Q&A |
| **Gmail – CFO Alert** | Emails the CFO for expenses over the threshold |
| **Telegram – Reply** | Sends a confirmation or answer back to the user |

---

## 🚀 Setup

### 1. Prerequisites
- An [n8n](https://n8n.io) account (cloud or self-hosted with a public HTTPS URL)
- A Telegram bot token from [@BotFather](https://t.me/BotFather) (`/newbot`)
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com)
- A Google account for Sheets and Gmail

### 2. Create the Google Sheet
Create a spreadsheet with a tab named **`Expenses`** and these headers in row 1:

```
LoggedAt, TelegramUserId, TelegramUsername, ReceiptFileId, Vendor, ExpenseDate, Currency, Total, Tax, Category, Notes, Confidence, NeedsReview, MessageId, Over500, CFOEmailSentAt
```

### 3. Import the workflow
1. In n8n, create a new workflow
2. Click **⋯ → Import from File** and select `workflow.json`
3. Connect your credentials on each node (Telegram, Gemini, Google Sheets, Gmail)

### 4. Edit the Workflow Configuration node

| Key | Value |
|---|---|
| `cfoEmail` | Email that receives over-threshold alerts |
| `expenseThreshold` | `500` |
| `defaultCurrency` | `USD` |
| `googleSheetId` | The ID from your sheet's URL (between `/d/` and `/edit`) |
| `sheetName` | `Expenses` |

### 5. Test and publish
1. Click **Execute Workflow**, then send a receipt photo to your bot
2. Check that a row appears in the sheet and the bot replies
3. Send a receipt over $500 and confirm the CFO email arrives
4. Ask a question like *"How much have I spent so far?"*
5. Click **Publish** to run it 24/7

---

## 🧪 Sample receipts
The `samples/` folder contains made-up receipts for testing:

| File | Total | Expected result |
|---|---|---|
| `test_receipt.png` | $56.18 | Logged, no CFO email |
| `test_receipt_over500.png` | $810.65 | Logged + CFO email |
| `test_receipt_900.png` | $900.00 | Logged + CFO email |

---

## ⚠️ Notes
- **Model:** the original build used `gemini-2.5-flash`, which Google shut down in October 2026. This version uses `gemini-3.5-flash`.
- **Duplicates:** the Append tool matches on `MessageId`, so the same Telegram message is never logged twice.
- **Review flag:** `NeedsReview` is set to `TRUE` when the AI's confidence is below 0.8.
- **Credentials are not included** in `workflow.json`. You must connect your own.

---

## 🧠 Concepts demonstrated
- **Multimodal AI**: extracting data from images with a vision model
- **Structured data extraction**: turning unstructured receipts into clean fields
- **Agentic design**: the AI chooses its tools instead of following hard-coded branching
- **Workflow Configuration pattern**: all settings stored in one node
- **AI-first build process**: plan → spec → generate → configure → test
