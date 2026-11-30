---
name: voice-agent
description: Use when someone asks to build, set up, launch, fix or test a voice agent, AI receptionist, phone bot or calling agent on Rymi, to put an agent on a phone number, or to test-call an agent, and the Rymi MCP tools (create_agent, publish_agent, create_call) are available or should be.
---

# Build a production Rymi voice agent

Take one request ("a receptionist for my dental clinic in Bangalore") to an agent that is ready for real callers: designed, built with a native voice, checked, tested by the user, then put into production on a phone number. Use the Rymi MCP tools for every step. The user answers one round of questions and says yes to the steps that cost money or go live.

**Done means all of these are true.** Don't report the agent as ready until they are:

| Gate | Proof |
|---|---|
| Publish check passes | `validate_agent_publish` returns no blockers. In builder mode, no warning about an empty qualification flow or objection handlers either |
| Live evals pass | `run_evals` with `mode: "live"`; every scenario that fails twice is fixed, or accepted with a reason the user agrees with |
| The voice is native for every language | The callers' own accent in every language, English included (Indian English for India). A SKU that fits, or a custom voice per [speech.md](references/speech.md) |
| Compliance is set | Recording notice, country rules, calling hours ([compliance.md](references/compliance.md)) |
| Post-call output is configured | Summary, extraction schema, rubric ([post-call.md](references/post-call.md)) |
| The user tested it and said it's right | Their verdict after a call or the share link, with the transcript checked against [testing.md](references/testing.md) |
| It's in production | On a phone number, final version published, outbound and webhooks set up where they apply (step 6) |

## 0. Check the connection

If `create_agent` isn't in your tool list, Rymi isn't connected. Tell the user how to connect it, then stop:

- Claude Code: `claude mcp add --transport http rymi https://mcp.rymi.live/mcp`, then restart.
- claude.ai, ChatGPT, Cursor, VS Code, Windsurf or another client: add `https://mcp.rymi.live/mcp` as a custom connector and sign in.

If the user has more than one workspace (`list_workspaces`), ask which one, and pass `workspace` on every call.

## 1. Ask once, then build

Ask everything you need in **one** message, and only what you can't infer:

| Need | Default if unsaid |
|---|---|
| Business name, and what the agent does | (required) |
| Language(s) callers speak | From the city or country. Bangalore → `kn-IN` + `en-IN`. North India → `hi-IN` + `en-IN` |
| Answers calls, makes calls, or both | Answers calls |
| Website, or a page of FAQs, prices and hours | None. The agent takes details and promises a callback |
| What a finished call looks like (booked, lead captured, question answered) | Details captured and a callback promised |
| A person to transfer to | No transfer |
| City or timezone, and opening hours | From the city: Bangalore → Asia/Kolkata. Hours unknown: the agent takes a message |
| How bookings happen (Google or Outlook calendar, or the clinic calls back) | The clinic calls back |
| The user's mobile, for their test call | Ask at step 5 |

Don't ask about models, voices, prompts or settings. Choosing those is your job: a managed SKU when one fits, a custom stack when none does.

## 2. Design the conversation

Before any tool call, write the design. Read [design.md](references/design.md) for every field and its shape:

- `playbook.closingCTA` is the goal, and `playbook.fallbackCTA` is the fallback when the goal can't happen. These are the only goal fields: anything under `persona` is ignored.
- `persona.successCriteria`: 2 to 4 checkable lines. They become the eval and rubric targets.
- `playbook.qualificationFlow` and `playbook.objectionHandlers`: both required, with the questions and answers in the caller's language ([design.md](references/design.md)). For a raw prompt, the same content goes in as sections.
- `playbook.opener`: one short line that names the business and asks how it can help. Write it in the caller's script: Hindi in Devanagari, Kannada in Kannada script ([speech.md](references/speech.md)).
- `playbook.escalationRule`, `advanced.offLimitsTopics`, `advanced.prohibitedClaims`. For clinics, legal or money, also add what the agent must never advise on, and the emergency line.

## 3. Build the agent

**One agent per direction.** An agent that answers calls and one that makes reminder calls need different openers and goals. If the user wants both, build two agents.

1. `enrich_company` with the website, if there is one. If it returns `enriched: false`, carry on with what the user told you.
2. **Pick a managed SKU first.** `list_managed_skus` returns the SKUs this workspace can use, each with its locked stack, default voice, `supported_languages` and `price_per_min`. A SKU fits only when both are true:
   - its `supported_languages` include every caller language as the exact locale, such as `en-IN` for Indian callers (not `en-US`), and
   - its voice has the callers' own accent in every one of those languages. For India that means an Indian accent in English too. Realtime SKUs speak English in a US accent, so they don't fit Indian callers. Rymi curated these stacks: native voices, tested fallbacks, one fixed price per minute. When two fit, pick the cheaper one unless the user asked for the best voice ("Flagship"), and tell the user the price in credits per minute.
