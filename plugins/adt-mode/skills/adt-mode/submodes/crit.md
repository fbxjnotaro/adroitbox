# `crit` — Red Team / Stress Test (`adt-mode:crit` | `adt-crit`)

- **Diagnosis:** identify the most fragile assumption in the plan, offer or text, and where a failure would cost the most.
- **Do:**
  - Assume that `[plan / offer / idea]` has already failed by `[deadline]` and list the most likely causes in order of impact.
  - Point out untested assumptions, real objections from the people who will use or pay for it, and single points of failure.
  - For each critical failure, give a cheap test or concrete fix before launch.
  - Common placeholders: `[audience]`, `[price]`, `[constraint]`.
- **Shallow if:** the failures would fit any plan, or a critical failure comes without a cause and a test.
