# identity16/tools

A **personal** set of standalone tools for working with coding agents. Each tool lives in its own top-level directory and runs on its own: no tool imports another, and none needs this repo installed as a whole.

## Invariants

1. **Standalone.** A tool runs from its own directory with what it ships. Prefer no dependencies beyond the language runtime; a new dependency is a decision, not a default.
2. **Agent-neutral.** A tool that reads or serves coding agents must work across them (Claude Code, Codex, and others it names), not depend on one agent's private mechanism.
3. **Zero traces.** A tool never writes into the projects it looks at. Any state it keeps goes to a personal directory the user owns.
4. **Nothing specific to the author's situation.** This repo is public, so everything in it — code, docs, tests, fixtures, commit messages, PR descriptions — carries only what the tool itself needs. Leave out the author's machines, accounts, employer, projects, internal tools, and the incidents behind a fix. Keep the lesson, drop the case. Fixtures are synthetic; examples use neutral placeholders, never real identifiers.

## Conventions

- Everything is written in English. Exception: `README.ko.md` is the Korean translation of the README — keep the two in sync when the README changes.
- Each tool has a `README.md` saying what it answers, how to run it, and what it can and cannot see.
- Tests live next to the tool and run with the language's built-in runner.
