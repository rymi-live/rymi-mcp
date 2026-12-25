# @rymi/mcp

## Unreleased

- `list_llm_options` returns models only (voices come from `list_voices`), and `list_agent_templates` returns short entries; pass `template_id` for a template's defaults.
- `place_task_call` takes `require_notices`: the call is refused unless its greeting says an AI is calling and for whom, and a recorded call plays the recording notice.
- `place_task_call` takes `test: true`: with no number of your own, it calls a phone you confirmed from a shared Rymi test number.

## 2.30.0 - 2026-12-24

- `update_agent` describes the greeting and voice per language settings (`advanced.languageGreetings`, `advanced.languageVoices`).
- `add_agent_tool` and `update_agent_tool` take `run_at_start` and `save_fields`: run a read-only API tool as the call starts and keep reply values as variables.
- `add_agent_tool` and `update_agent_tool` take `failure_line`: what the agent says or does when the API tool errors or times out.
- Knowledge shared by agents: `link_knowledge_source`, `unlink_knowledge_source` and `replace_knowledge_source` are new, `list_knowledge_sources` without `agent_id` lists the whole workspace, and `delete_knowledge_source` keeps a source other agents use.
- `create_agent` treats `system_prompt` as the default way to write an agent: the text is used word for word. `persona` and `playbook` fields alone are written out as one prompt, which field updates rewrite until someone edits it. Send `prompt_mode: "builder"` for the old behaviour. The voice agent skill now teaches one well-structured prompt.
- `list_calls` filters by date (`from`, `to`), duration, agent and phone number, and `status` takes several values.

## 2.29.0 - 2026-12-20

- `clone_agent` takes `workspace_id` to copy an agent into another workspace (client) of the same account. You need Admin or Editor there.

## 2.28.0 - 2026-12-18

- `register_number` takes `sip_trunk_id` to add a number on your own SIP trunk.
- `test_agent` tests an agent in text with a few everyday callers and returns a pass/fail list with reasons.

## 2.27.0 - 2026-12-14

- `get_campaign_results`: one row per person with their contact details, latest outcome, call summary and captured answers.
- The server now sends instructions: before it creates or launches a call list, the assistant shows you the contact sheet, call script and results columns and waits for your yes.
- `import_campaign_contacts` says that extra spreadsheet columns survive only under `custom_fields` in JSON rows.

## 2.26.0

- Clearer descriptions for tools that sounded alike: `list_llm_options` returns the model catalog and `list_voices` is for picking a voice; `list_agent_changes` is the history of saved edits and `get_pending_publish` is a publish held for Rymi's review; `list_numbers` is numbers registered on Rymi and `list_telephony_numbers` is numbers in your own carrier account. Each names the other. Behaviour is unchanged.
- `request_phone_line` takes `financial_services` and asks for it on Indian numbers. A yes is refused: those businesses need a 160-series number from their own carrier.
- `attach_number`, `register_number`, `reprocess_call`, `set_spend_alerts` and `import_campaign_contacts` carry `destructiveHint: true`: each replaces data that is there now.

## 2.25.1

- `update_agent` and `update_agent_tool` carry `destructiveHint: true`: they overwrite the prompt, settings or a tool's endpoint in place.

## 2.25.0

- Plan names changed: Flagship is now Pro (English · Pro, Indic · Pro), Realtime Lite is now Realtime, and Hindi Standard is now Indic Standard. `list_managed_skus` and `get_agent` return the new names; prices and stacks are unchanged.
- `list_managed_skus` returns each SKU's `tier`.
- `create_agent`: a `voice` sent with a managed SKU is kept when that SKU can speak it in the agent's language; otherwise the default applies.

## 2.24.1

- `create_agent` and `update_agent` document the `features` keys, including `require_consent` (the spoken recording notice).

## 2.24.0

- `get_plan` returns only `current_plan`, `remaining_minutes` and `summary`; `plans`, `recommendation` and `studio_url` are gone. `get_plan_studio_link` is removed. The usage card no longer shows plans or a Change plan link.
## 2.23.1

- `list_voices` returns as `id` the value to set as an agent's `voice`, and drops `name`. With `managed_sku_id`, `preview_url` is a Rymi URL that does not name the vendor.
## 2.23.0

