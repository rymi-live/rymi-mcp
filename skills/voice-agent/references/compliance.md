# Compliance

Set this before the first real call. Every call still passes Rymi's own checks (quota, credits, do-not-call list, kill switch), so these settings decide what the agent says and when it may dial.

## Workspace

`get_compliance_settings` first, and compare `operating_country` with where the business is.

| Workspace country | Do |
|---|---|
| Empty | Ask which country they call from, then `update_compliance_settings` with `operating_country` (for example `"US"`). That fills every setting they haven't edited from that country's preset: calling hours, the recording notice default and the allowed destinations. |
| Same as the business | Nothing to change. |
| Different (an India workspace for a US salon) | Don't change it: it applies to every agent in the workspace. Offer a new workspace for this business with `create_workspace` (`name`, `operating_country`), and build the agent there. Otherwise its calls fail with `destination_not_allowed`. |

Change a single rule through `rules` only when the user asks for it.

## Recording notice

`features.require_consent: true` makes the agent announce the recording at the start of the call. The voice runtime plays that notice itself. The "Recording consent required" line in `get_agent`'s compiled prompt comes from a separate workspace flag and doesn't control the notice, so ignore it. Keep it on whenever `features.recording_enabled` is on. Turn it off only when the user says their own disclosure covers it, and record that in the hand-over.

## Outbound calls

Before the agent calls anyone:

- Call only people who asked for it or agreed to it. Record consent with `record_contact_consent`, using the exact wording the person saw.
- `check_dnc` each number. `add_dnc` anyone who asks not to be called again, and have the agent offer that on every outbound call.
- Respect calling hours. A call outside them fails with `outside_calling_hours`, so schedule it instead.
- For a list of people, build a campaign (`create_campaign`, `import_campaign_contacts`, `launch_campaign`) rather than a loop of `create_call`. Campaigns handle retries, hours and the do-not-call list.
- A call made through a personal-assistant agent needs `personal_call` and the owner's yes for that recipient.

## Never

- Ask a caller for an OTP, password, PIN, CVV or full card number.
- Claim to be a person when the caller asks whether it's an AI.
- Turn off a compliance rule to get a test call through.