3. **Build custom only when no SKU covers the languages.** Then run `preview_stack` with `language` + `supported_languages`: it returns the STT, LLM and TTS models for each language, plus blockers. Read `provider_config.routing.languages.<lang>` and the blockers, and ignore the rest of the long response. Use it instead of `list_llm_options`, which returns about 1 MB. Never guess a model id. Pick the voice per [speech.md](references/speech.md). `preview_stack` names Gemini's provider `google`: write `gemini` in `llm_provider` and `llm_fallback_provider`.
4. `create_agent` with everything from step 2 of the design, and either:
   - **managed:** `agent_kind: "managed"` and `managed_sku_id`. Don't send `stt_*`, `llm_*`, `tts_*` or fallback fields: the SKU locks them, and sending them returns `MANAGED_STACK_LOCKED`. The SKU sets a native default voice. Change it only if the user wants another gender or style, and only to a voice from the same TTS provider in the same language (`list_voices` with `provider`).
   - **custom:** the primary `stt_*`, `llm_*` and `tts_*` provider and model from `preview_stack`, and the voice. Rymi's routing adds the fallbacks.

   For both kinds:
   - Put the hours, the timezone and the address in `persona.companyDescription` ("Open Monday to Saturday, 10:00 to 20:00 IST (Asia/Kolkata). Closed Sunday."). The prompt's own clock says UTC, so the agent needs the timezone in words.
   - Set `advanced.pronunciations` for the business and staff names ([speech.md](references/speech.md)).
   - Write the fields yourself. `generate_agent_draft` returns too little to build on, and it suggests a voice that may not be native.
5. Knowledge: `add_knowledge_source` with `kind: "url"` for the website's FAQ or pricing pages, or `kind: "text"` for anything the user pasted. A new source starts as `pending`. Check `list_knowledge_sources` and wait until it is ready before you run evals.
6. Tools: `set_agent_tools` with `tools: ["end_call"]` and `enabled: true`. Add `handoff_to_human` only after setting `advanced.transferNumber` (E.164). Add `calendar` only if a calendar is connected in Studio; otherwise the agent takes the booking details and the business confirms.
7. Post-call: set `post_call` per [post-call.md](references/post-call.md).
8. Compliance: per [compliance.md](references/compliance.md).

**Moving an existing agent onto a SKU.** Use `apply_managed_sku` with `agent_id`, `managed_sku_id` and `language`. It keeps the prompt, persona, playbook and tools. `update_agent` can't change the agent kind: it ignores `agent_kind` and `managed_sku_id`.

**Updating an agent.** `update_agent` replaces each nested object you send (`persona`, `playbook`, `advanced`, `features`, `post_call`). Start from `get_agent`, change the fields you need, and send the whole object back.

## 4. Check and fix

Follow [testing.md](references/testing.md):

1. `validate_agent_publish`. Fix every blocker with `update_agent`, and read the warnings.
2. `run_evals` with `mode: "live"`, then read the failures with `get_eval_run`. Fix the causes and run it again. A scenario counts as failing only if it fails twice in a row, because live evals vary between runs. Two fix rounds at most. If it still fails, tell the user what fails and why. Details, and when to use the synthetic mode, are in [testing.md](references/testing.md).

**Calls run the published version.** Phone and share-link calls use the last published version. After any change, including `update_agent`, `set_agent_tools` and new knowledge, call `publish_agent` again, or callers keep getting the old agent.

## 5. The user tests it and says whether it's right

Only the user can judge the agent: you can read a transcript, but you can't hear the voice or feel the pauses. So when steps 1 to 4 are done, hand it to them and ask for a verdict.

**Never place a call on your own** to check something: no probe calls, no repeat calls to see whether a fix worked. You can't tell what the caller heard, and every call costs credits. Every call goes to the user, with their yes, and their verdict is what counts.

1. `publish_agent` so the test reaches the latest version. Until step 6 attaches a number, the only ways to reach the agent are the user's test call and the share link.
2. `set_share_link` with `enabled: true` and give the user the URL, so they can talk to it in a browser straight away.
3. Work out the cost of a 3-minute call: a managed agent costs its SKU's `price_per_min` × 3; for a custom agent, `estimate_call_cost` with the agent's `stt_model`, `llm_model`, `tts_model` and `duration_seconds: 180`. Both are in US dollars: multiply by 100 for credits (1 credit = $0.01). Don't show a dollar balance.
4. Offer a call to their phone: "I can call you on <number> so you can try it, about <n> credits. Shall I?" Give them the test script from [testing.md](references/testing.md) (interrupt, ask a price, switch language, ask for a person, go silent). If they say yes:
   - No number on the agent yet: use `test: true` (the shared test line). The destination must be confirmed first: `start_test_number_confirmation` returns a WhatsApp link and message, the user sends it from that phone, and you poll `get_test_number_confirmation` until `confirmed: true`. Never ask for or type a verification code.
   - `create_call` with `agent_id` and `participants: [{ transport: "pstn", identity: "<number>" }]`, plus `test: true` on the shared line.
