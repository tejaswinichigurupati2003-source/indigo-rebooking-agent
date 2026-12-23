# Test notes

Cases and results are in [evals.csv](../evals.csv). Run on 23 Dec 2026 in Bolna text chat against the Mesa Voice Sandbox, agent `9e527c39-501c-4bc4-9fb0-97f313b0feb9`. Text chat does not test speech recognition, the voice, interruptions, silence handling, latency or a real transfer.

**Summary:** 33 cases, 31 run, 29 pass and 2 partial on their latest run, 2 not run. Not every earlier case was rerun after the last prompt edits (preference question, handoff reason, Hindi confirmation).

Not run: Tamil, Kannada, Bengali, Marathi, Gujarati, Punjabi, Odia.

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

## Measured on a web call (23 Dec 12:46, English, 2 min 48 s)

| Item | Value |
|---|---|
| Reply latency, 5 turns: transcript ready to first audio | 0.82, 0.84, 1.03, 1.04, 1.64 s (median 1.03, worst 1.64) |
| LLM step | about 0.40 to 0.50 s |
| Speech synthesis step | 0.20 to 1.03 s on spoken turns |
| Call cost | $0.165 (about $0.059 per minute) |

The latency excludes the pause the system waits before it treats the caller as finished.

## Second web call (12:53, 2 min 3 s, $0.138)

Reply latency 0.80, 1.68, 1.92, 2.01, 2.15 s. Across both calls, 10 turns: **median 1.34 s, worst 2.15 s**. Three web calls cost $0.331 for 5 min 9 s (about $0.064 per minute). Both calls used the Deepgram recogniser, before the switch to Soniox.

## Per-component latency, four web calls

From a second review of Bolna's raw latency data (not rechecked by hand). Median / worst: speech to text 436 / 2219 ms, model first token 466 / 1058 ms, voice first audio 374 / 1440 ms. Tool calls about 0.2 to 0.6 s. These do not add up to end-to-end delay, which also includes end-of-turn waiting and language detection.

## After the last changes

One recogniser for all languages (except Odia), reply delay cut from 500 to 250 ms, shorter replies, and confirmation before switching beyond English and Hindi. Target reply latency is about 0.8 s. **Not measured by voice.** The last measured figure is median 1.34 s.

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
