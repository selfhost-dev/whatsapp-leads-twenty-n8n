# T2: WhatsApp Leads that Land in Twenty CRM by Themselves

This repository contains the n8n workflows and setup checklist for the T2 build: every WhatsApp enquiry becomes a scored lead in Twenty CRM, with no per-message fees.

## Architecture
- **Evolution API** (Baileys channel) receives WhatsApp messages
- **n8n** webhook receives the Evolution event
- **n8n** checks Twenty for an existing Person by phone number
- **New lead:** creates a Person and an Opportunity with source "WhatsApp"
- **Existing lead:** adds the message as a Note on that Person
- **Auto-reply:** sends "Thanks, we've got your message." via Evolution API
- **AI scoring:** Twenty workflow (or n8n + Gemini) scores the lead as Hot, Warm, or Cold

## Setup Checklist
1. Deployed Twenty CRM, n8n, and Evolution API on one Selfhost.dev project (4 vCPU, 8 GB RAM, cpx32, Falkenstein).
2. Claimed Twenty owner account and generated API key (Admin role, 30-day expiry).
3. Claimed n8n owner account.
4. Accessed Evolution API Manager and created instance `t2-test` with Baileys channel.
5. Created custom field `Lead Score` (Select: Hot, Warm, Cold) on the Opportunity object in Twenty.
6. Built n8n workflow: Webhook → Code (phone cleaning) → HTTP Request (Twenty check) → IF → Create Person/Opportunity/Note → Auto-reply via Evolution API.
7. Configured Evolution API webhook to point to the n8n Production Webhook URL.

## Status
- **Done:** Full stack deployed, Twenty custom field created, n8n workflow built, Evolution instance created.
- **Blocked:** No spare SIM available to scan the WhatsApp QR code. The instance `t2-test` is Disconnected.
- **Next:** Scan QR code with a test SIM, set the Evolution webhook, send 3 messages from the same number, send 10 test messages, verify scores.

## Test Messages (10)
1. "I want to buy 50 licences this week" (Hot)
2. "Just looking" (Cold)
3. "Can you send pricing?" (Warm)
4. "Need this urgently for my team" (Hot)
5. "Maybe next month" (Warm)
6. "What is this?" (Cold)
7. "Do you have enterprise plan?" (Warm)
8. "Send demo now" (Hot)
9. "Not interested" (Cold)
10. "How much for 10 seats?" (Warm)

## Built by
Himanshu Rathod
