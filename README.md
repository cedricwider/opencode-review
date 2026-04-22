# opencode-review — Multi-Agent Code Review Configuration

Personal [OpenCode](https://opencode.ai) configuration for automated pull request reviews using a multi-specialist orchestrator pattern.

## Architecture

The review system uses an **orchestrator + specialist fan-out** model:

1. `pr-reviewer-orchestrator` gathers PR context, selects relevant lenses, and dispatches specialist agents **in parallel**
2. Each specialist reviews the diff through a single focused lens and returns a structured JSON report
3. The orchestrator synthesises findings, deduplicates, resolves conflicts, and posts an inline GitHub PR review

```
pr-reviewer-orchestrator
├── pr-review-design        → Is this the right solution?
├── pr-review-solid         → Are SOLID principles respected?
├── pr-review-security      → Any OWASP Top 10 vulnerabilities?
├── pr-review-consistency   → Does this fit the existing codebase?
└── pr-review-testing       → Are the changes adequately tested?
```

Each specialist is activated conditionally based on what changed — not all lenses run on every PR.

## Structured Output

Each specialist returns a JSON object:

```json
{
  "lens": "security",
  "verdict": "REQUEST_CHANGES",
  "confidence": "HIGH",
  "summary": "...",
  "findings": [
    {
      "severity": "critical",
      "path": "src/api/users.ts",
      "line": 42,
      "end_line": null,
      "description": "...",
      "suggestion": "...",
      "rationale": "...",
      "references": ["https://owasp.org/..."]
    }
  ],
  "positive": ["..."],
  "out_of_scope": ["..."]
}
```

## Posting

The orchestrator uses the `gh-pr-review` skill to post the final review directly as a GitHub (or GitLab) inline PR review — with inline diff comments, line validation, and 422 error recovery built in.

If no PR number is provided, the review is printed to stdout instead.

## Installation

Prompts live in `~/.config/opencode/prompts/` and the skill in `~/.config/opencode/skills/gh-pr-review/`.

Recommended: symlink the directories so this repo stays the single source of truth.

```bash
# Prompts
for f in prompts/*.md; do
  ln -sf "$(pwd)/$f" ~/.config/opencode/prompts/$(basename $f)
done

# Skill
ln -sf "$(pwd)/skills/gh-pr-review" ~/.config/opencode/skills/gh-pr-review
```

## Usage

From within a git repo, open OpenCode and run with the orchestrator prompt:

```
/pr-reviewer-orchestrator
Review the current branch against main. PR #42.
```

Or non-interactively:

```bash
opencode run --prompt pr-reviewer-orchestrator "Review the current branch against main. PR #42."
```

## Comparison to Single-Agent Approaches

| | Single-agent | This setup |
|---|---|---|
| Lenses | One generalised reviewer | 5 independent specialists |
| Parallelism | Sequential | Parallel fan-out |
| Output | Text | Structured JSON per lens |
| Posting | Manual | Automated inline PR review |
| Conflict resolution | N/A | Explicit orchestrator synthesis |
| Activation | Always full | Conditional per lens |
