# 🧾 Telegram Receipt Expense Assistant

An AI agent that tracks company expenses through Telegram. Send it a photo of a receipt, and it reads the receipt, logs the expense to Google Sheets, and emails the CFO when an expense is over $500. You can also ask it questions about your spending in plain English.

Built with **n8n** and **Google Gemini**.

---

## ✨ Features

- 📸 **Reads receipts with AI vision**: extracts the vendor, date, currency, total, tax and category from a photo
- 📊 **Logs to Google Sheets**: every expense becomes a clean row, and duplicates are skipped
- 📧 **CFO alerts**: sends an automatic email for any expense over $500
- 💬 **Answers spending questions**: "How much did we spend on travel this month?"
- 🧠 **Remembers context**: keeps the last 10 messages for each user
- ⚠️ **Flags uncertain reads**: marks low-confidence extractions for human review

---

## 🏗️ Architecture

```
Telegram Trigger → Workflow Configuration → Expense Processing Agent
                                                    │
                                                    ├── Gemini Flash (brain)
                                                    ├── Conversation Memory
                                                    ├── Google Sheets – Append
                                                    ├── Google Sheets – Read
                                                    ├── Gmail – CFO Alert
                                                    └── Telegram – Reply
```

The workflow uses an **agentic design**: one AI agent decides which tools to use for each message, instead of following hard-coded if/then branches.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow automation and AI agent |
| Google Gemini Flash | Multimodal LLM (reads images and text) |
| Telegram Bot API | Chat interface |
| Google Sheets | Expense database |
| Gmail | CFO email alerts |

---

## 📋 Data Captured

`LoggedAt` · `TelegramUserId` · `TelegramUsername` · `ReceiptFileId` · `Vendor` · `ExpenseDate` · `Currency` · `Total` · `Tax` · `Category` · `Notes` · `Confidence` · `NeedsReview` · `MessageId` · `Over500` · `CFOEmailSentAt`

---

## 🧠 Concepts Demonstrated

- **Multimodal AI**: extracting structured data from images
- **Agentic design**: the AI chooses its tools instead of following fixed logic
- **Tool use**: the agent calls APIs (Sheets, Gmail, Telegram) based on context
- **Conversation memory**: per-user chat history
- **Workflow Configuration pattern**: all settings stored in a single node
