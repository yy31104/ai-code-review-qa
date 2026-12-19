# AI Code Review CLI for Python

![Python](https://img.shields.io/badge/Python-3.11%2B-3572A5?style=flat-square&labelColor=25292E)
[![CI](https://github.com/yy31104/ai-code-review-qa/actions/workflows/evals.yml/badge.svg?branch=main)](https://github.com/yy31104/ai-code-review-qa/actions/workflows/evals.yml?query=branch%3Amain)

Review a Python change before opening a pull request. The CLI reads a Git diff, checks the changed code and runs the repository’s tests. Open the HTML report to see each finding alongside the affected code, rejected suggestions and test results.

The default review runs locally without an API key. If you enable a model, the CLI [checks each suggested comment against the diff](backend/app/finding_grounding.py) and records why it rejected a suggestion.

[Run locally](#run-locally) · [Docs](#docs)

![Static report for a demo Python change introducing eval](docs/images/report-preview.png)

## How it works

1. [git_diff_reader.py](backend/app/git_diff_reader.py) reads a working-tree diff or an explicit commit range.
2. [test_runner.py](backend/app/test_runner.py) detects and runs the checkout's Python, Node.js, or .NET test command.
3. [static_review.py](backend/app/static_review.py) applies Python rules; [llm_reviewer.py](backend/app/llm_reviewer.py) selects the rule or provider path and derives risk.
4. [finding_grounding.py](backend/app/finding_grounding.py) checks proposed findings against the diff and records rejection reasons.
5. [main.py](backend/app/main.py) combines review status and test results; [report_generator.py](backend/app/report_generator.py) renders the report.

Static rules compare added constructs with removed code in the same change block to avoid reporting an existing pattern again. Optional GitHub payloads pass through a separate line-anchor check before an inline comment can be posted.

| What goes wrong | What happens | Test |
| --- | --- | --- |
| An edit touches an existing risky pattern | The rule compares the removed code before reporting it | [Static rules](tests/test_static_review.py) |
| A proposal cites a line outside the diff | Grounding rejects it and keeps the reason | [Grounding](tests/test_finding_grounding.py) |
| Provider configuration or output fails | The CLI records the failure and returns exit 2 | [CLI statuses](tests/test_main_status_matrix.py) |

## Project layout

| Path | What | Start here |
| --- | --- | --- |
| `backend/app/` | Diff reader, rules, provider adapter, report generation | [main.py](backend/app/main.py) |
| `backend/templates/` | HTML report layout | [report.html](backend/templates/report.html) |
| `tests/` | Pipeline and GitHub adapter behavior | [test_static_review.py](tests/test_static_review.py) |
| `evals/` | Synthetic cases and real-diff measurement tools | [Guide](evals/README.md) |
| `docs/` | Architecture, commands, and data handling | [Reference](docs/REFERENCE.md) |

## Run locally

Requires Git and Python 3.11+. The demo uses static mode and needs no API key.

```bash
git clone https://github.com/yy31104/ai-code-review-qa.git
cd ai-code-review-qa
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
```

Review the latest commit and open `reports/review.html` in a browser:

```bash
AI_REVIEW_MODE=static python backend/app/main.py --repo . --base HEAD~1 --head HEAD --output reports/review.html
```

The result depends on the latest commit. Documentation-only changes return `no_changes`; the report still includes test results.

Tests and offline checks take a few seconds locally:

```bash
python -m pytest -q
python evals/run_local.py --out reports/evals/results.json
python evals/render_report.py --in reports/evals/results.json --md reports/evals/summary.md --html reports/evals/summary.html
```

Provider setup, working-tree review, and GitHub payload commands are in the [reference](docs/REFERENCE.md).

## Design notes

Lexical rules keep static review local and repeatable. Comparing removed and added constructs reduces comments about code that a change merely touched; the tradeoff is narrower detection within a change block.

The provider supplies proposed findings. The pipeline owns schema validation, grounding, test results, risk, and the final review status, so the report shows where each result came from.

GitHub writes use opt-in workflow gates. Report generation and comment payload construction can be inspected locally before those gates are enabled.

## Limits

- The rules match local Python patterns. They can miss changes across files or flag a moved line. A matching quotation verifies the location. Reviewers still need to assess the proposed fix.
- In the [BugsInPy evaluation](evals/results/bugsinpy-static.md), the static rules flagged the faulty line in at most 3.2% of 438 bugs. This measures line coverage for the rule set. It gives no estimate of precision or model quality. Rule confidence is heuristic. With `AI_REVIEW_CONSISTENCY_SAMPLES`, provider confidence measures agreement across samples.
- Run against trusted checkouts: the CLI executes their detected tests on the host. Provider mode sends filenames, a character-limited diff, and the enclosing functions or classes of changed lines (capped separately) to OpenAI; see [data handling](docs/DATA_HANDLING.md).

## Docs

- [CLI reference and rule inventory](docs/REFERENCE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Evaluation guide](evals/README.md)
- [Data handling](docs/DATA_HANDLING.md)
- [Security policy](docs/SECURITY.md)
