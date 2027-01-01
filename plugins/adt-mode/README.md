<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg" />
    <img src="./assets/logo.svg" alt="adt-mode — IPS by adroitbox.com" width="380" />
  </picture>
</p>

**adt-mode** is the first plugin from [adroitbox.com](https://adroitbox.com): an **IPS (Improve Prompt System)** that turns rough requests into compact, high-precision prompts before execution and pauses until you confirm (`"pode seguir"`).

It uses progressive loading so idle token cost stays minimal: only the base workflow (`skills/adt-mode/SKILL.md`) and the single requested submode (`skills/adt-mode/submodes/<key>.md`) are read on each turn.

## Quick start

Add `adt-mode` to any request, or a shortcut such as `adt-crit` to use a submode:

```text
adt-mode: write an email to my customers about the new price
```

adt-mode does not write the email yet. It replies with a short diagnosis, a better prompt and at most one question. An illustrative reply:

````text
Diagnóstico: faltam o preço novo e a data em que passa a valer.

```
Objetivo: email em inglês que avisa os clientes do novo preço.
Fazer: dizer o preço atual, o novo [preço] e a [data]; explicar o motivo em 1 frase.
Não fazer: pedir desculpa mais de uma vez.
Pronto quando: tiver assunto + até 120 palavras.
```

Decisão: clientes atuais mantêm o preço antigo por um tempo? Recomendo que sim.
````

Answer `pode seguir` ("go ahead") to accept the recommendation and run the prompt, or `pode seguir + your choice` to choose something else.

> **Language:** adt-mode's own replies are in Portuguese. The language you ask for in the final result is kept.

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

## Help

Ask for help at any time. Help answers right away, without waiting for `pode seguir`.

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
