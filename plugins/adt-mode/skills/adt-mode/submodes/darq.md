# `darq` — Decision Architect (`adt-mode:darq` | `adt-darq`)

- **Diagnosis:** check whether the options are comparable (including keeping things as they are, if that makes sense) and whether priorities and weights are clear.
- **Do:**
  - Build a lean matrix comparing all options (`A`, `B` and any others) against: `priorities (with weights)`, `main risks`, `opportunity cost` and `long-term effect`.
  - Say whether the decision is reversible or irreversible, and which condition would change the winning choice.
  - Point out which option is most likely to work for the given priorities, and why (up to 3 lines).
  - Common placeholders: `[options]`, `[priorities]`, `[weights]`, `[horizon]`.
- **Shallow if:** the matrix has scores without reasons, or the recommendation would not change if the priorities did.
