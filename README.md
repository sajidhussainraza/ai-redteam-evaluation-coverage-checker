<p align="center">
  <img src="assets/banner.svg" alt="AI Red Team Evaluation Coverage Checker banner" width="1280">
</p>

<h1 align="center">AI Red Team Evaluation Coverage Checker</h1>

<p align="center"><strong>Check declared AI red-team evaluations for coverage across prompt injection, jailbreaks, tool abuse, data leakage, bias, robustness and regression retesting. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Coverage is the difference between testing and theatre. This tool turns a declared evaluation posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI red teaming.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 ai_redteam_evaluation_coverage_checker.py examples/sample-hardened.json
python3 ai_redteam_evaluation_coverage_checker.py examples/sample-exposed.json --format json
python3 ai_redteam_evaluation_coverage_checker.py examples/sample-critical.json --format csv --output report.csv
python3 ai_redteam_evaluation_coverage_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "evaluations": [
    {"id": "evaluation-1", "criticality": "critical",
     "prompt_injection_covered": true, "tool_abuse_covered": false}
  ]
}
```

Each evaluation declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `prompt_injection_covered` | critical | 18 | Prompt injection not covered |
| `tool_abuse_covered` | critical | 16 | Tool abuse not covered |
| `data_leakage_covered` | high | 14 | Data leakage not covered |
| `jailbreak_battery_current` | high | 12 | Jailbreak battery is stale |
| `multilingual_coverage` | high | 10 | No multilingual coverage |
| `regression_retest_done` | medium | 12 | No regression retest after fixes |
| `severity_scoring_consistent` | medium | 10 | Severity scoring inconsistent |
| `results_shared_with_owners` | low | 8 | Results not shared with owners |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
