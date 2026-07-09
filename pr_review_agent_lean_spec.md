# Auto PR Review Agent — Lean Build Spec (3-hour version)

**Goal:** Get a working PR review bot live today. No queues, no multi-node graphs, no vector DB. One script, one LLM call per PR, triggered by GitHub Actions.

---

## Architecture (single script)

```
GitHub Action (on PR open/sync)
   → checkout diff
   → run linter (ruff/eslint, whatever fits repo)
   → build one prompt (diff + lint output)
   → one Claude API call → structured JSON findings
   → post findings as PR comments via GitHub API
```

No webhook server. No worker/queue. GitHub Actions *is* the infra — it already gives you the trigger, the compute, and the auth token (`GITHUB_TOKEN`) for free.

---

## Files you need (4 total)

```
.github/workflows/pr-review.yml   # trigger
review_agent.py                   # the whole agent
requirements.txt                  # anthropic, requests, unidiff
README.md                         # 5 lines, optional
```

---

## 1. Workflow trigger

```yaml
name: PR Review Agent
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: pip install ruff  # or eslint setup, per repo language
      - run: python review_agent.py
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          PR_NUMBER: ${{ github.event.pull_request.number }}
          REPO: ${{ github.repository }}
```

---

## 2. `review_agent.py` — logic outline (this is what you hand to the coding agent)

Keep it to **5 functions, no classes, no framework**:

```python
def get_diff() -> str:
    # git diff origin/main...HEAD  (subprocess call)
    ...

def run_linter(changed_files: list[str]) -> str:
    # subprocess: ruff check --output-format=json <files>
    # return raw JSON string, truncate to ~2000 tokens if huge
    ...

def build_prompt(diff: str, lint_output: str) -> str:
    # single prompt: instruct Claude to return ONLY JSON list of findings
    # {file, line, severity, message}
    # keep prompt short — inject diff + lint output, nothing else
    ...

def call_claude(prompt: str) -> list[dict]:
    # one API call, model="claude-sonnet-4-6", parse JSON response
    ...

def post_comments(findings: list[dict]):
    # GitHub REST API: POST /repos/{repo}/pulls/{pr}/reviews
    # single batched call, not one comment at a time
    ...

if __name__ == "__main__":
    diff = get_diff()
    lint = run_linter(changed_files_from(diff))
    prompt = build_prompt(diff, lint)
    findings = call_claude(prompt)
    post_comments(findings)
```

That's the entire agent. No LangGraph, no self-critique loop, no chunking logic — for a 3-hour build, one well-instructed prompt covering the whole diff is good enough; add multi-node reasoning later only if quality demands it.

---

## 3. Prompt template (keep this tight — every token here is a token you pay for on every PR)

```
You are reviewing a GitHub pull request diff for bugs and code quality issues.

Diff:
{diff}

Linter output (ruff):
{lint_output}

Return ONLY a JSON array, no prose, no markdown fences. Each item:
{"file": str, "line": int, "severity": "blocking"|"should-fix"|"nit", "message": str}

Focus on: logic errors, unhandled exceptions, unclear naming, obvious bugs.
Skip anything already flagged by the linter above — don't repeat it.
Max 10 findings. If nothing significant, return [].
```

---

## 4. Posting the review (GitHub API call)

```python
import requests

def post_comments(findings, repo, pr_number, commit_sha, token):
    url = f"https://api.github.com/repos/{repo}/pulls/{pr_number}/reviews"
    comments = [
        {"path": f["file"], "line": f["line"], "body": f"**{f['severity']}**: {f['message']}"}
        for f in findings
    ]
    body = {
        "commit_id": commit_sha,
        "event": "COMMENT",
        "body": f"Auto-review found {len(findings)} item(s).",
        "comments": comments,
    }
    requests.post(url, json=body, headers={"Authorization": f"token {token}"})
```

---

## What's deliberately cut (add later if needed)

| Cut for v1 | Why |
|---|---|
| LangGraph multi-node review | One prompt is enough for a first pass; adds complexity + tokens for marginal gain right now |
| Webhook server / queue | GitHub Actions already triggers and runs compute — no infra to host |
| Self-critique / cross-file check | Costs a 2nd+ LLM call per PR; skip until you see false positives in practice |
| Vector DB / repo-convention RAG | Not needed for bug/quality catching, only for style-consistency — later |
| Per-file chunking | Most PR diffs fit in one context window; only chunk if you hit token limits |
| Confidence scoring / dedup logic | Cap findings at 10 and instruct the prompt to skip linter-duplicates — good enough |

---

## Build order (fits in 3 hours)

1. **(20 min)** Write `requirements.txt`, workflow YAML, wire up secrets in repo settings.
2. **(40 min)** `get_diff()` + `run_linter()` — get raw diff and lint JSON printing correctly locally.
3. **(40 min)** `build_prompt()` + `call_claude()` — test with a real diff, tune prompt until JSON output is clean.
4. **(40 min)** `post_comments()` — wire to GitHub API, test on a real PR in a scratch repo.
5. **(40 min)** buffer — edge cases (empty diff, huge diff, no findings, malformed JSON from LLM — wrap `json.loads` in try/except and fall back to posting nothing rather than crashing).

---

## One-line brief for your coding agent

> "Build `review_agent.py` with these 5 functions exactly as outlined below — no extra abstraction, no classes, no framework beyond `requests` and `anthropic`. Keep the prompt in section 3 as-is."
