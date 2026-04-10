# gh-pri

A `gh` CLI extension for reading, filtering, resolving, and responding to PR review threads.

## Why this exists

The `gh` CLI has no access to inline code review threads — the comments reviewers leave on specific lines in a diff. `gh pr view --comments` shows top-level PR comments, but the line-level review threads are only available through the GraphQL API via the `reviewThreads` connection. There's also no way to resolve, reply to, or add new inline comments from the terminal; those are web UI actions with no `gh` equivalent.

`gh pri` fills these gaps: read line-level review feedback with accurate code context, filter to unresolved threads or a specific reviewer, resolve threads, reply to existing conversations, and add new inline comments — all from the terminal instead of hand-rolled GraphQL.

## Features

- **Accurate code context** — each comment is shown alongside the code the reviewer was actually looking at, even if the branch has been rebased or force-pushed since the review. See [how code context works](#how-code-context-works) for details.
- **Filter by resolution status** (`--unresolved`) to see only actionable threads.
- **Filter by reviewer** (`--reviewer name`) to focus on one person's feedback.
- **Structured JSON output** designed for programmatic consumption. See [output format](#output-format) for details.
- **Resolve and unresolve threads** by node ID, or batch resolve/unresolve all threads on a PR with `--all`.
- **Reply to threads** to continue review conversations from the terminal.
- **Add inline comments** on specific file/line locations, submitted as a review immediately (not left pending).
- **React to comments** with emoji reactions.
- **Repository auto-detection** from git context. See [how repo detection works](#how-repo-detection-works) for details.

## Install

```
gh extension install GuyAglionby/gh-pri
```

Or from a local clone:

```
cd gh-pri
gh extension install .
```

## Usage

```
gh pri [list] [PR] [options]           # list threads (default)
gh pri resolve <thread-id> [options]    # resolve a thread
gh pri unresolve <thread-id> [options]  # unresolve a thread
gh pri reply <thread-id> --body "text"  # reply to a thread
gh pri comment <PR> --path <file> --line <n> --body "text"  # add inline comment
gh pri react <comment-id> <emoji>       # react to a comment
```

PR can be specified as a bare number (`42`), a full URL (`https://github.com/owner/repo/pull/42`), or with explicit flags (`--repo owner/repo --pr 42`). To jump to a specific thread, pass a URL with a `#discussion_r<id>` or `#r<id>` fragment. When no repo is given, it's auto-detected from git context.

### Examples

```bash
# List all threads on PR #42 (repo auto-detected)
gh pri 42

# Only unresolved threads
gh pri --unresolved 42

# Filter by reviewer
gh pri --reviewer alice 42

# From a URL with a specific comment highlighted
gh pri https://github.com/owner/repo/pull/42#discussion_r123456

# Resolve a single thread (thread_id from list output)
gh pri resolve PRT_kwDOABC123

# Resolve all threads on a PR
gh pri resolve --all --pr 42

# Unresolve all threads (e.g., to re-review after changes)
gh pri unresolve --all --pr 42

# Reply to a thread (thread_id from list output)
gh pri reply PRT_kwDOABC123 --body "Fixed in latest commit"

# Reply with body from stdin
echo "Acknowledged" | gh pri reply PRT_kwDOABC123 -F -

# Add an inline comment on a specific line
gh pri comment 42 --path src/main.py --line 15 --body "Consider error handling here"

# Multi-line comment range
gh pri comment 42 --path src/main.py --line 20 --start-line 15 --body "This block needs refactoring"

# React to a comment (comment_id from list output)
gh pri react PRRC_kwDOABC123 +1
```

### Options

| Flag | Description |
|---|---|
| `--repo <owner/repo>` | Repository (overrides auto-detection) |
| `--pr <number>` | PR number |
| `--unresolved` | Only show unresolved threads |
| `--reviewer <name>` | Filter by reviewer login |
| `--context <lines>` | Lines of code context (default: 5) |
| `--all` | Resolve/unresolve all threads on the PR |
| `-b`, `--body <text>` | Body text for reply/comment |
| `-F`, `--body-file <file>` | Read body from file (`-` for stdin) |
| `--path <file>` | File path for inline comment |
| `--line <n>` | Line number for inline comment |
| `--start-line <n>` | Start line for multi-line comment |
| `--side <LEFT\|RIGHT>` | Diff side for inline comment (default: RIGHT) |
| `--remove` | Remove a reaction instead of adding it |

## Under the hood

### How code context works

When a reviewer comments on line 42, they're commenting on line 42 *of a specific commit*. If the code changes after that, line 42 at HEAD might be completely different code. Showing the wrong context makes the comment incomprehensible — "this should return `Optional`" next to an unrelated import statement.

`gh pri` handles this with a three-tier fallback:

1. **Current threads** (code hasn't changed): retrieve the file at HEAD using `git show HEAD:<path>` and show lines around the current line number. This is the common case and gives you live, editable context.

2. **Outdated threads** (code changed since the comment): retrieve the file at the original commit using `git show <original_commit>:<path>` and show lines around the original line number. This shows the code the reviewer was actually looking at.

3. **Fallback to diff hunk**: if `git show` fails — because you're not in a clone, the commit was squashed away, or it's a shallow checkout — fall back to the `diffHunk` field from the API, which always contains the original diff context around the comment.

Each thread in the output includes a `context_source` field (`"current"`, `"original_commit"`, or `"diff_hunk"`) so the consumer knows which tier was used and can act accordingly. An agent seeing `"original_commit"` knows it needs to locate where that code moved to in the current tree before making changes.

### Output format

```json
{
  "pr_number": 42,
  "head_commit": "abc123...",
  "threads": [
    {
      "thread_id": "PRT_kwDOABC123",
      "path": "src/main.py",
      "current_line": 15,
      "original_line": 12,
      "is_resolved": false,
      "is_outdated": false,
      "original_commit": "def456...",
      "comments": [
        {
          "author": "reviewer",
          "body": "This should handle the error case",
          "created_at": "2025-01-15T10:00:00Z"
        }
      ],
      "code_context": "  13        result = process(data)\n  14        return result\n>>> 15        # missing error handling\n  16    \n  17    def helper():",
      "context_source": "current"
    }
  ]
}
```

Key fields for consumers:
- `thread_id`: GraphQL node ID, pass to `resolve`/`unresolve`/`reply`
- `comment_id`: GraphQL node ID of a comment, pass to `react`
- `is_outdated`: if true, the code has changed since this comment was made
- `context_source`: where the code context came from (`current`, `original_commit`, or `diff_hunk`)
- `comments`: full conversation chain in chronological order

### How repo detection works

`gh pri` delegates repo detection to `gh repo view`, which uses the same resolution chain as all `gh` commands: the `GH_REPO` environment variable, then `gh repo set-default`, then inference from git remotes.
