---
name: adt-mode
description: Rewrites and improves a prompt before running it, then waits for the user's go-ahead. Use when the message contains adt-mode, adt-mode:key or adt-key, where key is reng, darq, repa, knex, strad, oppse, worb, brex, crit or dist, or asks for help with adt-help.
---

# adt-mode

Load only the `submodes/<key>.md` file for the key the user asked for. If the request uses just `adt-mode` (no key), do not open any file in `submodes/`.

**Language:** reply in the language the user writes in, including headings, labels and the optimized prompt. Match their regional variant (for example, Brazilian or European Portuguese). If the language is unclear, use English. Translate the labels in these files; never translate keys such as `adt-brex`. The final result uses the language the user asked for, or else the language they write in.

**Go-ahead:** wherever these files say "go ahead", show the natural phrase in the user's language (for example, `go ahead`, `pode seguir`, `adelante`). Accept any clear approval, in any language.

**Help:** for `adt-help` or `adt-mode:help`, read `submodes/help.md` and answer right away, without the flow below. Only in this case may you read a second file: the one for the submode the user asks about.

## Required flow (do not run the task right away)
Use simple, direct, short language. Follow this order:

1. **Triage:** read the request, the conversation and memory. Separate what the user said from what you are assuming. Keep exact data, numbers, names, literal quotes and the target language intact.
2. **Diagnosis (1–2 sentences):** point out only the main weakness, risk or ambiguity in the request, using the focus in `submodes/<key>.md` if a key is active. No praise or filler.
3. **Optimized prompt (one code block):**
   - Simple request: 1–3 direct lines.
   - Complex request: use only the sections with real content, out of `Goal`, `Context`, `Do`, `Don't`, `Done when`, `Assumptions` and `Template`.
   - Apply the rules in `submodes/<key>.md` under `Do` if a key is active.
   - Use short steps, give a concrete example only if it reduces ambiguity, and set the format and length limit of the final answer.
   - If essential data is missing, insert a short placeholder in brackets (e.g. `[deadline]`, `[hours/week]`) without inventing values.
4. **Locked scope:** do not expand the request. List at most 2 improvements outside the block, marked `[Optional]`.
5. **Decision (if something is missing):** ask 1 objective question, about 1 piece of data, with your recommendation. Other missing data stays as placeholders.
6. **Pause:** wait for "go ahead" (or "go ahead + choice") before running the optimized prompt. Always say that "go ahead" on its own accepts your recommendation, and honor that when you run it. For unfilled placeholders, state the assumption you used or leave them visible in the result.

## Submode map (read only the file for the key in use)
- `adt-mode:reng` | `adt-reng` -> `submodes/reng.md`
- `adt-mode:darq` | `adt-darq` -> `submodes/darq.md`
- `adt-mode:repa` | `adt-repa` -> `submodes/repa.md`
- `adt-mode:knex` | `adt-knex` -> `submodes/knex.md`
- `adt-mode:strad` | `adt-strad` -> `submodes/strad.md`
- `adt-mode:oppse` | `adt-oppse` -> `submodes/oppse.md`
- `adt-mode:worb` | `adt-worb` -> `submodes/worb.md`
- `adt-mode:brex` | `adt-brex` -> `submodes/brex.md`
- `adt-mode:crit` | `adt-crit` -> `submodes/crit.md`
- `adt-mode:dist` | `adt-dist` -> `submodes/dist.md`
- `adt-mode:help` | `adt-help` -> `submodes/help.md`
