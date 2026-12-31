# AI-Powered Lead Management CRM

An automated lead management system built with n8n, Google Sheets, Gmail, and AI.

## Overview

This project automates the process of collecting customer inquiries, validating information, detecting duplicate customers, and classifying incoming messages using AI.

## Features

- Automated lead collection through forms.
- Email and phone validation.
- Duplicate detection using customer email.
- Existing customer record updates.
- AI classification into Sales, Support, and Other.
- Conditional routing using Switch nodes.
- Automated Gmail notifications.
- Separate workflow for error handling.

## Technology Stack

- n8n — Workflow automation.
- Google Sheets — Lead storage.
- Gmail — Email notifications.
- AI model — Customer inquiry classification.

## Workflow Architecture

Form Trigger → Validation → Duplicate Detection → Google Sheets → AI Classification → Switch Routing → Gmail Notifications.

## Project Goals

- Reduce manual lead processing.
- Organize incoming customer inquiries.
- Automate basic customer support routing.
- Demonstrate practical AI automation.

## Testing

This is a personal demonstration project.

Test cases include:
- New customer submission.
- Existing customer submission.
- Invalid email or phone number.
- Sales inquiry.
- Support inquiry.
- Other inquiry.
- Workflow failure handling.

## Setup

1. Import the workflow JSON into n8n.
2. Connect your Google Sheets account.
3. Connect your Gmail account.
4. Configure your AI model credentials.
5. Set up the required spreadsheet columns.
6. Configure the error workflow.
7. Test using sample customer submissions.

## Project Status

Portfolio demonstration — not yet deployed for a real business.

## Author

Built as a personal project to develop practical n8n and AI automation skills.
