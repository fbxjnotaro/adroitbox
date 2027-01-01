<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg" />
    <img src="./assets/logo.svg" alt="adt-mode — IPS by adroitbox.com" width="380" />
  </picture>
</p>

**adt-mode** is the first plugin from [adroitbox.com](https://adroitbox.com): an **IPS (Improve Prompt System)** that finds the intention behind a rough request, turns it into a clear prompt and waits for your go-ahead before running it.

It uses progressive loading so idle token cost stays minimal: only the base workflow (`skills/adt-mode/SKILL.md`) and the single requested submode (`skills/adt-mode/submodes/<key>.md`) are read on each turn.

## Quick start

Add `adt-mode` to any request, or a shortcut such as `adt-crit` to use a submode:

```text
adt-mode: write an email to my customers about the new price
```

adt-mode does not write the email yet. It says what it understood, then replies with a short diagnosis, a better prompt and at most one question. An illustrative reply:

````text
What I understood: you want to tell customers about the new price without losing them.
Diagnosis: the new price and the date it takes effect are missing.

```
Goal: an email that tells customers about the new price and keeps them.
Do: state the current price, the new [price] and the [date]; explain why in 1 sentence.
Depth: short but complete. It cannot miss what changes for the customer and what they need to do.
Shallow would be: announcing the increase without a real reason.
Done when: it has a subject line and up to 120 words.
```

Decision: do current customers keep the old price for a while? I recommend yes.
Reply "go ahead" to accept, or "go ahead + your choice".
````

Reply `go ahead` to accept the recommendation and run the prompt, or `go ahead + your choice` to choose something else.

### When the request is vague

If the purpose is unclear, adt-mode asks one short question or shows 2 or 3 samples of the result to choose from. It writes the prompt after your answer.

### When you don't want to wait

Put the go-ahead in the request:

```text
adt-mode: write a post about my course, go ahead
```

adt-mode shows the improved prompt and runs it in the same reply. It stops only for a doubt that would hurt the quality. Here it would ask whether the post should sell or teach, then write it.

> **Language:** adt-mode replies in the language you write in, and uses English if that is unclear. You can approve in any language, for example `pode seguir` or `adelante`.

## How it works

1. **Triage** — separates what you stated from assumptions while keeping exact numbers, names, and target language intact.
2. **Intention** — says in one sentence what it understood. If the purpose is unclear, asks one question or shows 2–3 samples.
3. **Diagnosis** — flags the main weakness or risk in one sentence.
4. **Optimized prompt** — returns one copy-ready block with format, length and `Depth`: how detailed, what cannot be missing, and what would be shallow. Up to 2 extras appear outside it as `[Optional]`.
5. **Decision** — asks at most one question, with a recommendation, if a doubt that affects quality remains. Smaller choices appear as assumptions.
6. **Go-ahead** — waits for `go ahead` (or `go ahead + choice`), unless your request already gave it.
7. **Check** — compares the result with the goal and tells you what is still uncertain.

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

## Help

Ask for help at any time. Help answers right away, without waiting for a go-ahead.

| Message | What you get |
| --- | --- |
| `adt-help` or `adt-mode:help` | How to use adt-mode, with all submodes |
| `adt-help brex` | What one submode does, with an example to copy |
| `adt-help` + your request | The submode that fits best, with a message to copy |

## Install

### Claude Code

```bash
claude plugin marketplace add fbxjnotaro/adroitbox
claude plugin install adt-mode@adroitbox
```

While this repository is private, this works only for people who have access to it on GitHub.

To try a local copy for one session, run `claude --plugin-dir ./plugins/adt-mode` from the repository root.

### Claude (claude.ai and Desktop)

1. Clone or download this repository, then build the plugin file from its root folder:

   ```bash
   (cd plugins/adt-mode && zip -r ../../adt-mode-plugin.zip .)
   ```

2. Upload `adt-mode-plugin.zip` under **Plugins → Add → Upload plugin**.

### Cursor

Load the catalog in `.cursor-plugin/marketplace.json`, or copy these into your project:

- `plugins/adt-mode/skills/adt-mode` to `.cursor/skills/`
- `plugins/adt-mode/rules/adt-mode.mdc` to `.cursor/rules/`

## Brand

Built by [adroitbox.com](https://adroitbox.com).

## License

[MIT](./LICENSE)
