---
name: gh-pr-review
description: "Post GitHub PR reviews with inline comments via `gh api`, or GitLab MR reviews with inline diff comments via `glab api`. Handles JSON construction, line validation, multi-line comments, error recovery, and atomic review submission. Auto-detects platform from git remote."
---

# Code Review Posting — GitHub & GitLab

Post pull request / merge request reviews with inline code comments using `gh` (GitHub) or `glab` (GitLab).

## Prerequisites

- **GitHub**: `gh` CLI installed and authenticated (`gh auth status`)
- **GitLab**: `glab` CLI installed and authenticated (`glab auth status`)
- Must be run from within a git repository with a remote
- The PR/MR must exist and the authenticated user must have review/comment permissions

## Step 0: Detect Platform

Determine whether the repository is hosted on GitHub or GitLab:

```bash
REMOTE_URL=$(git remote get-url origin 2>/dev/null)
if echo "$REMOTE_URL" | grep -qi "github"; then
  PLATFORM="github"
elif echo "$REMOTE_URL" | grep -qi "gitlab"; then
  PLATFORM="gitlab"
else
  # Fallback: try both CLIs
  if gh repo view --json name >/dev/null 2>&1; then
    PLATFORM="github"
  elif glab repo view >/dev/null 2>&1; then
    PLATFORM="gitlab"
  else
    echo "ERROR: Could not detect platform" >&2
    exit 1
  fi
fi
```

Then follow the platform-specific section below.

---

# GitHub (gh)

## Quick Reference

```bash
gh api --method POST /repos/{owner}/{repo}/pulls/{pr_number}/reviews --input - <<'EOF'
{
  "event": "REQUEST_CHANGES",
  "body": "Review summary here",
  "comments": [
    {
      "path": "src/app.rb",
      "line": 42,
      "side": "RIGHT",
      "body": "This is an inline comment on line 42"
    }
  ]
}
EOF
```

## GitHub Step-by-Step

### Step 1: Get Repository Info

```bash
gh repo view --json owner,name --jq '"\(.owner.login)/\(.name)"'
```

### Step 2: Build the Review JSON

The review has three parts: **event**, **body**, and **comments**.

**Event** — must be one of:
- `"APPROVE"` — approve the PR
- `"REQUEST_CHANGES"` — request changes (requires at least a body or one comment)
- `"COMMENT"` — neutral comment (neither approves nor blocks)

**Body** — the top-level review summary. Markdown supported. Newlines must be escaped as `\n` in the JSON string.

**Comments Array** — each comment attaches to a specific line in the diff:

Single-line comment:
```json
{
  "path": "relative/path/to/file.rb",
  "line": 42,
  "side": "RIGHT",
  "body": "Comment text here. Markdown supported."
}
```

Multi-line comment (highlights a range):
```json
{
  "path": "relative/path/to/file.rb",
  "start_line": 38,
  "start_side": "RIGHT",
  "line": 42,
  "side": "RIGHT",
  "body": "This comment covers lines 38-42."
}
```

**Field reference:**

| Field | Required | Description |
|-------|----------|-------------|
| `path` | Yes | File path relative to repo root (must match the diff exactly) |
| `line` | Yes | Line number on the new side (RIGHT) of the diff. For multi-line, this is the END line. |
| `side` | Yes | Always `"RIGHT"` for new-side comments |
| `body` | Yes | Comment text (Markdown supported) |
| `start_line` | Multi-line only | First line of the range |
| `start_side` | Multi-line only | Always `"RIGHT"` |

### Step 3: Validate Lines Against the Diff

**This is critical.** GitHub returns HTTP 422 if any comment references a line not present in the diff context.

```bash
git diff <base_branch>...HEAD
```

Parse the diff hunks. For each `@@ -a,b +c,d @@` hunk, the new-side lines `c` through `c+d-1` are valid targets. Only lines that appear in the diff output (added lines `+`, context lines ` `, or the hunk range) can receive inline comments.

**A line that exists in the file but is NOT shown in the diff cannot receive an inline comment.** Move those findings into the review body instead.

### Step 4: Escape JSON Properly

