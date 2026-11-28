![AI Inbox Manager](ai-inbox-manager-banner-1280x720.jpg)

# AI Inbox Manager – Product 001

**AI-powered Gmail email classification and draft reply automation built with n8n and OpenAI.**

AI Inbox Manager is an automation workflow designed to organize incoming Gmail messages, classify them into five categories, and generate suggested email replies as drafts.

## Key Features

- **AI Email Classification:** Categorizes incoming emails into five categories.
- **Sales:** Identifies sales inquiries and potential customers.
- **Support:** Identifies customer support requests.
- **Invoices:** Identifies billing and invoice-related messages.
- **Urgent:** Highlights time-sensitive messages.
- **Spam:** Identifies unwanted or suspicious messages.
- **AI Draft Replies:** Generates suggested replies for Sales, Support, Invoices, and Urgent emails.
- **Duplicate Protection:** Prevents the same email from being processed repeatedly.
- **Human Review:** Replies are saved as Gmail drafts. Nothing is sent automatically.

## Technology Stack

- n8n – Workflow automation
- Gmail – Email integration
- OpenAI API – AI-powered classification and reply generation

## Workflow Overview

1. Gmail Trigger detects incoming messages.
2. The workflow retrieves the email content.
3. A deduplication check prevents repeated processing.
4. OpenAI classifies the email.
5. Gmail applies the corresponding label.
6. AI generates a suggested reply when applicable.
7. The reply is saved as a draft for human review.

## Testing

The workflow was tested using representative emails for all five categories:

- Sales
- Support
- Invoices
- Urgent
- Spam

All five category tests completed successfully.

## Product Package

The commercial package includes:

- n8n workflow JSON
- Installation Guide
- User Manual
- Setup Checklist
- Standard Customer License

## Requirements

Customers provide their own:

- n8n account
- Gmail account and OAuth2 credentials
- OpenAI API key

OpenAI API usage and n8n subscription costs are separate from the product purchase.

## Important

This workflow does not automatically send email replies. All generated replies remain drafts until reviewed and manually sent by the user.

## Product

AI Inbox Manager is available as a commercial product on Gumroad.

**License:** Commercial product. See the included license terms.
