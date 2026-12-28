# Global instructions

## Verification before completion

Before claiming that any work is complete, fixed, or passing, load and follow
the `verification-before-completion` skill. Never state success without fresh
evidence: run the command and read its real output first.

## Questions vs. changes

When asked *why* something works or behaves a certain way, answer with an
explanation only. Do not change files in response to a "why" question unless a
change is explicitly requested.

## Notes and plans location

Agent-generated notes, plans and reviews (`.md`) must live outside the repository . Never put them under the project `docs/` or commit them. Read and write them via the terminal, since file tools may only reach project paths and `~/.agents/skills`. When the user refers to earlier plans or notes, list that directory first.
