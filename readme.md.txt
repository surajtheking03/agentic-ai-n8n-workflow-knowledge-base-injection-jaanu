📘 Knowledge Base Injection Jaanu (Notion)
Overview

This project demonstrates an Agentic AI Ops pattern where approved operational decisions are persisted into a Notion knowledge base using n8n automation.

The workflow captures a canonical decision payload and injects it into a structured Notion database for auditability, traceability, and institutional memory.

Workflow Architecture
Manual Trigger
   ↓
Canonical Decision Payload (Set Node)
   ↓
Notion – Create Database Page

Notion Database Schema
Field	Type
Decision Title	Title
Incident ID	Rich text
Severity	Select (high  medium  low)
Approved By	Rich text
Approved Time	Date
Origin Agent	Rich text
Linked Ticket	Rich text
Credentials & Security ⚠️

❗ DO NOT COMMIT SECRETS

This workflow uses a Notion Internal Integration Secret.

Before uploading to GitHub

Remove credentials from n8n

Use environment variables or re-create credentials locally

The exported workflow JSON does NOT include raw API keys, but credential references must be re-created on every system.

Setup Instructions

Create Notion database

Create Internal Integration

Share database with integration

Create Notion credential in n8n

Import workflow JSON

Re-attach credentials

Execute workflow

Use Cases

Ops escalation logging

Human-in-the-loop approvals

AI decision traceability

Audit & compliance logging

License

MIT — use freely, responsibly.