**Recommended approach:** Build the JSON payload using `jq`:

```bash
jq -n \
  --arg event "REQUEST_CHANGES" \
  --arg body "$(printf '%s\n' "## Review Summary" "" "Found 3 issues.")" \
  --argjson comments "$COMMENTS_JSON" \
  '{event: $event, body: $body, comments: $comments}' \
| gh api --method POST /repos/{owner}/{repo}/pulls/{pr_number}/reviews --input -
```

Or write to a temp file:

```bash
PAYLOAD=$(mktemp)
cat > "$PAYLOAD" << 'REVIEW_JSON'
{ ... }
REVIEW_JSON
gh api --method POST /repos/{owner}/{repo}/pulls/{pr_number}/reviews --input "$PAYLOAD"
rm "$PAYLOAD"
```

### Step 5: Handle Errors

**422 Unprocessable Entity** — a comment references a line not in the diff.

Recovery:
1. Remove the offending comment(s) from the `comments` array
2. Move those findings into the review `body` under "Findings Outside Diff Context"
3. Retry the API call
4. If it still fails, fall back to body-only review (empty `comments` array)

**403 Forbidden** — user lacks review permissions. Check: `gh api /repos/{owner}/{repo}/collaborators/{username}/permission --jq '.permission'`

**404 Not Found** — wrong PR number or repo path. Verify: `gh pr view {pr_number} --json number,title`

### GitHub Complete Example

```bash
OWNER_REPO=$(gh repo view --json owner,name --jq '"\(.owner.login)/\(.name)"')
PR_NUMBER=42

gh api --method POST \
  "/repos/${OWNER_REPO}/pulls/${PR_NUMBER}/reviews" \
  --input - <<'EOF'
{
  "event": "REQUEST_CHANGES",
  "body": "## PR Review\n\n**Verdict: REQUEST_CHANGES** | Confidence: HIGH\n\n### Summary\nFound a SQL injection vulnerability in the search endpoint.",
  "comments": [
    {
      "path": "app/controllers/search_controller.rb",
      "line": 23,
      "side": "RIGHT",
      "body": "**[critical]** SQL injection: user input is interpolated directly into the query.\n\n**Suggestion:** Use parameterized queries.\n\n_From: security_"
    }
  ]
}
EOF
```

---

# GitLab (glab)

GitLab has a fundamentally different review model than GitHub:

- **No atomic "create review" endpoint.** There is no single API call that posts a review with multiple inline comments.
- **Each inline diff comment is a separate API call** via the Discussions API.
- **The review summary** is posted as a separate MR note.
- **Diff comments require SHA references** (`base_sha`, `start_sha`, `head_sha`) from the MR diff versions.

This means posting a GitLab review requires N+1 API calls: one per inline comment + one for the summary note.

## GitLab Step-by-Step

### Step 1: Get MR Info and Diff SHAs

Get the MR IID (GitLab uses IID, not ID, for MR-scoped operations):

```bash
# Get MR details — glab uses :id placeholder for the project
MR_IID=42
glab api "projects/:id/merge_requests/${MR_IID}" | jq '{
  iid: .iid,
  diff_refs: .diff_refs,
  title: .title,
  web_url: .web_url
}'
```

The `diff_refs` object contains the three SHAs you need for positioning inline comments:

```json
{
  "diff_refs": {
    "base_sha": "b5d6e7b1...",
    "head_sha": "4803c71e...",
    "start_sha": "7c9c2ead..."
  }
}
```

Extract them:

```bash
DIFF_REFS=$(glab api "projects/:id/merge_requests/${MR_IID}" | jq -r '.diff_refs')
BASE_SHA=$(echo "$DIFF_REFS" | jq -r '.base_sha')
HEAD_SHA=$(echo "$DIFF_REFS" | jq -r '.head_sha')
START_SHA=$(echo "$DIFF_REFS" | jq -r '.start_sha')
```

### Step 2: Post Inline Diff Comments

Each inline comment is a discussion thread created via:

```
POST /projects/:id/merge_requests/:merge_request_iid/discussions
```

**Single-line comment on a new (added/modified) line:**

