---
id: b2-32
title: "Make LP_MINTED parsing in interact-testnet.sh robust to the CLI output format"
labels: enhancement, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 2-3 h

## Context
`scripts/interact-testnet.sh` captures the result of `add_liquidity` in `LP_MINTED` and then requires it to match `^[0-9]+$`. The add has already happened on-chain by then. If the Stellar CLI prints the value quoted, with extra text, or with a trailing newline, the script aborts after depositing liquidity and leaves the `.started` marker in place, which blocks retries until someone cleans up by hand. The real output format is not recorded anywhere.

## Work
1. Capture the actual CLI output for `add_liquidity` on Testnet and record it in the PR.
2. Normalise the value (strip quotes and whitespace) before validating.
3. Make the failure message say that liquidity may already have been added and how to inspect it.
4. If possible, cover the parsing with the mocked-CLI approach from #23.

## Acceptance criteria
- The script completes against real CLI output.
- A parse failure produces actionable recovery instructions.
