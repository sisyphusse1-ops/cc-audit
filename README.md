# cc-audit

Lint any `CLAUDE.md` or `AGENTS.md` against the **12-rule baseline** for AI coding agents.

One Python file, no dependencies, ~200 lines. Pairs with [claude-code-pro-pack](https://github.com/sisyphusse1-ops/claude-code-pro-pack).

## Why

`CLAUDE.md` compliance drops sharply past ~200 lines because rules get buried. Most teams discover this the hard way, after dumping every preference they've ever had into one file.

`cc-audit` catches that before it happens. It also flags:

- Missing baseline rules (token budgets, visible failure, convention-over-novelty, etc.)
- Leaked secrets (GitHub PATs, AWS keys, PayPal links, clear-text passwords)
- Missing project-specifics section
- Files past the 200-line compliance cliff

## Quick start

```bash
curl -fsSL https://raw.githubusercontent.com/sisyphusse1-ops/cc-audit/main/cc_audit.py -o cc_audit.py
python3 cc_audit.py
```

From inside a project with a `CLAUDE.md`:

```text
=== CLAUDE.md ===
  status: PASS   score: 92/100   lines: 48
  rules covered: 12/12
```

From a broken file:

```text
=== CLAUDE.md ===
  status: BROKEN   score: 31/100   lines: 347
  rules covered: 7/12
  missing rules:
    - 5: don't make the model do non-language work
    - 6: hard token budget
    - 10: checkpoints for long operations
    - 12: fail visibly
  anti-patterns:
    ⨯ leaked paypal link — remove before committing
  ⚠ file is 347 lines — past the ~200-line compliance cliff
```

## JSON output

```bash
python3 cc_audit.py --json
```

Use in CI to gate on score thresholds.

## CI integration

GitHub Actions, minimal:

```yaml
- name: Audit CLAUDE.md
  run: |
    curl -fsSL https://raw.githubusercontent.com/sisyphusse1-ops/cc-audit/main/cc_audit.py -o /tmp/cc_audit.py
    python3 /tmp/cc_audit.py
```

Fails the build if any `CLAUDE.md` / `AGENTS.md` in the repo root has broken rules or leaked secrets.

## What it doesn't do

- **Does not verify behavior.** CLAUDE.md is advisory; the agent follows it ~80% of the time. The audit only checks the file.
- **Does not deep-parse.** Keyword match is intentionally permissive — rephrasing is fine, missing a rule entirely is the problem.
- **Does not replace review.** It's a lint, not a review. A passing file can still be bad.

## License

MIT. Fork it, modify it, ship it in your internal tooling.

## Related

- [claude-code-pro-pack](https://github.com/sisyphusse1-ops/claude-code-pro-pack) — the 12-rule baseline this tool audits against.
