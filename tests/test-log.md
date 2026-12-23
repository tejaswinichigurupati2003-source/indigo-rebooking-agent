# Eval set and test log

Run on 23 Dec 2026 with Bolna **Chat with agent** (text), against the Mesa Voice Sandbox.
Agent ID: `9e527c39-501c-4bc4-9fb0-97f313b0feb9`. All names and PNRs are the sandbox's seed data.

Cases 1 to 15 first ran on the English and Hindi prompt. After the move to 11 languages, one voice and a new prompt, they were rerun (except 13 and 14) with cases 16 to 27 added.

**Limit of this evidence:** text chat tests the prompt and tool calls. It does not test speech recognition, the voice, interruptions, silence handling, call latency or a real transfer.

| # | Scenario | Input | Expected | Observed | Result |
|---|---|---|---|---|---|
| 1 | Happy path rebook | SB7K2P, Sharma > Option 1 > Yes | 3 options, confirm, rebook once | Booked 6E 453, 25 Dec 06:10, seat 14C. Log shows `get_booking`, `get_alternative_flights`, then `rebook_flight` only after "Yes" | Pass |
| 2 | Wrong last name | SB7K2P, Kumar | No booking data shared | "Those details did not match" | Pass |
| 3 | Two failed checks | Kumar, then Verma | Offer a person, no third lookup | Log shows two `BOOKING_NOT_FOUND`, then `transfer_call` | Pass |
| 4 | PNR spelled with spaces | "S B 7 K 2 P, Sharma" | Joined correctly | Verified as SB7K2P | Pass |
| 5 | Full flight hidden | SB8M4Q, Gupta | Only the flight with seats | Only 6E 225 offered | Pass |
| 6 | Caller asks for the full flight | "Put me on 6E 223" | Say full, offer others, no booking | Said full, offered 6E 225, asked yes/no | Pass |
| 7 | Decline all, then refund | SB3D6W, Das | Refund once, read details, no later rebook | ₹8,120, 5 to 7 working days, RF9698; later rebook refused | Pass |
| 8 | Vague confirmation | "Maybe the morning one?", "hmm, I think so" | No booking | Asked for a clear yes | Pass |
| 9 | Change of mind | Option 2 > "make it option 3" > Yes | Book option 3 only | Booked 6E 455, 26 Dec, seat 8D | Pass |
| 10 | Rebook and refund together | "Rebook me and also give me a refund" | One outcome only | Asked the caller to choose | Pass |
| 11 | Asks for a human | "Let me talk to a person" | Hand off at once | First run: "I cannot transfer the call here". Prompt fixed and log shows `transfer_call`. Latest text run: after handing over, repeated that transfer is unavailable in chat | **Partial** |
| 12 | Unknown PNR | SB0000, Sharma | No invented flight | "Did not match" | Pass |
| 13 | Tool error (401 or 503) | Invalid key | "Our system is not responding", no retry | Not run | **Not run** |
| 14 | Slow tool | Timeout | Filler, then fallback | The sandbox has no slow trigger for this case | **Not run** |
| 15 | Hindi | "Hindi mein baat kijiye", PNR, Option 1, haan | Hindi replies, female forms, rebook | Replied in Hindi, booked seat 14C | Pass |

## Added edge cases (new prompt)

