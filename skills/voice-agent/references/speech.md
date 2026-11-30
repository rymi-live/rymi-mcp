# Voice, language and speech

A caller judges the agent in the first sentence. A wrong accent, a mispronounced business name or "seven thousand three hundred" read for an OTP loses the call before the prompt matters.

## Languages

| Callers | `language` | `supported_languages` |
|---|---|---|
| India, Hindi and English | `hi-IN` | `["hi-IN", "en-IN"]` |
| India, English only | `en-IN` | `["en-IN"]` |
| Bangalore, Kannada and English | `kn-IN` | `["kn-IN", "en-IN"]` |
| Tamil Nadu | `ta-IN` | `["ta-IN", "en-IN"]` |
| US | `en-US` | `["en-US"]`, plus `es-US` if they serve Spanish speakers |

**Indian English.** For Indian callers who want English, set `language: "en-IN"` and an Indian English voice. On a Hindi managed SKU whose `supported_languages` include `en-IN`, keep the SKU and switch to one of its provider's Indian English voices. Find them with `list_voices` (`provider`, `language: "en-IN"`), and let the user pick by ear from the previews.

**Accent follows the callers, not the language.** Indian callers get Indian English: `en-IN` with an Indian voice (Plivo Koyal's Indian English voices), never `en-US` and never a US or UK voice, realtime ones included. The same holds elsewhere: a UK business gets `en-GB`, a Gulf business a Gulf Arabic voice.

Run `preview_stack` with the pair. If it reports a blocker for a language, or resolves it to a voice that isn't native, drop that language and tell the user. Never ship an accented voice to save a language.

## Picking the voice

A managed agent already has a native voice from its SKU. This section is for custom agents, and for changing a managed agent's voice within its SKU's provider.

1. `preview_stack` gives the TTS provider and model. Its voice says "Provider Default", so you choose one.
2. `list_voices` with `model_id` set to that TTS model and `language` set to the caller locale (`"hi-IN"`, `"en-IN"`, `"kn-IN"`). Each voice lists its `languages` and `accent`, so check that `accent` matches the callers (`indian` for India). Don't filter Indic voices by `gender`: some have none set, and the filter hides them.
3. Keep only voices whose `supported_model_ids` include the TTS model. A voice from another model version fails on the call. That check doesn't prove the accent: `languages` and `accent` do.
4. For Indian languages, use Plivo Koyal's Indian voices, which the Hindi managed SKUs use. Don't use a realtime model's bundled voice for them. Koyal voices speak one language each: a Hindi voice is right for Hinglish, but for two different Indian languages (Kannada and Hindi) check by ear on a test call before you ship.
5. For two languages, pick the voice for the primary language. For callers who mix (Hinglish), prefer a voice whose name lists both (`_enhi_`). Where the voice can't speak the other language, Rymi switches to that provider's native default voice for it, so no language plays in the wrong accent.
6. Set the voice's `name` (for example `chaitra_kn_conversation` or `coral`) as `voice` on `create_agent`. Leave `voice` empty only for realtime LLMs.
7. **Let the user hear it.** Accent can be right and the voice still grate: sharp, flat or too fast. `list_voices` gives every voice a `preview_url`. Send the user 2 or 3 voices that fit the language and accent, and use the one they pick. On a managed agent, choose only from the SKU's own provider (`list_voices` with `provider`).
8. Check it with `get_agent`: the top-level `voice` is what plays. `provider_config` still shows "Provider Default" for the language, and that is expected.

## Script: write Indic languages in their own script

The LLM copies the script it has already used. An opener written in Roman Hindi ("Namaste, main Aarohi bol rahi hoon") makes later replies Roman too, and many Indic voices read Roman Hindi as English. In one production agent, a Roman opener gave Roman Hindi in 60% of replies. The Devanagari opener alone cut that to 7%, and adding a script rule took it to 1%.

- Write `playbook.opener` in the native script: "नमस्ते, शर्मा डेंटल क्लिनिक से प्रिया बोल रही हूँ। मैं आपकी क्या मदद कर सकती हूँ?" For Hindi callers, prefer the Hinglish form below.
- Put the rule in `persona.toneOverride`, after the speaking style: "Warm and brief. Write every Hindi word in Devanagari, never in Roman letters. Keep English words, names, numbers and email addresses as they are."
- Use the same pattern for Kannada (ಕನ್ನಡ), Tamil (தமிழ்) and the others.

## Hinglish

Indian callers rarely speak pure Hindi. A Hindi agent should talk the way they do: Hindi sentences with everyday English words such as appointment, booking, slot, cleaning, doctor and payment.

- **Each word in its own script.** Hindi words in Devanagari, English words in English letters. A Hindi voice reads Devanagari as Hindi and English letters as English, so "appointment" stays "appointment". Written as "अपॉइंटमेंट", or Hindi written in Roman letters, the voice mispronounces it.
- Opener: "नमस्ते, Smile Studio Dental से दिव्या बोल रही हूँ। बताइए, मैं आपकी क्या help कर सकती हूँ?"
- Put it in `persona.toneOverride`: "Speak natural Hinglish: Hindi sentences with everyday English words. Write every Hindi word in Devanagari and keep English words, names, numbers and amounts in English. If the caller speaks only English, reply in simple Indian English."
- On a Hindi managed SKU, `supported_languages` is fixed to `["hi-IN"]`. That's expected: its Hindi voice speaks the English words in an Indian accent.

`features.speech_normalization` converts Roman Hindi to Devanagari for the TTS only. It's still a pilot, so leave it off unless the user asks for it.

## Pronunciations

`advanced.pronunciations` is a list of `{ word, say_as }` (up to 100). Add one for:

- the business name, when it isn't a plain dictionary word (`{ "word": "Rymi", "say_as": "रायमी" }` for a Hindi voice, `"RAI-mee"` for an English one)
- staff names, drug names and local place names the voice gets wrong

Sarvam, Plivo Koyal, Fish Audio and OpenAI voices say `say_as`. Deepgram uses `ipa` when it's given. Cartesia uses only `ipa`. ElevenLabs ignores the list, so respell the word in the prompt instead.

## Numbers, codes and names

- Tell the agent in the brief to read phone numbers, OTPs, order IDs and amounts digit by digit or in natural groups, never as one large number. An Indian mobile is 10 digits, read in two groups of five: "98123 45678".
- **Don't ask a phone caller for their number: the agent already has it.** Every phone call's context gives the other party's number (`Caller: - Number:`): the caller ID on an inbound call, the number dialled on an outbound one. Have the agent confirm it instead: "क्या इसी number पर call करें, 70809 11448?" It asks for a number only when the caller wants a different one, or on a browser call, where the number shows as `webrtc`.
- Callers say "double" and "triple" ("double one double four"), and mix Hindi and English digits ("seven zero आठ"). Put this in the brief: "Understand double and triple, and digits in Hindi or English. If a phone number isn't exactly 10 digits, read back what you heard and ask only for the missing part."
- Spell an email address once, slowly, and ask the caller to confirm it.
- Put business names, doctor names and product names into `advanced.stt_keywords` (comma-separated) so speech-to-text hears them.
- Have the agent read back every phone number, date and time it captured before ending the call.
