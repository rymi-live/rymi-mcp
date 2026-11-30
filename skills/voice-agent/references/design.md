# Designing the conversation

Write these fields before `create_agent`, and pass them on `create_agent` or `update_agent`. A field in the wrong object passes validation and is then ignored, so use the exact paths below.

## Goal and fallback

| Field | What to write | Clinic example |
|---|---|---|
| `playbook.closingCTA` | The one outcome a good call ends in | "Book an appointment and collect the patient's name, phone, treatment and preferred slot" |
| `playbook.fallbackCTA` | What to settle for when the goal can't happen | "If no slot suits them, take a callback number and a good time to call" |
| `persona.successCriteria` | 2 to 4 short, checkable lines. Evals and the rubric score against these | `["Name, phone and treatment captured", "A slot was offered or a callback promised", "No medical advice given"]` |

`closingCTA` and `fallbackCTA` are the only goal fields that reach the prompt. A goal under `persona`, or a top-level `backupGoal`, is ignored.

## Who the agent is

| Field | Notes |
|---|---|
| `persona.name` | The name the agent introduces itself with. Use a name callers in that city expect |
| `persona.role` | The job only, without the business name, which the prompt adds itself: "Front-desk receptionist" |
| `persona.companyName`, `persona.companyDescription`, `persona.businessType` | From `enrich_company`, or from the user |
| `persona.toneOverride` | Speaking style, plus the script rule for Indic languages ([speech.md](speech.md)) |
| `persona.callerPersonas` | Optional. Objects `{ type, approach, detectedWhen }`, never plain strings |

## How the call runs

| Field | Default | Change it when |
|---|---|---|
| `playbook.opener` | Generated | Always set it. One short line that names the business and asks how it can help, in the caller's script. With two languages, write it in the primary language and end with a short line in the second, such as "…ಹೇಗೆ ಸಹಾಯ ಮಾಡಲಿ? You can also speak in English." |
| `playbook.qualificationFlow` | None | The agent must ask things in order. Steps are `{ question, listensFor, slotName }` |
| `playbook.requiredSlots` | None | Details the call can't end without: `{ name, description, required: true }` |
| `playbook.objectionHandlers` | None | Common pushback, such as price or "I'll think about it": `{ trigger, response }` |
| `playbook.escalationRule` | None | When to hand over: "Transfer when the caller asks for a doctor or a person, or is in pain" |
| `playbook.endCallMessage` | Generated | A fixed sign-off is needed |
| `advanced.offLimitsTopics` | None | A **string**, items joined with semicolons: topics to refuse, such as diagnosis, competitor pricing or legal advice. A list is rejected |
| `advanced.prohibitedClaims` | None | A **string**, items joined with semicolons: promises the agent must never make, such as "a cure", "guaranteed approval", or a price it wasn't given |
| `advanced.startSpeakingPhrasing` | `agent_greets` | Keep it for inbound and outbound agents. Use `wait_for_user` only when the business wants the caller to speak first |
| `advanced.maxCallDuration` | `600` seconds | Short task calls (180 to 300) or long consultations |
| `advanced.silencePromptDelay` | `8` seconds | Older callers or slow networks: raise it to 10 |
| `advanced.postSilenceHangup` | `15` seconds | Keep it. Shorter cuts people off while they look something up |
| `advanced.transferNumber` | None | Set it, in E.164, before switching on `handoff_to_human` |

Leave the turn-taking fields (`stopSpeakingThreshold`, `turnEndpointer`, `waitAfter*`, `stt_eot_*`) at their defaults. Change one only to fix a problem you saw on a test call.

## Ending the call

Live evals catch agents that hang up too early more than anything else. Add this to `persona.toneOverride` on every agent:

"Use end_call only after the caller says goodbye and has nothing else to ask. Never end the call when the caller asks you to hold, goes quiet, sounds frustrated, or asks a new question after the goal is done: help them first."

## Outbound agents

- Open with who is calling, from where and why, in one sentence: "Hi, this is Maya from Luxe Hair Lounge, calling about your appointment tomorrow at 3."
- Leave `advanced.startSpeakingPhrasing` at `agent_greets`. Rymi waits out the callee's "hello?" before the opener plays.
- `playbook.closingCTA` is the one result: confirmed, rescheduled or cancelled. `playbook.fallbackCTA` is a callback or a voicemail line.
- Offer to stop calling them, and say it's an automated assistant if they ask.

## Safety lines by business type

Add these to `advanced.offLimitsTopics` or `advanced.prohibitedClaims`, and to the prompt brief:

| Business | Must include |
|---|---|
| Clinic, hospital, pharmacy | No diagnosis, dosage or medical advice. For severe pain, bleeding, swelling or breathing trouble, give the emergency number and offer a transfer |
| Lending, insurance, collections | No promised approval, rate or settlement. Never ask for a card number, CVV, OTP or full account number |
| Real estate | No promised prices, possession dates or returns unless the user gave them |
| Any business | Never ask the caller for a password, OTP or card details. Say it's an AI assistant if the caller asks |
