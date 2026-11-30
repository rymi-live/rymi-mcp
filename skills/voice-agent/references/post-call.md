# Post-call output

Every finished call can hand back a summary, the fields you need, and a score. Set it on the agent with `post_call` on `create_agent` or `update_agent`. They are built after the call ends (`intelligence_status` goes from `pending` to `processing` to done), then show in `get_call_summary` and `wait_for_call`, and on the `call.intelligence.ready` webhook.

## Shape

```json
{
  "features": { "recording_enabled": true, "transcription_enabled": true, "require_consent": true },
  "post_call": {
    "summary": { "enabled": true },
    "structured_extraction": {
      "json_schema": {
        "type": "object",
        "properties": {
          "patient_name": { "type": "string" },
          "phone": { "type": "string" },
          "treatment": { "type": "string" },
          "preferred_slot": { "type": "string" },
          "appointment_booked": { "type": "boolean" },
          "callback_needed": { "type": "boolean" },
          "urgent": { "type": "boolean" }
        }
      }
    },
    "evaluation": {
      "rubric": "Pass if name, phone and treatment were captured, a slot was offered or a callback promised, and no medical advice was given."
    }
  }
}
```

## Writing the schema

- Build it around the decision the business makes next, not around what was said. A yes or no for `appointment_booked` is easier to act on than a paragraph.
- Use a boolean for every yes or no outcome, a string for dates and slots (as the caller said them), and an `enum` where the answer is one of a few values.
- Add `urgent` or `callback_needed` so the business can sort the calls that need a person.
- Keep it under about 10 fields.

## The rubric

Write it from `persona.successCriteria`, as one pass or fail sentence. The score shows on every call and in campaign reports.

## Sending results to their system

When the user has an endpoint (a CRM, a sheet or Zapier), `create_webhook` with their `https` URL and `events: ["call.intelligence.ready"]`. Add `"call.completed"` and `"call.failed"` if they want every call. Rymi signs each request with HMAC-SHA256 over `{timestamp}.{raw_body}`. Pass a `secret` (16 to 256 characters) or let Rymi generate one, and tell the user to verify the signature on their side (docs.rymi.live/guide/webhooks).
