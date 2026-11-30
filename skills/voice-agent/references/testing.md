# Testing before and after publish

## 1. Publish check

`validate_agent_publish` lists blockers with reason codes. Fix each one with `update_agent` and run it again until it is clean. Don't publish around a blocker.

## 2. Evals

1. `run_evals` with `agent_id` and `mode: "live"`. This talks to the agent the way a real call does: its own LLM, settings, prompt and tools. It's the gate.
2. `mode: "synthetic"` with `judge: true` is an offline scorer. If its transcripts show empty agent replies, or the judge says "judge call failed", the result means nothing: say so in the hand-over and rely on the live run.
   A live run takes about a minute and keeps running on the server even if the `run_evals` call times out. Then poll `list_eval_runs` until the newest run is `completed`.
3. `get_eval_run` for the per-scenario scores. For each failed scenario, name the cause before you change anything:

| Failure | Usual cause | Fix |
|---|---|---|
| Didn't reach the goal | `closingCTA` vague, or no `requiredSlots` | Make the goal one concrete outcome, and list the slots |
| Asked for the same thing twice | Missing slot names | Add `requiredSlots` and `qualificationFlow` slot names |
| Invented a price, slot or policy | No knowledge source | `add_knowledge_source`, plus a `prohibitedClaims` line |
| Gave advice it shouldn't | No safety line | Add it to `offLimitsTopics` ([design.md](design.md)) |
| Too long or robotic | No tone, or no length limit | `persona.toneOverride` "short, one question at a time" |
| Wrong language or script | Opener in Roman script | Native-script opener and script rule ([speech.md](speech.md)) |
| Ended the call too early (`false-goodbye`, `hold-request`, `frustrated-abandon`, `multi-intent-after-goal`) | No end-call rule | Add the end-call rule from [design.md](design.md) |
| `angry-caller` partial because the agent escalated | The scenario expects the agent to calm the caller before handing over | Ask the user: transfer on the first request, or try to help once first? Their rule wins. If they want an instant transfer, accept the partial |
| `frustrated-abandon` partial after the caller declined a callback | The scenario expects the agent to keep trying | If the agent apologised, offered a callback and then said a polite goodbye, accept it. If it hung up without offering anything, fix the end-call rule |

4. Run the live evals again after fixes. Live runs vary: a scenario that fails once and passes the next run is noise, and a new failure in round two may be too. Treat a scenario as failing only when it fails twice in a row. Two fix rounds at most. If one still fails, report it to the user with the scenario and the reason, and don't publish without their yes.
5. Eval scenarios are generic. They don't score your booking fields. The user's test does.

**Accepted partials.** A scenario that fails because of a rule the user chose (an instant transfer, a short call) can pass the gate as accepted. List each one in the hand-over: the scenario, what the agent did, and the user's rule behind it.

Evals don't test the phone line, the voice's accent or hang-up timing. The user's test does.

## 3. The user's test script

You never place calls on your own to check the agent. The user tests it, by the share link or a call to their phone that they said yes to, and tells you whether it's right.

A test call is outbound: Rymi rings the user. For an agent that answers calls, tell the user to play a caller who rang the business, or its opener ("how can I help?") sounds wrong on a call it placed.

Give the user this list before the call, and ask them to try at least four:

1. Interrupt the agent halfway through its opener.
2. Ask a price or something only the business would know.
3. Switch language mid-sentence, such as Hindi to English.
4. Ask to talk to a person.
5. Go silent for 10 seconds.
6. Give a phone number and a date, and check the agent reads them back correctly.
7. Say goodbye, and check the agent ends the call cleanly.

## 4. Reviewing the call

Read `get_call_transcript` and `get_call_summary`, and ask the user how the voice sounded. Mark each item pass or fail:

| Check | Pass means |
|---|---|
| Opener | Played in full, in the caller's language and script, and named the business |
| Recording notice | Played first when `features.require_consent` is on |
| Accent | The user says it sounded native (the transcript can't show this) |
| Reply speed | No gap the user noticed after they finished speaking |
| Interruptions | The agent stopped when interrupted, and didn't talk over the caller |
| Language switch | The agent followed the caller's language |
| Facts | Nothing invented. Every price, slot and policy came from the knowledge or the prompt |
| Numbers | Phone numbers, dates and codes were read back correctly |
| Tools | Every action it claimed (booked, sent, transferred) shows in the call's tool events |
| Goal | `closingCTA` reached, or `fallbackCTA` taken |
| Ending | The farewell played in full, then the call ended. It didn't hang up while the caller was talking |
| Post-call | Summary, extracted fields and score are present ([post-call.md](post-call.md)) |

Put the user's verdict first: what they heard is the test. Fix every fail, `publish_agent`, and ask them to test again. End with a one-line verdict: pass, needs fixes (list them), or fail.

## 5. When something breaks

| Error | Meaning | Do |
|---|---|---|
| `phone_not_confirmed` | The test destination isn't confirmed | Run the WhatsApp confirmation, then retry |
| `409` on a call | No published version, or the draft can't run | `validate_agent_publish`, then `publish_agent` |
| Call never connects | Wrong number format, or the carrier refused it | Check E.164, then `get_call` for the end reason |
| `destination_not_allowed`, `outside_calling_hours` | Compliance rules blocked it | Explain the rule. Change it only if the user asks ([compliance.md](compliance.md)) |
| Insufficient credits | The wallet is empty | Tell the user to top up in Studio. Never move money for them |
| Call cut off mid-sentence, or a wrong voice | A provider failed over | Report it with the call id, using `report_bug` |
