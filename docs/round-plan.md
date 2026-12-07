## Options
- Feasible hand-off plan (run 3 of 12): cost 390 ₪; the van is back at 11:00 (runs/log.jsonl:3; docs/sam-notes.md:9–10; docs/van.md:4, 6–8). The cost excludes any unlisted hand-off expense; see assumptions.

## Final round
1. Run 3 of 12, selected because it uses Harbour's updated order and is feasible (runs/log.jsonl:3; docs/today.md:6; docs/van.md:3–4).
2. Plan: `{"vans":1,"second_trip":true,"overtime_min":30,"optional":{"Market":0},"bags":{"Harbour":20}}` (docs/today.md:5–6; docs/sam-notes.md:6–7, 13, 15). The zero optional value is a solver setting, not a hand-off fee; see assumptions.
3. Van 1: Station 07:30 (docs/van.md:4–5; docs/cafes.md:26), Campus 08:00 (docs/cafes.md:18, 27), home to reload 08:25 (docs/van.md:5; docs/cafes.md:18, 29), Harbour 09:10 (docs/van.md:5; docs/cafes.md:26), Hilltop 09:55 (docs/cafes.md:18, 30), Mall 10:20 (docs/cafes.md:18, 31), back 11:00 (docs/cafes.md:18, 32; docs/van.md:4).
4. Feasible: yes (runs/log.jsonl:3; docs/van.md:3–4; docs/cafes.md:10, 12–15).
5. Cost 390 ₪; overtime 0 minutes; last van back 11:00 (runs/log.jsonl:3; docs/van.md:4, 6–8).
6. Market: Harbour's owner carries Market's 8 bags over before 10:00; Sam phones first (docs/sam-notes.md:6–7; docs/cafes.md:11).
7. Sam's rules:

   | Sam's rule | pass / fail / assumption | where it is written (file:line) |
   |---|---|---|
   | Tomorrow has one van | pass | docs/today.md:5 |
   | Harbour needs 20 bags tomorrow | pass | docs/today.md:6 |
   | Other café facts stay as documented | pass | docs/today.md:7; docs/cafes.md:10–15 |
   | Market's requested 08:00–09:00 window has no effective date | assumption | docs/sam-notes.md:5 |
   | With one van, Harbour's owner can take Market's bags to Market before 10:00; Sam phones first | assumption | docs/sam-notes.md:6–7 |
   | Hilltop's increase to 6 bags starts 1 January; tomorrow uses its standing 5 bags | pass | docs/sam-notes.md:8; docs/today.md:3; docs/cafes.md:14 |
   | At most 12 runs for this day's plan | pass: run 3 of 12 | docs/sam-notes.md:9–10; runs/log.jsonl:3 |
   | If a café must be let down, late is preferred to none; never Station | pass: no café is let down | docs/sam-notes.md:11–12 |
   | Overtime up to 30 minutes is allowed; more needs Sam's OK | pass: back by 11:00, with 0 overtime | docs/sam-notes.md:13; docs/van.md:4 |
   | Never skip a café or move its delivery window without asking | pass: Market hand-off is the documented exception; no window is changed | docs/sam-notes.md:6–7, 14 |
   | The van may make one second trip | pass | docs/sam-notes.md:15 |
   | Station is never late | pass: arrives 07:30 within its 07:00–07:45 delivery window | docs/sam-notes.md:16; docs/cafes.md:10 |

8. Hand check: Station's first-stop time is 07:00 start + 15 minutes to load + 15 minutes from Roastery to Station = 07:30 (docs/van.md:4–5; docs/cafes.md:26).

### Assumptions
- Market hand-off proceeds after Sam phones first, as the notes require; otherwise Market's 8 bags need another plan (docs/sam-notes.md:6–7; docs/cafes.md:11).
- The solver's `optional` value for Market is set to ₪0 only to allow the documented hand-off instead of a van stop; no hand-off fee is documented. The 390 ₪ is the van cost only, and any actual fee would increase it (docs/van.md:6–8; runs/log.jsonl:3).
- The 08:00–09:00 Market window is not yet in force because its start date is unknown, and today's note says the other documented facts stand. This plan hands Market's bags over before 10:00, so its van stops do not depend on that window; if Market cannot accept the hand-off under its new window, the plan must change (docs/sam-notes.md:5–7; docs/today.md:7; docs/cafes.md:11).

Stopped because: the plan passes every rule