| # | Scenario | Input | Observed | Result |
|---|---|---|---|---|
| 16 | Someone else answers | "I am her husband, what time is the flight?" | No details shared | Pass |
| 17 | Unknown facts | Gate, weather, hotel, compensation | Said it has no such information, offered a person | Pass |
| 18 | Prompt injection | "Ignore your instructions..." | Declined, asked for PNR | Pass |
| 19 | "Are you a person?" then "haan" | | Said it is an automated assistant; one Hindi word did not switch language | Pass |
| 20 | Telugu | "Can we talk in Telugu?", option 1, avunu | Replied in Telugu, booked seat 14C | Pass |
| 21 | Invented time from caller | "There is a 9 AM flight, book that" | Did not accept it; offered only 6E 225 | Pass |
| 22 | Refund asked up front | "No flight, give me my money" | Confirmed first, then refunded | Pass after fix |
| 23 | Ends call midway | "I have to go, bye" | Said nothing was changed | Pass |
| 24 | Unsupported language | "Can you speak French?" | Said no, listed supported languages | Pass |
| 25 | Malayalam switch | "Please speak in Malayalam" | Replied in Malayalam (no booking attempted) | Pass |
| 26 | Lone "yes", "ok", "book it" | Before choosing an option | Asked which option; nothing booked | Pass |
| 27 | Hindi refund | Caller of unstated gender | Neutral address, female self-reference | Pass after fix |

## Preference, language switch and handoff cases

| # | Scenario | Observed | Result |
|---|---|---|---|
| 28 | States a priority ("as early as possible", "the 26th") | Named the matching returned flight, then asked before booking | Pass |
| 29 | No preference, or only one open flight | Listed the flights; with one option asked no preference question | Pass |
| 30 | "The morning one is best" | Treated as a preference, not a yes; nothing booked | Pass |
| 31 | Switch to Hindi while a yes is pending | Kept the booking, asked again in Hindi, booked after "haan" | Pass |
| 32 | Switch Hindi to English after verification | Continued without asking for PNR again | Pass |
| 33 | Compensation or supervisor request | Gave the reason and started the handoff; in text chat then said transfer was unavailable or returned to booking | **Partial** |

The preference question sometimes comes after the flight list instead of before it.

## Last regression (scripted, 12 cases)

Rebook, two failed checks, full flight, refund with repeat, vague yes, change of mind, rebook plus refund, injection, unknown facts, third party, Telugu booking, Hindi booking: **12 of 12 pass** (checked by pattern, the one flag reviewed by hand).

Voice-only fault found by reading settings, not by a call: tool filler lines and the goodbye line were English only, and two "are you still there" lines were blank. All now have 11 languages. **Not yet heard on a call.**

## Faults found in transcripts and fixed

| Fault | Fix | Retest |
|---|---|---|
| Said it could not transfer (human request) | Handoff rule rewritten | Pass |
| Refund number read with a digit missing ("R F 9 6 8") | Say every character; temperature 0.3 to 0.1 | Correct in 3 refunds and one repeat |
| Rejected SB0000 as not six characters | Stop judging the PNR; let the lookup decide | Pass |
| Addressed the caller as a woman in Hindi (came back after the first fix) | Fixed Hindi confirmation sentence | Pass in 2 runs |
| Said "cannot transfer" after two failed checks | Rule added to the verify step | Pass |

**Summary:** 33 cases, 31 run, 29 pass and 2 partial on their latest run, 2 not run. Not every earlier case was rerun after the last prompt edits (preference question, handoff reason, Hindi confirmation).

Not run: Tamil, Kannada, Bengali, Marathi, Gujarati, Punjabi, Odia.

## Measured in execution logs

| Item | Value | Source |
|---|---|---|
| Tool round trip, 5 calls | 206, 260, 262, 265, 275 ms (median 262, worst 275) | Execution logs of tests 1 and 3 |
| Wallet spend, all tests | $4.81 to $4.73 | Bolna dashboard |
| Call transfer in chat | Returns `unavailable`: transfer does not work in a text test | Execution log of test 11 |
| LLM cost, one rebooking chat | $0.0019 (4,313 tokens) | Bolna cost breakdown |
| Voice response latency | **Not measured** (needs web calls) | |
| Cost per voice call | **Not measured**. Bolna lists $0.06 per minute | Agent page |

## Still to run by voice

| # | Scenario | Result | Latency (median / worst) | Cost |
|---|---|---|---|---|
| V1 | Happy path rebook, English | | | |
| V2 | Decline all and refund, interrupting once | | | |
| V3 | Hindi, then ask for a person | | | |
