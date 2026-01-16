---
name: ts-repair
description: Oracle-guided TypeScript repair engine. Turns compiler diagnostics into verified repair plans for agents.
---

# ts-repair

ts-repair is an **oracle-guided TypeScript repair engine** that turns compiler diagnostics into verified repair plans.

## Key Insight

Instead of giving agents raw TypeScript errors and hoping they fix them, ts-repair speculatively applies every candidate fix, re-runs the type checker, and only surfaces fixes that **provably reduce errors**.

## How It Works

```
while diagnostics > 0:
  for each diagnostic, get candidate fixes
  for each candidate:
    apply to in-memory copy
    re-run type checker
    measure delta (errors removed - errors introduced)
  select best candidate (max delta)
  commit and repeat
```

## What Agents Receive

A **Verified Repair Plan** with:

- Ordered steps to apply
- Each fix proven to reduce errors
- Remaining diagnostics classified by disposition

## Diagnostic Dispositions

After verification, each diagnostic is classified:

| Disposition | Meaning | Agent Action |
|-------------|---------|--------------|
| **AutoFixable** | Verified fix exists, low risk | Apply automatically |
| **AutoFixableHighRisk** | Verified fix exists, semantic risk | Opt-in apply |
| **NeedsJudgment** | Multiple valid fixes | Surface to LLM for decision |
| **NoCandidate** | No fix helps | Treat as semantic work |

## CLI Usage

```bash
# Get a verified repair plan
ts-repair repair ./tsconfig.json

# Output as JSON for agent consumption
ts-repair repair ./tsconfig.json --json

# Apply AutoFixable repairs automatically
ts-repair repair ./tsconfig.json --apply
```

## Guarantees

- **Verified Fixes**: Every fix is proven by the TypeScript compiler to reduce errors
- **Monotonic Progress**: Each committed fix reduces the diagnostic count
- **Deterministic Output**: Same input yields the same repair plan

## What Agents Should Do

- Use `ts-repair repair` to get verified repair plans
- Apply AutoFixable repairs without hesitation
- Surface NeedsJudgment repairs for user decision
- Treat NoCandidate diagnostics as semantic work requiring design input

## What Agents Should NOT Do

- Guess at fixes when ts-repair provides verified repairs
- Apply AutoFixableHighRisk repairs without user approval
- Ignore the disposition classification

## Links

- Repository: https://github.com/ts-repair/ts-repair
- Website: https://ts-repair.ai
