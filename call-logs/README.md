# Call history

Source: Bolna Call History for agent `9e527c39-501c-4bc4-9fb0-97f313b0feb9`, 23 Dec 2026, IST. All bookings are sandbox test data. No audio, raw transcripts or phone numbers are stored here.

## Web calls (voice)

| Time | Length | Cost | Language | What happened | Led to |
|---|---|---|---|---|---|
| 12:46 | 2 min 48 s | $0.165 | English | PNR misheard once, then verified. Rebooked to 6E 455, 26 Dec, seat 8D. Slipped into Hindi for one question and offered to check seats | Prompt fixes |
| 12:50 | 18 s | $0.028 | Not reviewed | Short call, not reviewed | |
| 12:53 | 2 min 3 s | $0.138 | Caller spoke Hindi | English recogniser turned Hindi into unrelated English; no booking change | Recogniser changed |
| 13:10 | 1 min 32 s | $0.031 | English | First letter "S" heard as "It's", so the booking was not found | PNR rule added |
| 13:12 | 1 min 44 s | $0.110 | Telugu | Verified, refunded ₹5,200 in Telugu. Caller hung up while the refund number was being read. Some words spoken over the agent were not sent to it | First voice success outside English |
| 13:30 | 58 s | | Heard as Punjabi | PNR heard correctly, surname sent in Punjabi script, so no booking was found. Transferred | Surname rule added |

## Text tests (chat)

106 executions, $0.311 in total. Cases and results are in [evals.csv](../evals.csv).

## Latency

See [test notes](../docs/test-notes.md). Reply delay across the 12:46 and 12:53 calls: median 1.34 s, worst 2.15 s (10 turns). Later calls were not measured.
