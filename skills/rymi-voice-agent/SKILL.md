---
name: rymi-voice-agent
description: Use when someone asks to build, set up or launch a voice agent, AI receptionist, phone bot or calling agent on Rymi, to put an agent on a phone number, or to test-call an agent, and the Rymi MCP tools (create_agent, publish_agent, create_call) are available or should be.
---

# Build a Rymi voice agent

Take a one-line request ("a Hindi receptionist for my dental clinic") to a live agent the user has heard: built, published, on a phone number, and test-called. Use the Rymi MCP tools for every step. The user should only have to answer a few questions and say yes to the steps that cost money.

## 0. Check the connection

If `create_agent` isn't in your tool list, Rymi isn't connected. Tell the user how to connect it, then stop:

- Claude Code: `claude mcp add --transport http rymi https://mcp.rymi.live/mcp`, then restart.
- claude.ai, Cursor or another client: add `https://mcp.rymi.live/mcp` as a custom connector and sign in.

## 1. Ask once, then build

Ask everything you need in **one** message, and only what you can't infer:

| Need | Default if unsaid |
|---|---|
| Business name, and what the agent does | (required) |
| Language(s) callers speak | Infer from the city or country: India → `hi-IN` + `en-IN` |
| Answers calls, makes calls, or both | Answers calls |
| Website | Skip `enrich_company` |
| Hours, services, booking rules | Take a message and promise a callback |
| The user's own mobile, for the test call | Ask at step 5 |

Don't ask about models, voices or prompts. Choosing those is your job.

## 2. Build the agent

1. `enrich_company` with the website, if there is one.
2. `generate_agent_draft` with the full brief: business, role, languages, hours, what a finished call looks like, and what to do with emergencies or anything it can't answer.
3. `preview_stack` with the draft's `language` + `supported_languages`. It returns the STT, LLM and TTS models that fit those languages, plus any blockers. Fix blockers before saving. Use this rather than `list_llm_options`, which returns about 1 MB and floods your context. Never guess a model id.
4. **Pick a voice that sounds native in the caller's language.** `preview_stack` leaves the voice on "Provider Default", so choose one: `list_voices` with `model_id` set to the resolved TTS model, then pick a voice whose `supported_model_ids` includes that model (a voice from another model version fails on the call). For Hindi or other Indian languages, use a native Indic voice (Sarvam Bulbul), not a realtime model's bundled voice. For callers who mix Hindi and English, prefer a voice listed for both. If no voice sounds native for a language, drop that language and tell the user. Don't ship an accented voice.
5. Languages: callers in India who speak "Hindi and English" get `language: "hi-IN"`, `supported_languages: ["hi-IN", "en-IN"]`.
6. `create_agent` with the draft plus your stack. Realtime LLMs carry their own voice, so leave `voice` empty for them. `persona.callerPersonas` entries are objects `{ type, approach, detectedWhen }`, not strings.
7. Tools: `set_agent_tools` with `handoff_to_human` (when the user gave a transfer number) and `end_call`. Booking needs a connected calendar (Google or Outlook, connected in Studio from the agent's **Tools** tab or Settings). Turn on the `calendar` group only if it's connected. Otherwise the agent takes the details and the business confirms.
8. `validate_agent_publish`, fix every blocker with `update_agent`, then `publish_agent`.

**Calls run the published version.** After any later `update_agent`, call `publish_agent` again, or the phone keeps answering with the old agent.

## 3. Let them hear it now (free of setup)

`set_share_link` with `enabled: true`, then give the user the URL. They can talk to the agent in their browser straight away, with no number needed. Do this before the phone-number step so they aren't waiting on it.

## 4. Put it on a phone number

Call `telephony_status` and follow the matching row:

| State | Do |
|---|---|
| Their own carrier is connected (Plivo, Twilio, Telnyx, Vonage) | `list_telephony_numbers` → `register_number` with `agent_id`. Use `attach_number` instead if the number is already on the account (`list_numbers`). |
| Carrier connected, but `list_telephony_numbers` and `list_numbers` are both empty | The user has no number yet. Tell them to buy one at their carrier (for Plivo, Studio → **Numbers** can search and buy), then come back to the first row. Don't promise a number before one exists. |
| No carrier connected | Check `get_phone_line`: if `available` is false for the country, go to the next row. Otherwise get a number from Rymi: `request_phone_line` with `country` `IN` or `US`. It returns a Studio link where the user accepts the terms and, in India, uploads business KYC documents (GST + registration certificate). Then `activate_phone_line` buys the number and attaches it. |
| Rymi numbers not available, or `request_phone_line` is refused | Rymi numbers aren't open for this account yet. Send the user to Studio → **Numbers** → **Connect provider** to connect their own Plivo, Twilio, Telnyx or Vonage account and buy a number there, then come back to the first row. |

These steps belong to the user, not you:
- Carrier credentials are entered in Studio, never in chat.
- `accept_phone_line_terms` and `activate_phone_line` accept legal terms and charge credits. Show what they do, and call them only after the user's explicit yes in this conversation.

## 5. Test call to the user's phone

1. Get their mobile in E.164 (`+919812345678`).
2. If the agent has no number yet, use `test: true` (the shared test line, which works without a carrier number). That destination must be confirmed first: `start_test_number_confirmation` gives a WhatsApp link and message, the user sends it from that phone, and you poll `get_test_number_confirmation` until `confirmed: true`. Never ask for or type a verification code.
3. Ask: "This places a real call to <number>. Go ahead?" Wait for yes.
4. `create_call` with `agent_id` and `participants: [{ transport: "pstn", identity: "<number>" }]`, plus `test: true` when you're on the shared line.
5. `wait_for_call` until `done: true`. Then read `get_call_transcript` and tell the user plainly what went well and what to fix. Apply fixes with `update_agent` → `publish_agent`.

## 6. Hand over

End with one short block:
- the agent's name and its Studio link (from the agent card or `get_agent`)
- the browser link
- the phone number, or the one step left to get one
- how the test call went
- anything you skipped or couldn't do, and why

## Common mistakes

| Mistake | Fix |
|---|---|
| Asking about models, voices or prompts | Decide them yourself. |
| Asking questions one at a time | One message, then build. |
| Calling `list_llm_options` to find models | Use `preview_stack` for models and `list_voices` for voices. |
| Voice from a different TTS model version | Check the voice's `supported_model_ids` includes the agent's TTS model. |
| Editing after publish without publishing again | Calls serve the published version, so run `publish_agent` again. |
| Realtime model with `voice` set | Leave `voice` empty for realtime LLMs. |
| Non-native voice for Hindi or other Indic languages | Use native Indic TTS, or drop the language. |
| Making the user wait on the number before they've heard anything | Give the share link first. |
| Promising a phone number when no carrier is connected and Rymi numbers aren't open | Say so and send them to connect a carrier. |
| Calling without a yes, or reading a code from chat | Always ask first. Codes are typed on Rymi's page only. |
