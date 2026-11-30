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
| `playbook.qualificationFlow` | **Required** | One step per detail the call needs, in the order the agent asks: `{ question, listensFor, slotName }`. Write each `question` the way the agent says it, in the caller's language and script. Each `slotName` matches a `requiredSlots` name |
| `playbook.requiredSlots` | None | Details the call can't end without: `{ name, description, required: true }` |
| `playbook.objectionHandlers` | **Required** | 3 to 5 pushbacks this business really hears, each `{ trigger, response }`, with the response in the caller's language. Start from the list below |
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

## Qualification flow and objection handlers

In builder mode (the default), always fill both. `validate_agent_publish` warns when either is empty, and the agent then improvises the order of its questions and its answers to pushback.

A clinic, in Hinglish:

```json
"qualificationFlow": [
  { "question": "आपका नाम क्या है?", "listensFor": "the patient's name", "slotName": "patient_name" },
  { "question": "क्या इसी number पर call करें? (read back the caller's number from the call context)", "listensFor": "yes, or a different 10-digit mobile", "slotName": "phone" },
  { "question": "किस treatment के लिए आना है: cleaning, filling, root canal या braces?", "listensFor": "the treatment", "slotName": "treatment" },
  { "question": "कौन सा दिन और time ठीक रहेगा?", "listensFor": "a day and time inside opening hours", "slotName": "preferred_slot" }
],
"objectionHandlers": [
  { "trigger": "price is too high, or asks for a discount", "response": "Price doctor check-up के बाद confirm करते हैं। Root canal ₹6000 से शुरू होता है। मैं appointment request ले लूँ?" },
  { "trigger": "I'll think about it, or call later", "response": "बिल्कुल। मैं आपका number ले लूँ, clinic आपको आपके time पर call कर लेगा?" },
  { "trigger": "asks if this is a robot or AI", "response": "जी, मैं clinic की AI assistant हूँ। आपकी details doctor की team तक पहुँचा दूँगी।" },
  { "trigger": "asks for details on WhatsApp or SMS", "response": "Clinic आपको confirm करते समय details भेज देगा। पहले मैं आपका number note कर लूँ?" }
]
```

Common pushback by business: price or discount, "I'll think about it", "is this a robot?", "send it on WhatsApp", timing or distance, "I already have a doctor or provider". Write responses that answer briefly and lead back to the goal, using only facts from the brief.

## Use what the agent already knows

A phone call arrives with facts: the caller's number in the call context, and for a returning caller, caller memory (their name and what they asked for last time). An agent that asks again for something it already has sounds broken: "you should know this".

Write every `qualificationFlow` question as a condition: if the agent knows it, confirm it in one line; otherwise ask.

```json
{ "question": "If caller memory has an earlier slot, say it and ask whether to keep or change it ('पिछली बार आपने 1 दिसंबर शाम 6 बजे बोला था, वही रखूँ?'). Otherwise ask: कौन सा दिन और time ठीक रहेगा?", "slotName": "preferred_slot" }
```

Add an objection handler for a returning caller who asks about an earlier request ("mera appointment book hai na?"): read back what memory has, say what happens next, and ask whether to keep or change it.

## Raw prompts

Use `prompt_mode: "raw"` only when the user hands you a full prompt to use word for word. The validator then skips the flow and objection checks, so check the prompt yourself. It must have these sections, in this order:

1. **Role:** who the agent is and for which business, with the timezone and hours.
2. **Opener:** the exact first line, in the caller's script.
3. **Questions:** the details to collect, in order, each with the exact question.
4. **Objections:** each pushback with a sample answer, as `When the caller says …, say …`.
5. **Close:** read-back, the promise made, and the fallback when the goal can't happen.
6. **Ending the call:** the end-call rule below.
7. **Never:** off-limits topics, prohibited claims, and the emergency line.

If the user's prompt lacks a section, add it and tell them what you added.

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
