
# AI Inbox Manager – System Architecture

## 1. Overview

AI Inbox Manager is an AI-powered Gmail automation workflow built with n8n and OpenAI.

It automatically processes incoming emails, classifies them into five categories, applies Gmail labels, and generates suggested replies for human review.

## 2. Architecture Flow

```mermaid
flowchart TD
    A[Gmail Trigger] --> B[Retrieve Email]
    B --> C[Check Duplicate]
    C --> D[OpenAI Classification]
    D --> E[Category Decision]
    E --> F[Apply Gmail Label]
    F --> G{Reply Required?}
    G -->|Yes| H[Generate AI Draft]
    H --> I[Save Gmail Draft]
    G -->|No| J[Finish]
    I --> K[Human Review]
```

## 3. Email Classification

Incoming emails are classified into five categories:

- **Sales** – Customer inquiries and sales opportunities.
- **Support** – Customer assistance requests.
- **Invoices** – Billing and payment-related messages.
- **Urgent** – Time-sensitive communications.
- **Spam** – Unwanted or suspicious messages.

## 4. AI Draft Generation

For applicable categories, OpenAI generates suggested email replies.

The workflow saves these replies as Gmail drafts.

**No emails are sent automatically.** Every generated reply requires human review and approval.

## 5. Duplicate Protection

The workflow checks previously processed email records to prevent duplicate processing.

Processed email information is stored using an n8n Data Table.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Gmail API | Email processing and labeling |
| OpenAI API | Email classification and draft generation |
| n8n Data Tables | Duplicate protection |

## 7. Security & Privacy

- Users connect their own Gmail account.
- Users provide their own OpenAI API credentials.
- API credentials are configured inside their own n8n instance.
- AI-generated replies are never sent automatically.
- Users remain in control of outgoing emails.

## 8. Commercial Product

The complete workflow, installation instructions, user manual, setup checklist, and customer license are available through the official product page.

[Get AI Inbox Manager on Gumroad](https://procapristian.gumroad.com/l/ai-inbox-manager)

---

**AI Inbox Manager – Product 001**  
Developed by Cristian – DevSecOps
