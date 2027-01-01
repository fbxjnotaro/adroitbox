# `reng` — Reverse Engineering (`adt-mode:reng` | `adt-reng`)

- **Diagnosis:** assess whether the `target` is measurable and whether the `deadline` (when given; recommended, not required) is realistic or optimal for the starting point.
- **Do:**
  - For a **future goal**: start from the finished `target` and work back step by step to today; per step (max. 1 line per item), list `verifiable milestone | minimum skill | key decision (with trade-off)`. End with the fastest route and what to ignore for now.
  - For a **finished artifact**: extract its structure/parts, reconstruct the model/logic behind it and validate against real behavior (including bottlenecks).
  - If the original deadline is not viable or optimal, do not change it silently: keep it in the diagnosis and suggest the revised deadline under `[Optional]`.
  - Common placeholders: `[level]`, `[hours/week]`, `[budget]`, `[deadline]`.
- **Shallow if:** a step cannot be verified, or a key decision has no trade-off.
