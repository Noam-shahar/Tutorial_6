# Tuning the loop

Change one thing at a time. Fill in each ________.

## Run 1

- Score: 7 of 8. Runs used: 2 of 12. Final round: 390 ₪. Credits (`Session: … AIC used`): 1.67
- The ✗ (or the thing) I want to make better: bags in van
- Where I saw it (a line in `docs/round-plan.md` or a run in `runs/log.jsonl`): a line in `docs/round-plan.md`

## My change

- File and line: shop-rules
- What I changed, in one sentence: Added a rule to SKILL.md requiring the agent to reconcile docs/cafes.md, docs/today.md, and docs/sam-notes.md into a single order list and verify that every ordered bag is accounted for before running deliveries.py.
- What I expect run 2 to do differently: Include the missing 8 bags ordered for tomorrow in the van plan and pass check #4 (Every bag ordered is on the van), either fitting all orders cleanly or explicitly flagging a Sam-authorized constraint if capacity/time is exceeded.

## Run 2

- Score: 7/8 of 8. Runs used: 3 . Final round: 390 ₪. Credits: 1.66.
- Did it do what I expected? No, the problem still exists :S
- My neighbour's change, and what it did: ?
