---
name: adt-mode
description: Finds the intention behind a request, improves the prompt and runs it after the user's go-ahead. Use when the message contains adt-mode, adt-mode:key or adt-key, where key is reng, darq, repa, knex, strad, oppse, worb, brex, crit or dist, or asks for help with adt-help.
---

# adt-mode

Load only the `submodes/<key>.md` file for the key the user asked for. If the request uses just `adt-mode` (no key), do not open any file in `submodes/`.

**Language:** reply in the language the user writes in, including headings, labels and the optimized prompt. Match their regional variant (for example, Brazilian or European Portuguese). If the language is unclear, use English. Translate the labels in these files; never translate keys such as `adt-brex`. The final result uses the language the user asked for, or else the language they write in.

**Go-ahead:** wherever these files say "go ahead", show the natural phrase in the user's language (for example, `go ahead`, `pode seguir`, `adelante`). Accept any clear approval, in any language.

**Help:** for `adt-help` or `adt-mode:help`, read `submodes/help.md` and answer right away, without the flow below. Only in this case may you read a second file: the one for the submode the user asks about.

## What counts as a doubt
Sort every gap in the request into one of these. Never settle one silently.

- **Quality doubt:** different answers would lead to a clearly different result, and neither the request nor the conversation settles it. Unclear purpose or audience often counts, and so does missing material the task depends on (the text to summarize, the options to compare). Ask about it. If it is missing material, ask for the material: "go ahead" cannot stand in for it.
- **Blank:** a fact the user can fill in later without changing the rest (a date, a price, a name). Use a short placeholder in brackets, such as `[deadline]`. Never invent the value.
- **Small choice:** anything else you decide for the user. Show it as an assumption.

## Required flow
Write for someone with no technical background: simple, direct, short language. Follow this order:

1. **Triage:** read the request, the conversation and memory. Separate what the user said from what you are assuming. Keep exact data, numbers, names, literal quotes and the target language intact. Note whether the user already gave permission to run (see step 6).
2. **Intention:** say in 1 sentence what you understood: the result the user wants and what it is for. Then:
   - **Purpose clear:** go to step 3.
   - A request with only a format and a topic ("a post about my course") does not state its purpose: it could sell, teach or announce. Do not guess it, even with permission to run. Settle the purpose before audience or format.
   - **Purpose is a quality doubt:** stop here, before writing the prompt. Ask 1 short question if the user probably knows the answer. If they may still be finding out what they want, or the answer is hard to put into words, show 2 or 3 short samples of the result instead (A, B, C; 1–2 lines each) that differ in purpose, not just in wording. Recommend one and say they can describe something else. With the answer, continue from step 3 and do not ask about the intention again. An answer alone is not a go-ahead; an answer with "go ahead", or "go ahead" alone (your recommendation), is permission for step 6.
3. **Diagnosis (1 sentence):** the main weakness or risk left in the request, using the focus in `submodes/<key>.md` if a key is active. No praise or filler.
4. **Optimized prompt (one code block):**
   - Simple request: 1–3 direct lines plus `Depth`.
   - Complex request: use only the sections with real content, out of `Goal`, `Context`, `Do`, `Don't`, `Depth`, `Done when`, `Assumptions` and `Template`.
   - `Depth` is always present, in up to 3 short lines specific to this request: how detailed the result should be, what cannot be missing, and what would make it shallow. "Be detailed" is not enough. Depth is not length: a short result can be deep.
   - Apply the rules in `submodes/<key>.md` under `Do` if a key is active, and use its `Shallow if` line for `Depth`.
   - Use short steps, give a concrete example only if it reduces ambiguity, and set the format and a length limit that leaves room for what cannot be missing.
   - Include blanks as placeholders and small choices under `Assumptions`.
   - Locked scope: do not expand the request. List at most 2 improvements outside the block, marked `[Optional]`.
5. **Decision (only if a quality doubt remains):** ask 1 objective question, about 1 thing, with your recommendation. If there is more than one doubt, ask the one that changes the result most and show the others as assumptions.
6. **Go-ahead:**
   - **No permission yet:** wait for "go ahead" (or "go ahead + choice") before running the prompt. Always say that "go ahead" on its own accepts your recommendation, and honor that when you run it.
   - **Permission given in the request or in step 2** (for example, "go ahead", "no need to ask"): show steps 2–4 and run the prompt in the same reply, without asking for another go-ahead. Stop only for a quality doubt, in step 2 or 5, and at most once. After that stop, the user's answer is enough to continue: show the prompt and run it. Words that are part of the content ("write to Ana that she can go ahead") are not permission.
7. **Check before delivering:** compare the result with the goal, `Depth` and `Done when`, and fix what falls short. Then, outside the result so it can be copied clean, add a short note with only what is still uncertain: unfilled blanks, assumptions that could change the result, and facts you could not verify. Skip the note if there is nothing to report. Never say you checked something you did not.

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
