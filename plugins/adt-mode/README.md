<p align="left">
  <img src="./assets/logo.svg" alt="adt-mode — IPS by adroitbox.com" width="380" />
</p>

**adt-mode** is the first plugin from [adroitbox.com](https://adroitbox.com): an **IPS (Improve Prompt System)** that turns rough requests into compact, high-precision prompts before execution and pauses until you confirm (`"pode seguir"`).

It uses progressive loading so idle token cost stays minimal: only the base workflow (`skills/adt-mode/SKILL.md`) and the single requested submode (`skills/adt-mode/submodes/<key>.md`) are read on each turn.

## How it works

1. **Triagem** — separates what you stated from assumptions while keeping exact numbers, names, and target language intact.
2. **Diagnóstico** — flags the main gap, risk, or ambiguity in 1–2 sentences.
3. **Prompt otimizado** — returns one copy-ready prompt block with output format and length limits.
4. **Escopo travado** — keeps scope locked; up to 2 optional suggestions appear outside the block as `[Opcional]`.
5. **Decisão** — asks at most 1 decision question with a recommendation.
6. **Pausa** — waits for `"pode seguir"` (or `"pode seguir + escolha"`) before executing.

## Submodes

| Trigger | Shortcut | Purpose |
| --- | --- | --- |
| `adt-mode` | `adt-mode` | Base prompt optimization flow |
| `adt-mode:reng` | `adt-reng` | Reverse engineering from target/deadline backward or from an existing artifact |
| `adt-mode:darq` | `adt-darq` | Decision matrix comparing options, weights, risks, and reversibility |
| `adt-mode:repa` | `adt-repa` | Reasoning partner: asks 3 high-impact questions before solving |
| `adt-mode:knex` | `adt-knex` | Extracts insights, hidden assumptions, and immediate actions without summarizing |
| `adt-mode:strad` | `adt-strad` | Strategy advisor: levers, cuts, and next 3 ordered moves |
| `adt-mode:oppse` | `adt-oppse` | Surfaces 10 overlooked opportunities with buyer and first test |
| `adt-mode:worb` | `adt-worb` | Builds repeatable weekly workflows with triggers, checks, and recovery |
| `adt-mode:brex` | `adt-brex` | Senior specialist review contrasting beginner mistakes vs. expert mental models |
| `adt-mode:crit` | `adt-crit` | Red-team pre-mortem highlighting failure modes and cheap pre-launch tests |
| `adt-mode:dist` | `adt-dist` | Compresses notes or specs while keeping 100% of exact facts and constraints |

## Install

- **Claude (`claude.ai` / Desktop):** Upload `adt-mode-plugin.zip` under **Plugins → Add → Upload plugin** (`Plugin hochladen`).
- **Cursor:** Load via `.cursor-plugin/marketplace.json` or copy `skills/adt-mode` to `.cursor/skills/` and `rules/adt-mode.mdc` to `.cursor/rules/`.
- **Claude Code:** Copy `skills/adt-mode` to `.claude/skills/`.

## License & Brand

Built by [adroitbox.com](https://adroitbox.com).