- Renamed `apply_agent_changes` → `preview_agent_changes` and `submit_test_number_code` → `get_test_number_code_page`. The old names are removed.
- `accept_campaign_suggestion` and `update_workspace` carry `destructiveHint: true`.
- `list_managed_skus` returns `id`, `label`, `best_for`, `description`, `features`, `supported_languages`, `price_per_min`, `featured`, `replacement_sku_id` and `deprecation_date`. The STT, LLM and TTS models, fallbacks and default voice id are no longer listed; the SKU still applies them.
- `get_agent` and `list_agents` leave out a managed agent's STT, LLM and TTS provider and model.
- `list_voices` takes `managed_sku_id` and returns only the voices that SKU can use (from `GET /v1/managed-skus/:id/voices`), without provider or model ids. The voice picker keeps the SKU and language when paging or searching, and the agent card finds a managed agent's voice in its SKU's list.
- Agent card: a managed agent shows its plan (such as Hindi · Standard) in place of the Hears/Thinks/Speaks tiles, which named models the SKU fixes.
- `get_agent` on a managed agent returns `managed_sku` (`id`, `label`, `best_for`, `price_per_min`, `supported_languages`) and leaves out `provider_config`, `compiled_prompt`, the fallback models and the `derived_*` fields.
- `create_agent` describes what publish checks: `persona.successCriteria`, an opener in the caller's script, `playbook.qualificationFlow`, `playbook.requiredSlots`, `playbook.objectionHandlers`, and `features.transcription_enabled` for the post-call summary.

## 2.22.0

- `list_voices` returns each voice's `languages`, `accent` and `description`, and takes a `language` filter (`"hi-IN"`, or a base language such as `"hi"`).

- New `list_managed_skus` and `apply_managed_sku` tools, and `agent_kind` + `managed_sku_id` on `create_agent`, so clients can build managed agents. The `voice-agent` skill now starts from a managed SKU and builds custom only when none covers the languages.

- `voice-agent` skill v2: designs the call (goal, fallback, safety lines, end-call rule), picks a native voice by language code, writes Indic languages in their own script, sets pronunciations, knowledge, post-call output and country rules, and gates on the publish check, live evals and a reviewed test call. Reference files: design, speech, testing, compliance, post-call.
- Tool-binding tools now tell clients to run `publish_agent` after a change.
- The server serves the `voice-agent` skill over the MCP skills extension (`io.modelcontextprotocol/skills`: `skills/list`, `skills/get`, and `skill://voice-agent/SKILL.md` through `resources/read`). Clients that support it, such as Claude Code 2.1.332 and later, load the skill on connect, with no install.
- New `voice-agent` skill and Claude Code plugin. `/plugin install rymi --marketplace rymi-live/voice-agent-skills` connects the hosted server and teaches the client to build, publish, number and test-call an agent from one request. Other agents: `npx skills add rymi-live/voice-agent-skills`.

## 2.21.0

Requires `@rymi/node` 2.16.0 or later.

- `accept_phone_line_terms`, `activate_phone_line` and `release_phone_line` finish buying a Rymi number from chat and release it. India KYC documents still go through Studio.

## 2.20.0

Requires `@rymi/node` 2.15.0 or later.

- Plan tools use the new monthly plans: Solo ($9), Team ($49) and Scale ($199). `starter` and `business` are no longer accepted.

## 2.19.0

Requires `@rymi/node` 2.14.0 or later.

- Mark `enrich_company` and `generate_agent_draft` as write tools (hidden under `RYMI_MCP_READONLY=1`), mark `create_webhook`, `update_webhook`, `set_tool_secret`, `set_share_link`, `add_account_member`, and `add_workspace_member` with `destructiveHint`, add an untrusted-text data warning to caller/external text tools, and omit display names from the voice picker chat message.
- Reject non-identifier characters in MCP resource ID inputs (`call_id`, `campaign_id`, `suggestion_id`, webhook `id`, `source_id`, `change_id`, `run_id`, `agent_id`).

## 2.18.0

Requires `@rymi/node` 2.13.0 or later.

- `report_bug` and `list_bug_reports`: report a bug from your AI client and follow its review status. Reports go to the Rymi team as `pending_review`.

## 2.17.0

Requires `@rymi/node` 2.12.0 or later.

- Cards follow the host's light or dark theme (`hostContext.theme`, then `prefers-color-scheme`) using the Studio role tokens.
- New cards: campaign report under `get_campaign` and `get_campaign_report`, campaign suggestions under `list_campaign_suggestions` and `accept_campaign_suggestion`, usage and plan under `get_usage_summary` and `get_plan`.
- Cards: the calls list names each call's agent and re-checks live calls with `get_call` until they end; voice picker search and gender filter call `list_voices` with `query` / `gender` when there are more voices than the first page; the agent card plays its voice preview.

## 2.16.0

Requires `@rymi/node` 2.12.0 or later.