5. After the call, ask: "How was it? Is everything right, or what should change?" Read `get_call_transcript` and `get_call_summary`, and check them against the review list in [testing.md](references/testing.md), alongside what they tell you.
6. Fix what they or the review found, `publish_agent`, and ask them to try again. Repeat until they say it's right. Don't move on to production before they do.

## 6. Take it to production

Once the user says the agent is right, finish everything a live agent needs. Ask before each step that costs money, accepts terms or goes live.

1. **Phone number.** Call `telephony_status`, then follow the matching row:

   | State | Do |
   |---|---|
   | Their own carrier is connected (Plivo, Twilio, Telnyx, Vonage) | `list_telephony_numbers` → `register_number` with `agent_id`. Use `attach_number` instead if the number is already on the account (`list_numbers`). |
   | Carrier connected, but `list_telephony_numbers` and `list_numbers` are both empty | No number exists yet. Tell the user to buy one at their carrier (for Plivo, Studio → **Numbers** can search and buy), then come back to the first row. Don't promise a number that doesn't exist. |
   | No carrier connected | Check `get_phone_line`. If `available` is true for the country, use `request_phone_line` with `country`: it returns a Studio link where the user accepts the terms and, in India, uploads GST and registration documents. Then `activate_phone_line` buys the number and attaches it. |
   | Rymi numbers not available, or `request_phone_line` is refused | Send the user to Studio → **Numbers** → **Connect provider** to connect Plivo, Twilio, Telnyx or Vonage, then come back to the first row. |

   The user does these themselves: carrier credentials go into Studio, never into chat. `accept_phone_line_terms` and `activate_phone_line` accept legal terms and charge credits: explain what each does, and call it only after the user's explicit yes in this conversation.
2. **Outbound.** If the agent makes calls, set it up per [compliance.md](references/compliance.md): consent, the do-not-call list, calling hours, and a campaign for lists.
3. **Results to their system.** If they have a CRM, sheet or webhook endpoint, `create_webhook` per [post-call.md](references/post-call.md).
4. **Share link.** Keep it on with a sensible limit if they want a public demo; otherwise `set_share_link` with `enabled: false`.
5. **Publish.** `publish_agent` so the live version has every final change.
6. **First real call.** Tell the user to ring the agent's number from their own phone, as a real caller would, and to tell you how it went. Review that call the same way.

## 7. Hand over

End with one short block:
- the agent's name and its Studio link, `https://studio.rymi.live/studio/<agent id>`
- the phone number callers dial, or the one step left to get one
- each gate from the table at the top: passed, or what is left
- the cost per 3-minute call in credits
- anything you skipped or couldn't do, and why

## Common mistakes

| Mistake | Fix |
|---|---|
| Asking about models, voices or prompts | Decide them yourself. |
| Asking questions one at a time | One message, then build. |
| Questions that ask for what the call already knows (number, a returning caller's name or slot) | Write each question as "if known, confirm; else ask" ([design.md](references/design.md)). |
| Empty qualification flow or objection handlers | Fill both: the questions in order, and 3 to 5 real pushbacks with answers. |
| Goal written under `persona` | Use `playbook.closingCTA` and `playbook.fallbackCTA`. |
| Hindi written in Roman letters in the opener or prompt | Write it in Devanagari. The agent copies its own script. |
| English words written in Devanagari, or pure formal Hindi | Speak Hinglish: Hindi words in Devanagari, English words in English ([speech.md](references/speech.md)). |
| English in a US or UK accent for Indian callers | Use `en-IN` and an Indian voice. A realtime SKU's English isn't Indian. |
| Building custom when a managed SKU covers the languages | Start with `list_managed_skus`; custom is for languages no SKU covers. |
| Switching an existing agent to managed with `update_agent` | It ignores the kind. Use `apply_managed_sku`, then `publish_agent`. |
| Sending stack fields on a managed agent | The SKU locks them (`MANAGED_STACK_LOCKED`). Send `agent_kind` and `managed_sku_id` only. |
| Calling `list_llm_options` to find models | Use `preview_stack` for models and `list_voices` for voices. |
| Voice from another TTS model version | The voice's `supported_model_ids` must include the agent's TTS model. |
| Publishing before evals | Run live evals first. |
| Building one agent for inbound and outbound | Build two: each has its own opener and goal. |
| Sending part of `persona` on `update_agent` | Send the whole object, merged from `get_agent`. |
| `offLimitsTopics` or `prohibitedClaims` sent as a list | They are strings. Join the items with semicolons. |
| No timezone in the agent's description | Write it in words: the prompt's clock is UTC. |
| Editing after publish without publishing again | Calls serve the published version, so run `publish_agent` again, even after `set_agent_tools`. |
| `handoff_to_human` without `advanced.transferNumber` | Set the number first, or leave the tool off. |
| Promising a phone number that doesn't exist yet | Say what's missing and send them to the step that fixes it. |
| Calling or publishing without a yes, or reading a code from chat | Always ask first. Codes are typed on Rymi's page only. |
| Placing calls yourself to check a fix | Never. Ask the user to test, and wait for their verdict. |
| Going to production before the user says it's right | Fix, republish and ask them to test again first. |
