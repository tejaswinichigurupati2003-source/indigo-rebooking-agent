# One Pager: IndiGo flight rebooking voice agent

**Prompt:** [prompt.md](../prompt.md) · **Tool JSON:** [tools/](../tools/) · **Test log:** [evals.csv](../evals.csv), [notes](../docs/test-notes.md), [call log](../call-logs/)

**Agent ID:** `9e527c39-501c-4bc4-9fb0-97f313b0feb9` (Bolna). Course build on the Mesa sandbox with test data; not affiliated with IndiGo.

**Use case.** A flight is cancelled. The agent calls the passenger, verifies PNR and last name, offers flights with free seats, then rebooks or refunds, only after a clear yes and never both.

**Test results.** 48 cases, 46 run: 40 pass (7 of them after a fix), 4 fail, 2 partial. 2 not run (tool error, slow tool). Most were text chat. Failing: Hindi speech at the start of a voice call (changed, not retried by voice), a bare "ok" with several options (rule added, not retested), a lookup claimed without a tool call (rule added, not reproduced in text), and transfer on a web call.

**Latency (Bolna logs).**

| Measure | Median | Worst |
|---|---|---|
| Reply: transcript ready to first audio (10 turns, 2 web calls) | 1.34 s | 2.15 s |
| Speech to text (29 turns, 4 web calls) | 436 ms | 2,219 ms |
| LLM first token (32 turns) | 466 ms | 1,058 ms |
| Voice first audio (32 turns) | 374 ms | 1,440 ms |
| Tool round trip (5 calls) | 262 ms | 275 ms |

The reply figure predates a speech recogniser change and excludes end-of-turn waiting.

**Cost per call.** Web calls cost $0.03 to $0.17 (about 5.5 to 6.4 cents a minute). A 2 min 48 s rebooking cost $0.165, about ₹15 at an assumed ₹88 per dollar. Phone calls may cost more.

**Business case (estimates).**

| Input | Value | Basis |
|---|---|---|
| Passengers on cancelled IndiGo flights per month | ~17,900 | 1.35 crore x 66.3% share x 0.20% cancellation rate, June 2026 press reports of DGCA data |
| Calls per month | ~12,000 | Assumes 1.5 passengers per booking |
| Finished without a human | 60% | Assumption, to test in the pilot |
| Human / AI cost per call | ₹40 / ₹15 | Assumption / one measured web call |
| Monthly saving | ~₹1.1 lakh | 12,000 x (0.6 x 40 - 15) |
| Set-up cost and payback | ₹5 lakh, ~4.5 months | Assumption |

**Top risks.** (1) Unwanted change: clear yes required, no retries of writes. (2) Wrong person: PNR and last name is weak; add a registered-phone check. (3) Handoff dead end: the transfer number is a placeholder and web-call transfer fails; staff a queue first.

**Not done.** No Telegram or email (no notify endpoint found in the sandbox). No real phone call. 7 of 11 languages untested.

**Pilot.** 4 weeks on two routes with a staffed human fallback. Go if at least 60% finish without a human, there are zero wrong rebookings or refunds, and worst reply time is under 2.5 s.

**Sources.** [June 2026 traffic and share](https://freepressjournal.in/business/domestic-air-traffic-falls-12-in-june-indigo-extends-lead-with-663-market-share-as-air-india-group-share-slips) · [DGCA rules summary](https://eparlib.nic.in/bitstream/123456789/2974185/1/AU1148.pdf). Check the June figures against the DGCA monthly PDF.
