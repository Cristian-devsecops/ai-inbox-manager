![AI Inbox Manager](ai-inbox-manager-banner-1280x720.jpg)

# AI Inbox Manager – Product 001

**AI-powered Gmail email classification and draft reply automation built with n8n and OpenAI.**

AI Inbox Manager is an automation workflow designed to organize incoming Gmail messages, classify them into five categories, and generate suggested email replies as drafts.

## Key Features

- **AI Email Classification:** Automatically categorizes incoming emails.
- **Sales:** Identifies sales inquiries and potential customers.
- **Support:** Identifies customer support requests.
- **Invoices:** Identifies billing and invoice-related messages.
- **Urgent:** Highlights time-sensitive messages.
- **Spam:** Identifies unwanted or suspicious messages.
- **AI Draft Replies:** Generates suggested replies for Sales, Support, Invoices, and Urgent emails.
- **Duplicate Protection:** Prevents repeated processing of the same email.
- **Human Review:** Replies are saved as Gmail drafts. Nothing is sent automatically.

## Technology Stack

- n8n – Workflow automation
- Gmail – Email integration
- OpenAI API – AI classification and reply generation

## Workflow Overview

1. Gmail Trigger detects incoming messages.
2. The workflow retrieves the email content.
3. A deduplication check prevents repeated processing.
4. OpenAI classifies the email.
5. Gmail applies the corresponding category label.
6. AI generates a suggested reply when applicable.
7. The reply is saved as a draft for human review.

## Testing & Validation

The workflow was tested with representative emails across all five categories:

- Sales
- Support
- Invoices
- Urgent
- Spam

**All five category tests completed successfully.**

## Product Package

The commercial package includes:

- n8n workflow JSON
- Installation Guide
- User Manual
- Setup Checklist
- Standard Customer License

## Requirements

- An n8n account
- A Gmail account
- An OpenAI API key with API billing enabled

Customers connect their own accounts and credentials.

## Important

AI-generated replies are suggestions and must be reviewed before sending.

The workflow does not automatically send emails. Users remain in control of all outgoing messages.

## Project

---

## Successful Execution Examples

### Sales Email – Successful Execution

![Sales Execution](screenshots/execution-sales-success.png)

### Spam Email – Successful Execution

![Spam Execution](screenshots/execution-spam-success.png)

### Complete Workflow Architecture

![Workflow Overview](screenshots/workflow-overview.png)

**AI Inbox Manager – Product 001**

Developed by Cristian – DevSecOps

[View the project on Gumroad](https://procacristian.gumroad.com/l/httpsprocacristiangumroadcomlai-inbox-manager)
