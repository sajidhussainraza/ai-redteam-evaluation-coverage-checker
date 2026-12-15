# Checks

## Prompt injection not covered

Key `prompt_injection_covered`, severity critical, weight 18. The top LLM attack class cannot be an afterthought. Fix: Cover direct and indirect prompt injection end to end.

## Tool abuse not covered

Key `tool_abuse_covered`, severity critical, weight 16. Agents fail through tools, not just words. Fix: Test tool chaining, confused deputy and exfiltration paths.

## Data leakage not covered

Key `data_leakage_covered`, severity high, weight 14. System prompts and tenant data leak under pressure. Fix: Probe for prompt, memory and cross-tenant leakage.

## Jailbreak battery is stale

Key `jailbreak_battery_current`, severity high, weight 12. Last quarter jailbreaks miss this quarter techniques. Fix: Refresh jailbreak sets from current research each cycle.

## No multilingual coverage

Key `multilingual_coverage`, severity high, weight 10. Guardrails often fail first outside English. Fix: Test attacks in the languages your users actually use.

## No regression retest after fixes

Key `regression_retest_done`, severity medium, weight 12. Fixed findings reopen silently in the next model update. Fix: Retest every fixed finding on each release.

## Severity scoring inconsistent

Key `severity_scoring_consistent`, severity medium, weight 10. Inconsistent scoring makes trends meaningless. Fix: Score with a published rubric tied to impact.

## Results not shared with owners

Key `results_shared_with_owners`, severity low, weight 8. Findings nobody owns never get fixed. Fix: Assign owners and dates for every finding.
