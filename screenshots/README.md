
# AI Inbox Manager – Screenshots

Visual overview of the AI Inbox Manager automation workflow.

## 1. Workflow Overview

The n8n workflow connects Gmail, OpenAI, and data storage to automate email organization.


### Workflow Screenshot

![AI Inbox Manager – Complete n8n Workflow](workflow-overview.png)


## 2. Email Classification

Incoming emails are classified into five categories:

- Sales
- Support
- Invoices
- Urgent
- Spam

## 3. AI Draft Replies

OpenAI generates suggested replies for applicable emails. All replies are saved as Gmail drafts for human review.

## 4. Duplicate Protection

The workflow uses an n8n Data Table to prevent duplicate email processing.

## 5. Human Review

No email is sent automatically. Users review and manually send every generated reply.

---

## 6. Successful Execution Examples

### Sales Email – Successful Execution

![Sales Execution](execution-sales-success.png)

### Spam Email – Successful Execution

![Spam Execution](execution-spam-success.png)

**Product:** AI Inbox Manager – Product 001  
**Technology:** n8n, Gmail API, OpenAI