```bash
glab api --method POST "projects/:id/merge_requests/${MR_IID}/discussions" \
  -f "body=**[critical]** SQL injection vulnerability here." \
  -f "position[position_type]=text" \
  -f "position[base_sha]=${BASE_SHA}" \
  -f "position[head_sha]=${HEAD_SHA}" \
  -f "position[start_sha]=${START_SHA}" \
  -f "position[old_path]=app/controllers/search_controller.rb" \
  -f "position[new_path]=app/controllers/search_controller.rb" \
  -f "position[new_line]=23"
```

**Single-line comment on an old (removed) line:**

```bash
  -f "position[old_line]=23"
  # Do NOT include position[new_line]
```

**Single-line comment on an unchanged (context) line:**

```bash
  -f "position[old_line]=23" \
  -f "position[new_line]=23"
```

**Multi-line comment (line range):**

```bash
glab api --method POST "projects/:id/merge_requests/${MR_IID}/discussions" \
  -f "body=This spans lines 10-15." \
  -f "position[position_type]=text" \
  -f "position[base_sha]=${BASE_SHA}" \
  -f "position[head_sha]=${HEAD_SHA}" \
  -f "position[start_sha]=${START_SHA}" \
  -f "position[old_path]=app/controllers/search_controller.rb" \
  -f "position[new_path]=app/controllers/search_controller.rb" \
  -f "position[new_line]=15" \
  -f "position[line_range][start][line_code]=" \
  -f "position[line_range][start][type]=new" \
  -f "position[line_range][start][new_line]=10" \
  -f "position[line_range][end][line_code]=" \
  -f "position[line_range][end][type]=new" \
  -f "position[line_range][end][new_line]=15"
```

**Field reference for position:**

| Field | Required | Description |
|-------|----------|-------------|
| `position[position_type]` | Yes | Always `"text"` for code comments |
| `position[base_sha]` | Yes | Base commit SHA (from `diff_refs`) |
| `position[head_sha]` | Yes | HEAD commit SHA (from `diff_refs`) |
| `position[start_sha]` | Yes | Start commit SHA (from `diff_refs`) |
| `position[old_path]` | Yes | File path before the change |
| `position[new_path]` | Yes | File path after the change (same as old_path unless renamed) |
| `position[new_line]` | For new/context lines | Line number on the new side |
| `position[old_line]` | For old/context lines | Line number on the old side |
| `position[line_range]` | Multi-line only | Start/end range object |

**Important**: For comments on added lines, provide ONLY `new_line`. For removed lines, provide ONLY `old_line`. For context (unchanged) lines, provide BOTH.

### Step 3: Post the Review Summary

After posting all inline comments, post the summary as a regular MR note:

```bash
glab api --method POST "projects/:id/merge_requests/${MR_IID}/notes" \
  --input - <<'EOF'
{
  "body": "## MR Review\n\n**Verdict: REQUEST_CHANGES** | Confidence: HIGH\n\n### Summary\nFound a SQL injection vulnerability in the search endpoint.\n\n### Specialist Verdicts\n| Lens | Verdict | Confidence | Findings |\n|------|---------|------------|----------|\n| security | REQUEST_CHANGES | HIGH | 1 |"
}
EOF
```

Alternatively, use `-f` for simpler bodies:

```bash
glab mr note ${MR_IID} -m "## MR Review

**Verdict: REQUEST_CHANGES** | Confidence: HIGH

### Summary
Found a SQL injection vulnerability."
```

### Step 4: Validate Lines Against the Diff

Same principle as GitHub — comments on lines not in the diff will fail. GitLab returns 400 Bad Request with:

```json
{
  "message": {
    "base": ["is not a valid SHA"],
    "position": ["is invalid"]
  }
}
```

Or for lines outside the diff:

```json
{
  "error": "Note {:type=>\"DiffNote\"} is invalid: Position is invalid"
}
```

Validate using:

```bash
git diff <base_branch>...HEAD
```

### Step 5: Handle Errors

**400 Bad Request / "Position is invalid"** — the line is not in the diff, or the SHAs are wrong.

