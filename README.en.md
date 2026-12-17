<p align="center"><a href="README.md">Português</a> · <b>English</b></p>

# Benefits Assistant

<img src="https://img.shields.io/badge/type-case_study-a371f7?style=flat-square&labelColor=0d1117" alt="type: case study">

> [!NOTE]
> This repository is a case study. The code belongs to the organization where it was built; here you'll find scope, architecture and lessons learned, using fictitious data.

## The problem

Recurring questions about benefits (health plan, meal voucher, fitness benefit) reached the payroll team one by one, taking time away from the people who should be handling exceptions.

## The solution

- WhatsApp bot orchestrated in n8n, with an AI agent (Claude) that answers from an FAQ knowledge base
- Short conversation memory, to follow up on questions without keeping a long history
- An FAQ-only version, with no AI, for scenarios where no data may pass through a model
- Web app to browse the frequently asked questions

## How it works

```mermaid
flowchart LR
  A[WhatsApp] --> B[n8n]
  B --> C[AI agent: Claude]
  C --> D[(FAQ base)]
  C --> E[Answer]
  E --> A
  F[Web app] --> G[API]
  G --> D
```

## Results

- Recurring questions answered instantly, outside the payroll team's queue
- Standardized answers for every employee
- Two ways to run it: with AI or FAQ-only

## Privacy and LGPD

The knowledge base holds no personal data. Conversation memory is short and builds no history. The no-AI version exists for when data must not leave the company environment. Credentials live in n8n's credential store, never in the workflow.

## Screens (fictitious data)

<img src="docs/01-whatsapp.png" width="100%" alt="WhatsApp conversation with the assistant">

<sub>WhatsApp conversation with the assistant</sub>

<img src="docs/02-web.png" width="100%" alt="FAQ web app">

<sub>FAQ web app</sub>

## Stack

`n8n` · `Claude` · `WhatsApp` · `React` · `TypeScript` · `tRPC` · `Drizzle`
