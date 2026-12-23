# IndiGo flight rebooking voice agent

A Bolna outbound voice agent that calls a passenger whose flight is cancelled, verifies them by PNR and last name, and either rebooks them or raises a refund. Built as a course assignment against the Mesa Voice Sandbox. It is **not** affiliated with IndiGo and uses only test data.

Agent ID: `9e527c39-501c-4bc4-9fb0-97f313b0feb9`

**Start here:** [prompt.md](prompt.md) (the live system prompt) and [evals.csv](evals.csv) (test cases and results, with [notes](docs/test-notes.md)).

Call log: [call-logs](call-logs/).

## Flow

```mermaid
flowchart TD
  A[Outbound call: greet, ask PNR and last name] --> B{get_booking matches?}
  B -- "no, 1st time" --> A
  B -- "no, 2nd time" --> H[transfer_call]
  B -- yes --> C[Say cancellation, get_alternative_flights]
  C --> D{Caller picks a flight?}
  D -- picks --> E[Read back, ask yes or no]
  E -- clear yes --> F[rebook_flight, read flight and seat]
  E -- unclear or changed --> D
  D -- declines all --> G[Ask about refund, yes or no]
  G -- clear yes --> R[refund_booking, read amount, days, number]
  C -. "asks for a person, disputes, wants compensation" .-> H
  C -. "tool error" .-> X[Say system not responding, offer a person]
```

```mermaid
flowchart LR
  P[Passenger] <--> T[Telephony / web call] <--> S[Speech to text] <--> L[LLM with prompt] <--> V[Text to speech]
  L <--> API[Mesa sandbox airline API]
  L --> HO[Transfer to human]
```

## Stack

| Part | Setting |
|---|---|
| Platform | Bolna, cascaded agent |
| Languages | English (default), Hindi, Tamil, Telugu, Kannada, Malayalam, Bengali, Marathi, Gujarati, Punjabi, Odia. Changes when the caller asks or clearly speaks another language |
| Speech to text | Soniox v5 multilingual (start of call), Bolna Syl (Hindi), Deepgram nova-3 (Tamil), Soniox v5 (Telugu, Kannada, Malayalam), Sarvam saaras v3 (Bengali, Gujarati, Marathi, Odia, Punjabi) |
| LLM | OpenAI gpt-4.1-mini, temperature 0.1, 500 tokens (non-Latin scripts need the room) |
| Voice | Sarvam Bulbul v3, "Priya" (female), the same voice in all 11 languages |
| Turn handling | Linear delay 500 ms, interrupt after 3 words; no ambient noise, noise cancellation on |
| Limits | Silence hangup 15 s, call cap 300 s, outbound only 9 AM to 9 PM |

## Tools

Safe templates are in [tools/](tools/). Base URL: `https://api-production-ace1b4c4.up.railway.app/v1`.

| Tool | Method | Guardrail |
|---|---|---|
| [get_booking](tools/get_booking.json) | GET /airline/bookings | Nothing is shared before it succeeds |
| [get_alternative_flights](tools/get_alternative_flights.json) | GET /airline/alternatives | Full flights are not offered |
| [rebook_flight](tools/rebook_flight.json) | POST /airline/rebook | Only after a clear yes, no retry |
| [refund_booking](tools/refund_booking.json) | POST /airline/refund | Only after all options are declined and a clear yes |
| [transfer_call](tools/transfer_call.json) | Bolna built-in | On request, dispute, compensation or two failed checks |

## Setup

1. Create a cascaded agent in Bolna with the settings above, add the 11 languages, set switching to "requested or auto detected", and clear the hand-in message in each language.
2. Paste the welcome message: "Hello, this is Priya, IndiGo's automated assistant, calling about a cancelled flight. May I have your P N R and last name?"
3. Paste the prompt from [prompt.md](prompt.md).
4. Add the four custom tools from `tools/`. Replace `<MESA_CLASS_KEY>` in Bolna only. Never commit a key.
5. Add Transfer Call with a real agent number.
6. Test with "Chat with agent", then "Web Call".

## Testing

See [evals.csv](evals.csv): the original cases and new edge cases run in text chat, including what failed and how it was fixed.

## Feedback loop

Transcript review found real faults that single happy-path checks missed, so the loop is worth keeping. No survey question is asked on the call: the caller is dealing with a cancellation and it would add time.

1. After each test or call, read the transcript and execution log.
2. Mark wrong facts, wrong language or voice, missed handoffs and confusing turns.
3. Turn each fault into a test case.
4. Change the prompt or setting, then rerun all cases.

For a pilot, Bolna Extractions could tag each call with outcome, language and handoff reason. It is not configured.

## Caller preferences and handoff

When two or more flights are open, the agent asks what matters most and compares only the returned dates and times. A preference never counts as a yes. A language change keeps the verified booking. Before a transfer the agent says why; Bolna's transfer tool has no summary field, so the team member receives no context.

Notification plan: [docs/notify-action.md](docs/notify-action.md).

## Known gaps

- **Little voice evidence.** One English web call was measured (median reply 1.03 s, worst 1.64 s, $0.165). Voice in other languages and interruptions are not measured; speech recognition misheard a PNR once.
- **Handoff in text chat** returns unavailable, and the agent sometimes repeats that to the caller.
- **Translated filler lines** (lookup, silence, goodbye) were machine-written or auto-translated and have not been checked by a native speaker or heard on a call.
- **Transfer fails on web calls.** A log review found the transfer tool returning "unsupported transfer provider freeswitch". The agent still says the handover line.
- **No human answers the handoff.** The transfer number is a deliberate placeholder, so a real caller would be left waiting. Transfer also cannot run in text chat.
- **No Telegram or email notification.** The sandbox exposes no notification endpoint, so none was configured. The agent is told never to claim it sent a message.
- **Tool error and slow tool cases were not run.**
- **Model retirement.** Bolna warns gpt-4.1-mini stops working on 31 Dec 2026.
- **Most languages are untested.** Hindi and Telugu were booked end to end in text chat and Malayalam was switched into. Tamil, Kannada, Bengali, Marathi, Gujarati, Punjabi and Odia were not run.
- **A first request made in another language** may be misheard, because the call starts with an English transcriber.
- Outbound calling to a real phone was not tested.
