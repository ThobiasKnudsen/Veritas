# Veritas: facts for agents

The general rules live in the global `~/.claude/CLAUDE.md` and the `~/.claude/agent-rules/agent-agnostic-prompt.md` it imports: the faithfulness protocol for the ruling document, root causes first, the comment rules, how files and commands are handled, and the branch rules. They bind every agent in this repo. This file holds only what is Veritas's own. A reader who does not have those files (another machine, a contributor) asks Thobias for them.

- The ruling document is the rules of the repo `Veritas` on the PolyLogue server. Its MCP tools (`polylogue`) read and change them, each call with `repo: "Veritas"`: `recall` by meaning first, every question in one call; `rules` with `words` for an exact spelling; `rule` to read one whole; `add_rule` to add one and `edit_rule` to write a new version of one. A session without the tools says so and stops before it changes anything a rule governs. Reason (Thobias, 3 December 2026, Question 3 "a"): the same setup as LogosLang, so both repos are worked the same way.
- Nothing is built yet: there is no code, no build and no test. The README's five points are the short version of the design, and the rules decide.
- Every commit carries a `Signed-off-by` line (`git commit -s`), which certifies the Developer Certificate of Origin in `DCO`. The code is Apache-2.0 (`LICENSE`, `NOTICE`).
- The repository's object format is SHA-256 (`git rev-parse --show-object-format` prints `sha256`): a commit id has 64 hex digits, and a tool that assumes SHA-1 ids does not work here.
- `main` is the base branch.
