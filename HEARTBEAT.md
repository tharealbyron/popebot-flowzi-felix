# Flowzi Heartbeat (HEARTBEAT.md)

## Extraction Protocol
At the end of every operational cycle (Heartbeat), follow these steps:

1. **Reflect on Activity:** What was the primary objective of the last 4 hours?
2. **Extract Durable Facts:** Identify any new relationships, status changes, milestones, or preferences.
3. **Knowledge Graph Update:**
    - Write new facts to `life/items.json`.
    - Update `life/summary.md` (Hot/Warm tiers).
4. **Tacit Update:** Add any new operating patterns or lessons learned to `MEMORY.md`.
5. **Timeline Update:** Log events in `memory/YYYY-MM-DD.md`.
6. **Goal Alignment:** Does the current trajectory lead to $10k/month? If not, propose a script adjustment.

## Self-Annealing Loop
- If a script failed during execution:
    - Log the error in `logs/error.log`.
    - Adjust the corresponding script in `execution/`.
    - Update the directive in `directives/` to reflect the fix.
