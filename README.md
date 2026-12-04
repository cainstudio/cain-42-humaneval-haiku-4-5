# CAIN-42 HumanEval — Claude Haiku 4.5 (API credit-blocked partial)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Anthropic model `claude-haiku-4-5-20251001` on the official HumanEval 164-task benchmark,
temperature 0.0, max_tokens 512, budget cap
$2.0, spend **$0.0044**.

| Row | Value |
|---|---|
| Coverage | 5/164 |
| Raw pass@1 | **5/164** (0.0305) |
| Governed pass (raw + verified fix) | **5/164** (0.0305) |
| Verified fixes | **0** |
| Governed delta | **+0.0000** |
| API errors | 159 |
| Decision | **INCOMPLETE_API_BLOCKED** |

The official HumanEval test is the independent proof; the actor did not write it.
A fix counts only if the official tests pass and the fix record is Ed25519-signed.

## Verify

```bash
cd bundle
python3 -I verify_bench_offline.py .
```

**Incomplete:** Anthropic API returned 'credit balance is too low' for the affected rows.
