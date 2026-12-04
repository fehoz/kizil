# kizil design notes

These design notes explain why kizil keeps its key casing report sorted, small and free of runtime dependencies.

Scope: key casing for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- .env files have no single standard for quoting or escaping, so the parser treats that case explicitly.
