# AI Invoice Automation System using n8n

An automated invoice processing workflow built with n8n, Google Gemini AI, Google Drive, and Google Sheets.

## Features
- Automatic invoice detection
- PDF invoice extraction
- AI-based invoice parsing
- Vendor information extraction
- Amount and due-date extraction
- Google Sheets database storage
- Internal billing email generation
- Automated notifications

## Tech Stack
- n8n
- Google Gemini API
- Google Drive API
- Google Sheets API
- Gmail API
- JavaScript
- Docker

## Workflow Architecture
1. Google Drive Trigger detects uploaded invoice
2. PDF is downloaded automatically
3. Invoice text is extracted
4. Gemini AI extracts structured information
5. Data is cleaned using JavaScript
6. Invoice data stored in Google Sheets
7. Billing email generated automatically
8. Gmail sends notification email

## Main Nodes Used
- Google Drive Trigger
- Download File
- Extract From File
- Gemini AI HTTP Request
- Set Node
- Code Node
- Google Sheets
- Gmail

## Extracted Information
- Invoice number
- Vendor name
- Total amount
- Due date
- Invoice date
- Payment status

## Use Cases
- Freelance invoice management
- Business accounting automation
- Accounts payable automation
- Financial workflow automation

## Screenshots
Add screenshots here.

## Setup Instructions
1. Import workflow into n8n
2. Configure Google Drive credentials
3. Configure Gemini API key
4. Configure Google Sheets
5. Configure Gmail API
6. Upload invoices to Drive folder

## Future Improvements
- OCR support
- Multi-format invoice handling
- ERP integration
- Approval workflows
- Slack notifications
