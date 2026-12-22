# AI Customer Ticket Triage Agent (Human-in-the-Loop)

![n8n Workflow](workflow.png)

## 1. Executive Summary & Business Problem
Support teams face high ticket volumes where fully autonomous AI bots risk sending inaccurate or off-policy replies to frustrated customers.

This **n8n** workflow automates ticket classification and response drafting using **Google Gemini**, while enforcing a **Human-in-the-Loop (HITL)** email approval gate so no external message is sent without manager sign-off.

## 2. Process Architecture
```mermaid
flowchart LR
    A[Support Ticket Form] --> B[Gemini AI Triage & Draft]
    B --> C[Manager Email Approval Gate]
    C -->|Approved| D[Auto-Send Reply to Customer]
    C -->|Disapproved| E[Escalate to Human Agent]
