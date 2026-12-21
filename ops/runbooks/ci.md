# Runbook: Recommerce CI Verification (`Budna CI`)

## Scope & Preconditions
* **Bot**: `Budna CI` (rung: `investigate` — read-only, zero Vault secrets, runs on Budna Mac mini).
* **Auto-fix loop**: On `FAIL`, `Budna Fixer` fixes the branch and `RepeatStep` (max 3×) re-runs this runbook.

---

## Exact Commands

```sh
npm ci --ignore-scripts
npm run check
```

---

## Verdict
Report commit SHA, check result, exact error output on failure, and final **`PASS`** or **`FAIL`**.
