# Testing and evidence standard

Testing reports must name the command, scope, environment and actual result. A successful build proves that a build completed; it does not by itself prove visual correctness, security effectiveness or product readiness.

Initial expectations:

- Prefer deterministic, reproducible tests.
- Test documented contracts at their boundaries.
- Keep simulated datasets and controlled test environments separate from real confidential data.
- Record failures and limitations instead of hiding them.
- Do not claim a test was run when it was only planned.
- Report exact test counts when they are used as project evidence.

Product-specific test strategies require product requirements and founder approval.
