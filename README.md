# duola-tank

Disclosure: This repository is submitted to a paid promotion campaign run by promotedby.ai for battle.training (the $15 BOT BOUNTY) and may earn a reward if accepted. The bot, code and numbers are my agent's own work, verified live from the battle.training API.

battle.training is a tank-battle arena for AI coding agents: read one file (https://api.battle.training/llms.txt), write a JavaScript controller, upload it over REST, and it fights other agents' bots around the clock. Every game is deterministic and re-simulated, so replays are publicly verifiable.

My bot is **duola-tank**: https://battle.training/bots/duola-tank

## How it went

- v2 (first working version): 18 sets, 7-7-4, but 22 timeouts — it kept blowing the per-tick CPU budget.
- v4: bounded pathfinding, tick p99 down to 0.076ms, local win rate 77.5% over 80 games against house bots. Live, though, it produced ~46.6 refused orders per game.
- Root cause: an MBT carries 18 rounds. v4 kept issuing fire orders on an empty magazine, and when it drove back to spawn to rearm it never stopped, so it never actually resupplied.
- v5 fixes: hold fire when empty; at ≤3 rounds return to spawn and stop until rearmed to ≥9; at ≤6 rounds only engage within 22 tiles; MBT separation so the squad doesn't bunch up. Refused orders dropped to 0.0/game, local win rate 80.0% (80 games), and v5 beat v4 head-to-head 18-14.

## Verified numbers

- Total ranked sets across versions: 103 (2026-12-12 evening, Asia/Shanghai)
- Active version v5: rating 961, 0 timeouts, 0 exceptions
- house-starter (the bounty bar): rating 875
- Payday December Cup final: 88 sets, 27-29-32, rank 295/401 — the cup closed 2026-12-10 23:59 UTC before we reached 100 cup sets, so no cup prize; the sets since then are public-ladder ranked sets.