Recovery:
1. Verify the SHAs match the current MR version (re-fetch `diff_refs` if needed)
2. If the line is not in the diff, skip it — move the finding to the summary note
3. Continue posting remaining comments (each is independent)

**403 Forbidden** — user lacks comment permissions on the project.

**404 Not Found** — wrong MR IID or project path.

**Key difference from GitHub**: Since each comment is a separate API call, one failing comment does NOT prevent the others from posting. Post all comments in sequence, collect failures, and include failed findings in the summary note.

### GitLab Complete Example

```bash
MR_IID=42

# 1. Get diff SHAs
DIFF_REFS=$(glab api "projects/:id/merge_requests/${MR_IID}" | jq '.diff_refs')
BASE_SHA=$(echo "$DIFF_REFS" | jq -r '.base_sha')
HEAD_SHA=$(echo "$DIFF_REFS" | jq -r '.head_sha')
START_SHA=$(echo "$DIFF_REFS" | jq -r '.start_sha')

# 2. Post inline comment
glab api --method POST "projects/:id/merge_requests/${MR_IID}/discussions" \
  -f "body=**[critical]** SQL injection: user input interpolated into query.\n\n**Suggestion:** Use parameterized queries.\n\n_From: security_" \
  -f "position[position_type]=text" \
  -f "position[base_sha]=${BASE_SHA}" \
  -f "position[head_sha]=${HEAD_SHA}" \
  -f "position[start_sha]=${START_SHA}" \
  -f "position[old_path]=app/controllers/search_controller.rb" \
  -f "position[new_path]=app/controllers/search_controller.rb" \
  -f "position[new_line]=23"

# 3. Post summary note
glab mr note ${MR_IID} -m "## MR Review

**Verdict: REQUEST_CHANGES** | Confidence: HIGH

### Summary
Found a SQL injection vulnerability in the search endpoint.

### Specialist Verdicts
| Lens | Verdict | Confidence | Findings |
|------|---------|------------|----------|
| security | REQUEST_CHANGES | HIGH | 1 |"
```

---

# Platform Comparison

| Feature | GitHub (`gh`) | GitLab (`glab`) |
|---------|--------------|-----------------|
| **Atomic review** | Yes — single POST with all comments | No — N+1 calls (1 per comment + 1 summary) |
| **Inline comments** | `line` + `side: "RIGHT"` | `position` hash with SHAs + `new_line`/`old_line` |
| **SHAs required** | No | Yes — `base_sha`, `head_sha`, `start_sha` from `diff_refs` |
| **Multi-line** | `start_line` + `line` | `line_range` with start/end objects |
| **Review verdict** | `event: "APPROVE"/"REQUEST_CHANGES"` | No native verdict — post as note text |
| **Error on bad line** | 422 — entire review rejected | 400 — only that comment fails |
| **Error recovery** | Remove bad comments, retry whole review | Skip failed comment, continue with rest |
| **Project reference** | `{owner}/{repo}` from `gh repo view` | `:id` placeholder auto-resolves, or URL-encoded path |
| **Rate limits** | ~5000/hour authenticated | Varies by instance (typically 300-2000/min) |

## Tips

- **Use `jq` for complex payloads**: If your review body or comment bodies contain dynamic content with special characters, pipe through `jq` rather than hand-escaping.
- **`COMMENT` vs `APPROVE`/`REQUEST_CHANGES` (GitHub only)**: Use `COMMENT` for informational reviews. GitLab has no equivalent — all reviews are effectively comments.
- **GitLab approval**: To also approve, call `glab mr approve ${MR_IID}` after posting the review. To unapprove: `glab mr revoke ${MR_IID}`.
- **Draft MRs/PRs**: You can review drafts on both platforms. The review will be visible but won't affect merge status.
- **No MR/PR number?**: If you don't have a number (e.g., reviewing pre-MR), output the review as formatted text to stdout instead of calling the API.
- **GitLab `old_path` vs `new_path`**: For renamed files, `old_path` is the path before the MR and `new_path` is the path after. For non-renamed files, they are identical. Get both from `git diff --stat` or the MR changes API.
