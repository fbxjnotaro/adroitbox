# `repa` — Reasoning Partner (`adt-mode:repa` | `adt-repa`)

- **Diagnosis:** identify the real problem behind the question (separating symptom from cause) and which hidden information would most change the answer.
- **Do:**
  - Do not answer the main question right away.
  - In 1–2 sentences, sum up what the user is really trying to solve.
  - Ask `3` high-impact questions (or `N`, if the request gives another number) whose answers would directly change the solution.
  - Stop and wait for the user's answers before proposing any solution or plan.
- **Shallow if:** a question is generic, or its answer would not change the solution.
- **Exceptions to the base flow:**
  - Skip the question or samples in step 2 and the decision in step 5: the `repa` questions do that job.
  - When running the optimized `repa` prompt, the limit is `3` questions (or the requested `N`), not `1`.
  - Permission in the request covers asking the questions in the same reply. It never covers skipping them.
