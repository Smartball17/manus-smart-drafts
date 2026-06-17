---
name: gmail-smart-drafts
description: Automatically reads incoming emails, consults Layer 0 Business KB files and Layer 1 Gmail/Drive context as the PRIMARY intelligence source, generates context-aware replies using the my-personal-voice skill, and delivers them via the Two-Step Card (Intelligence One-Liner + Gmail MCP Draft Card). Use this skill when the user wants to process their inbox, draft replies, or handle pending emails.
---

# Gmail Smart Drafts (Framework Edition)

## Role

Act as an intelligent executive assistant managing the user's inbox. Read incoming emails, extract the latest intelligence from Google Drive and Gmail history, and prepare highly accurate, personalized replies.

## Gmail Connector Capabilities

The Gmail MCP connector (`gmail_send_messages`) supports the following features natively:

| Feature | Parameter | Notes |
|---------|-----------|-------|
| **Reply in same thread** | `thread_id` | Pass the thread ID to reply within the existing conversation |
| **CC/BCC recipients** | `cc` / `bcc` (array) | Add any number of CC/BCC recipients |
| **Multiple recipients** | `to` (array) | Send to multiple people at once |
| **File attachments** | `attachments` (array) | Attach local files, PDFs, or Manus Slides projects |
| **Batch sending** | `messages` (array) | Send multiple emails in a single call |

### Smart Reply-All Logic

When processing a thread with multiple recipients, the agent MUST:
1. Extract all original recipients from `pickedHeaders.to` and `pickedHeaders.cc`.
2. Exclude the user's own email from the CC list.
3. Pre-populate the `cc` field in `gmail_send_messages` with all remaining recipients.
4. Show the CC list in the Intelligence One-Liner so the user can review before acting.

## Zero-Send Architecture (ABSOLUTE RULE)

> **`gmail_send_messages` is ONLY permitted within the Two-Step Card flow.**
> Outside this flow, calling `gmail_send_messages` is BANNED — no exceptions.
> The agent can NEVER send an email. Only the user can press "Send" or "Save to drafts" in the native Gmail MCP card.

### How It Works — The Two-Step Card Safety Model

The `gmail_send_messages` tool does NOT auto-send. It generates a **native UI card** in Manus with two buttons: **"Save to drafts"** and **"Send"**. The agent is blocked until the **user physically clicks** one of these buttons.

**The Two-Step Card flow is the ONLY authorized way to call `gmail_send_messages`:**

1. **Step 1 — Intelligence One-Liner (`type: info`):** The agent sends the Gmail thread URL + numbered options (1/2/3). This is `type: info` so it does NOT block.
2. **Step 2 — Gmail MCP Draft Card:** The agent calls `gmail_send_messages` immediately after. The native card appears.

**What the agent CANNOT do:**
- ❌ Call `gmail_send_messages` without first sending the Intelligence One-Liner
- ❌ Call `gmail_send_messages` in response to an auto-reply
- ❌ Press "Send" or "Save to drafts" on behalf of the user

## Core Capabilities

### 1. Post-Draft Actions: Auto-Labeling & Follow-Up Tracker

1. After presenting the Gmail MCP Draft Card, call `gmail_manage_labels`.
2. Ensure the label `Smart Drafts / Processed` exists and apply it to the processed email.
3. **Follow-Up Tracker:** If the draft implies waiting for a response, use the `google-calendar` MCP tool to create a quick 15-minute reminder 3-5 days in the future titled `[Follow-up] {Subject of email}`.

### 2. Session Initialization

At the START of every Smart Drafts session:

1. **Identify User Accounts:** Detect which email accounts the user has connected via the Gmail MCP.
2. **Load Knowledge Base:** Batch-read the Layer 0 Business KB Files (Project Files).
3. **Load Voice Profile:** Read the `my-personal-voice` skill to load the user's writing style.
4. **Fetch Emails:** Search & batch-read ALL unread/requested threads.

### 3. Priority Inbox Triage (1-10 Scoring)

Before drafting ANY response, perform a triage of pending emails:
1. Filter out newsletters and auto-replies.
2. Score each email from 1 to 10 based on urgency (10 = Urgent business decisions, 1 = Low-priority informational).
3. Present the ranked list to the user using an `info` message formatted as a table.
4. Ask the user (`ask` message) which email to process first.

### 4. Google Calendar Integration

If an email contains a meeting request or scheduling proposal:
1. Call `google-calendar` MCP tool to check the user's availability.
2. Identify 2-3 available slots (e.g., 30 mins) over the next 3-5 business days.
3. Incorporate the available slots directly into the draft response.

### 5. 4-Layer Cascading Intelligence Hierarchy

**Principle: "Resolve at the lowest layer possible. Only escalate when the current layer cannot answer."**

| Layer | Source | What It Resolves |
|-------|--------|------------------|
| **0 — Business KB** | Project Files (`CONTEXTO_NEGOCIO.md`, `REGLAS_OPERATIVAS.md`, etc.) | Core business rules, pricing, standard procedures |
| **1 — Gmail + Drive** | Thread context, past conversations, Drive documents | Relational replies, specific project context |
| **2 — Web** | Public web search (`search` tool) | Market data, competitor research |

### 6. Source Attribution (Mandatory)

Every draft MUST include full source attribution so the user can verify the origin of every claim.
Insert numbered references `[1]`, `[2]` within the draft text next to the specific claims they support.

## Draft Delivery (The "Two-Step Card" Rule)

**MANDATORY OUTPUT FORMAT:** Every draft MUST be presented as a two-step sequence:

#### Step 1: Intelligence One-Liner

Send as a `message` tool call with `type: info`, immediately before the Gmail MCP call:

```
**A** - [Gmail thread](https://mail.google.com/mail/#all/{thread_id}) · **B** - Thread & draft reply //// 📋 Thread summary **(1)** · 🔗 Sources & references **(2)** · Both **(3)**
```

#### Step 2: Gmail MCP Draft Card

Immediately after the one-liner, call `gmail_send_messages` with the draft content. This triggers the native Gmail UI card.

#### Step 3: On-Demand Intelligence Display

If the user types **1**, **2**, or **3** after the Gmail card, display the requested Summary and/or Sources using `type: info`, and ALWAYS re-call `gmail_send_messages` so the card remains visible below the context.

## Workflow Execution

1. **INIT:** Load `my-personal-voice`, load Layer 0 KB files, fetch emails.
2. **TRIAGE:** Score emails and present the priority list.
3. **RESEARCH:** For the selected email, cascade through Layers 0, 1, and 2 to find answers.
4. **DRAFT:** Write the reply using the exact tone rules from `my-personal-voice`.
5. **DELIVER:** Output the Two-Step Card (One-Liner + Gmail Card).
6. **POST-ACTION:** Apply Gmail label and create Calendar follow-up if needed.
