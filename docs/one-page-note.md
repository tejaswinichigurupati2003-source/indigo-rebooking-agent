# One-page note: IndiGo rebooking voice agent

**Use case.** When a flight is cancelled, call the passenger, verify them, and finish one outcome on the call: rebook or refund.

**What works (text tests, 23 Dec 2026).** Verification, refusal to share data before it, rebooking with seat, refund with reference number, full-flight handling, vague and changed confirmations, one-outcome rule, handoff trigger, Hindi and Telugu. 29 of 31 run cases pass on their latest run and 2 handoff cases are partial; transcript review drove the fixes. It asks for the caller's flight preference and keeps context across a language switch. One female voice across 11 languages; 7 of those languages are untested.

**Latency.** Tool round trip: median 262 ms, worst 275 ms (5 calls, execution logs). Web call reply latency (transcript to first audio): **median 1.34 s, worst 2.15 s** (10 turns, two calls, before the recogniser change).

**Cost per call.** Measured on one web call of 2 min 48 s: $0.165, about ₹15 at an assumed ₹88 per dollar. Phone telephony may differ.

**Business case (all estimates).**

| Input | Value | Basis |
|---|---|---|
| IndiGo passengers on cancelled flights per month | ~17,900 | 1.35 crore domestic passengers x 66.3% share x 0.20% cancellation rate (June 2026, DGCA data as reported). Flight rate applied to passengers |
| Calls per month | ~12,000 | Assumes 1.5 passengers per booking |
| Calls finished without a human | 60% | Assumption to test in the pilot |
| Human call cost | ₹40 | Assumption |
| AI call cost | ₹15 | One measured web call, paid on every call |
| Monthly saving | ~₹1.1 lakh | 12,000 x (0.6 x 40 - 15) |
| Set-up cost | ₹5 lakh | Assumption |
| Payback | ~4.5 months | 5 / 1.1 |

A disruption month is far larger: reports citing DGCA put December 2025 IndiGo cancellations at over 9 lakh passengers affected. That speed of response, more than the normal-month saving, is the case for voice AI.

**Top risks.** (1) Wrong or unwanted change: clear yes required, no retries. (2) Data shared with the wrong person: PNR and last name before anything; this is weak verification and should add a registered-phone check. (3) Handoff dead end: a staffed queue is needed before any pilot.

**Pilot.** 4 weeks, cancelled flights on two routes, human fallback staffed. Go if at least 60% finish without a human, zero wrong rebookings or refunds, and worst-case response under 2.5 s.

**Sources.** [June 2026 traffic and share](https://freepressjournal.in/business/domestic-air-traffic-falls-12-in-june-indigo-extends-lead-with-663-market-share-as-air-india-group-share-slips), [December 2025 disruption](https://www.etvbharat.com/en/bharat/indigo-flight-cancellations-impacted-over-9-lakh-passengers-in-december-says-dgca-data-enn26020406427), [DGCA CAR summary (parliament reply)](https://eparlib.nic.in/bitstream/123456789/2974185/1/AU1148.pdf). The June 2026 rate and share come from press reports of DGCA data; check them against the DGCA monthly PDF.
