# `help` — Help (`adt-mode:help` | `adt-help`)

Answer right away, in the user's language. Do not use the required flow: no diagnosis, no optimized prompt and no waiting for a go-ahead. Do not run any task.

Pick the case from the text after `adt-help`:

1. **No text:** show the general guide.
   - How to use it, in 3 steps: write `adt-mode` or `adt-<key>` + a request; answer the question, if there is one, and read the improved prompt; reply "go ahead" or "go ahead + choice".
   - The shortcut: put "go ahead" in the request itself to skip the wait. adt-mode then stops only for a doubt that would hurt the quality.
   - The submode table below, with shortcut and when to use it, and 1 example to copy.
   - Close with: `adt-help <submode>` explains one submode, and `adt-help <request>` suggests the best one.
2. **A submode name** (e.g. `adt-help brex`, `adt-help adt-brex`): read `submodes/<key>.md` and explain in up to 120 words: what it is for, when to use it, what you get, what to include and 1 example ready to copy.
3. **A request or question** (e.g. `adt-help I need to choose between two jobs`): suggest 1 submode with the reason in 1 sentence, and give a message ready to copy with the user's request. If none fits, suggest `adt-mode`. If it is a question about adt-mode, answer it.
4. **A name that does not exist** (e.g. `adt-help brix`): say so and suggest the closest one.

Translate the text and examples into the user's language:

| Shortcut | When to use it | Example |
| --- | --- | --- |
| `adt-mode` | improve any request | `adt-mode: write an email to customers about the new price` |
| `adt-reng` | start from the goal or a finished thing and work back to today | `adt-reng I want to launch a course in 90 days` |
| `adt-darq` | compare options and decide | `adt-darq hire a freelancer or an employee?` |
| `adt-repa` | think about the problem before the solution | `adt-repa my customers cancel in the second month` |
| `adt-knex` | extract what matters from a material | `adt-knex [paste the text]` |
| `adt-strad` | choose priorities and next steps | `adt-strad I make $12k a month and want to reach $20k` |
| `adt-oppse` | find underexplored opportunities | `adt-oppse 5 opportunities for someone who knows Excel` |
| `adt-worb` | build a weekly routine | `adt-worb I want to publish 3 videos a week` |
| `adt-brex` | get an expert review | `adt-brex review how I do cold email` |
| `adt-crit` | find flaws before launching | `adt-crit I am launching a $200 course in 30 days` |
| `adt-dist` | shorten a text without losing data | `adt-dist summarize in bullets: [paste the text]` |