- New MCP App cards: a voice picker under `list_voices`, an agent card under `get_agent`, `create_agent`, `update_agent`, `clone_agent`, `validate_agent_publish` and `publish_agent`, and a calls list under `list_calls`, `list_calls_for_agent` and `list_active_calls`. The call card is redesigned and now shows the live transcript, an elapsed clock and the post-call outcome. Card tool results carry `_meta["rymi/tool"]`; only the call tools also return `structuredContent`. Other hosts get the same text result.
- `list_agents` returns a short summary per agent instead of the full record (no prompts, `provider_config` or published snapshot); use `get_agent` for those.
- `list_voices` returns 50 voices a page and takes `gender`, `query`, `limit` and `offset`; `total` counts every match.

## 2.15.0

Requires `@rymi/node` 2.12.0 or later.

- `get_plan` reports your monthly plan, discount, renewal date and minutes left, lists the plans on sale, and says when the next plan would have cost less over the last 30 days. Before monthly plans go on sale it says they are not available yet.
- `get_plan_studio_link` returns the Studio billing link for upgrading, downgrading or cancelling. Plan changes happen in Studio, not through MCP.

## 2.14.0

Requires `@rymi/node` 2.11.0 or later.

- `get_phone_line` and `request_phone_line` show and start a phone line from Rymi.
- `get_pending_publish` shows whether an agent edit on a phone line from Rymi is still held for review.
- `record_contact_consent` records voice consent for a phone number with the exact wording the person saw.

## 2.13.0

- `get_call`, `create_call`, `place_task_call` and `wait_for_call` render an interactive call card (MCP App `ui://rymi/call-card.html`) in hosts that support MCP Apps: live status, duration, summary, extracted fields and the recording. Those tools now also return `structuredContent`. Other hosts get the same text result.

## 2.12.0

Requires `@rymi/node` 2.10.0 or later.

- `request_test_number_code` sends a WhatsApp code to a shared-test-line destination and returns delivery, expiry, resend cooldown and the secure entry page. It never returns the code.
- `submit_test_number_code` returns the page where you type the code, signed in to Studio. It takes no code, so the code stays out of the transcript.
- `get_test_number_confirmation` also reports a code that is waiting to be entered.
- `create_call` accepts `personal_call`, the owner's approval for one regular call through a personal assistant agent.

## 2.11.0

Requires `@rymi/node` 2.9.0 or later.

- `start_test_number_confirmation` opens WhatsApp confirmation for a shared-test-line destination and returns the `wa.me` link plus the exact message that phone must send. It does not confirm the number.
- `get_test_number_confirmation` reports whether that number is confirmed for the API key's user. `create_call` with `test: true` returns `phone_not_confirmed` until it is.

## 2.10.0

Requires `@rymi/node` 2.8.0 or later.

- `create_call` takes `test: true`. Rymi stores the call as a test (`metadata.source` `mcp_test`), caps it at 5 minutes, and dials from the shared test number when you omit `from_number`. The destination must be a number you confirmed on WhatsApp.
- Tools carry `idempotentHint`, and tools that overwrite data are flagged `destructiveHint`.

## 2.9.0

Requires `@rymi/node` 2.7.2 or later.

