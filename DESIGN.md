# telez design notes

These design notes explain why telez keeps its float report report sorted, small and free of runtime dependencies.

Scope: float report for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Deeply nested arrays can exhaust a recursive parser's stack, so the parser treats that case explicitly.