- Every tool carries MCP annotations: `readOnlyHint` for reads, `destructiveHint` for deletes, removals and `end_call`.
- Adds `mcpName` (`io.github.rymi-live/rymi-mcp`) and `server.json` for the official MCP Registry.
- Managed agents: stack, fallback and language fields are documented as locked to the managed plan (opt out to custom to edit).
- **Breaking:** `place_task_call` now requires an `agent_id` parameter and places calls only through an agent that has `features.task_calls_enabled: true`. It no longer creates or publishes agents automatically, and no longer takes a `language` parameter (the agent's stack determines the language).
- `wait_for_call` waits up to `timeout_s` (5 to 240, default 90) for a call and its post-call results, then returns status, summary and fields.

## 2.8.2

Requires `@rymi/node` 2.7.2 or later.

- `apply_agent_changes` supports `background_sound`, `background_sound_volume`, `background_sound_url`, and `voice_focus` (`AGENT_CONFIG_SCHEMA_VERSION = '2026-10-23'`).

## 2.8.1

Requires `@rymi/node` 2.7.0 or later.

- `add_call_participant` describes dialing and adding a participant to a live call. PSTN additions are billable.

## 2.8.0

Requires `@rymi/node` 2.7.0 or later (`keys.self()`).

- **Breaking:** `set_auto_recharge` and `set_spend_alerts` are no longer listed, because the API returns `403` to every API key for billing changes. Top up and change billing in Studio.
- **Breaking:** workspace roles no longer include `owner`. `add_workspace_member` takes `admin`, `editor`, `client` or `viewer`; `list_workspaces` shows `role: null` for a Billing member with no workspace role.
- Accounts and scoped keys: `list_accounts`, `list_account_members`, `add_account_member`, `remove_account_member`. A secret key lists only the tools its scopes allow: a tool needs the scope of every route it calls (`get_usage_summary` needs `billing:read`; `list_workspaces` and `list_accounts` need none).
- If `GET /v1/keys/self` fails at startup, the server retries twice, then starts with the read-only tools and a warning on stderr instead of exiting.

## 2.7.0

Requires `@rymi/node` 2.6.0.

- New tool `delete_workspace`: deletes an empty workspace. Owner only, never your first workspace; answers `workspace_not_empty` with the `blockers` that remain.

## 2.6.0

Requires `@rymi/node` 2.5.0.

- `get_compliance_settings` and `update_compliance_settings` read and change a workspace's calling rules.
- Every tool takes an optional `workspace` argument, so one connection can act in any workspace it can reach (an agency's client workspaces, for example).
- New tools `update_workspace` (name, operating country, a client workspace's monthly spend cap), `list_workspace_members`, `add_workspace_member` and `remove_workspace_member`.

## 2.5.0

Requires `@rymi/node` 2.4.0.

- `create_workspace` takes `parent` to make a client workspace that the agency pays for.
- New tool `get_workspace_usage`: calls, minutes and credits for one workspace in a month.

## 2.4.0

Requires `@rymi/node` 2.3.0.

- New tools `list_workspaces` and `create_workspace`. Set `RYMI_WORKSPACE` in the server's
  environment to act in another workspace you can reach.

## 2.3.0

Requires `@rymi/node` 2.2.0.

- New tool `set_agent_tools`: switch built-in tools on or off for one agent by tool id
  or the groups `calendar` and `tickets`. Connected-app tools (calendar, CRM lookup,
  Freshdesk, WhatsApp, Telegram, shareable assets) are now opt-in per agent, so this is
  how an agent gets them outside Studio.

## 2.2.0

Requires `@rymi/node` 2.2.0.

- New tools for a campaign's lead-intake URL: `get_campaign_intake`, `set_campaign_intake`
  (create it, or set `assume_voice_consent` / `default_country`), `rotate_campaign_intake`
  and `disable_campaign_intake`.
- `create_agent` / `update_agent` now describe `name` as the Studio label and
  `persona.name` as the name the agent speaks.

## 2.1.0

Requires `@rymi/node` 2.1.0.

- New tools for an agent's public share link: `get_share_link`, `set_share_link`
  (create, switch on/off, set the minute pool and per-call / concurrency / per-IP limits)
  and `regenerate_share_link` (new URL, old one stops working).
- New tools to manage an agent's API tools (`call_webhook` bindings) by name:
  `list_agent_tools`, `add_agent_tool`, `update_agent_tool`, `remove_agent_tool`,
  plus `list_tool_secrets` / `set_tool_secret` for `{{secrets.NAME}}` header refs.
  Bindings are validated like Studio does (https public URL, method, 1000–10000 ms
  timeout, field names) and credential headers must be secret references.
- Literal tool-header values are redacted as `[redacted]` in every tool result.

## 2.0.0

### Breaking: `--transport http` removed — this package is stdio-only

`--transport http` and `RYMI_MCP_PORT` are gone, along with the container image
that ran them. Passing `--transport http` now exits 1 with a pointer rather than
silently falling back to stdio.

**If you were running it:** use the hosted endpoint, `https://mcp.rymi.live/mcp`.
It is the same tool catalog, and strictly better on auth:

- **OAuth** — add it as a custom connector and sign in. No API key to place in a
  config file.
- **API keys still work** — pass a `rymi_` secret key as a Bearer token to the
  same host, exactly as before.
- **Tools are now filtered by tenant role**, on both credentials. The removed
  HTTP server had no per-key gating at all: any valid key reached every tool,
  and the only lever was a process-wide `RYMI_MCP_READONLY` set by whoever
  started the server — which never restrained a key you handed to someone else.

Nothing changes for stdio users (`npx @rymi/mcp`), which is how this package is
normally run. `RYMI_MCP_READONLY=1` is unaffected.

## 1.1.0

- `estimate_call_cost` no longer takes a `tier` argument (the four-tier role
  pricing is removed). It now accepts `{ stt_model, llm_model, tts_model,
  duration_seconds }` and returns the custom-stack rate (component cost +
  $0.02/min platform fee). The old `tier` argument was already ignored by the
  server.
