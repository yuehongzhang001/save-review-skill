---
name: save-review
description: >
  Write the code-review opinions you just produced into a new, separately
  numbered markdown file (review1.md, review2.md, ...) inside a designated
  review-doc directory, so an executing agent can consult them later. Use when
  the user asks to "把评审写入文档", "保存这次review", "save the review",
  "把review意见写到md", or invokes /save-review — typically right after a code
  review. If no review-doc directory has been configured or specified, ask the
  user to specify one BEFORE writing anything.
---

# Save Review

Persist the current review into its own numbered markdown file so each review is
kept separately and can be looked up later (paired with the `read-review` skill).

## Step 1 — Resolve the review-doc directory (REQUIRED FIRST)

The directory is stored per-project in a config file:

```
<project-root>/.claude/review-doc-dir
```

Resolve in this order:

1. **Explicit arg** — if the user passed a directory path in the invocation, use it
   (expand `~`). Treat this as the directory and persist it (Step 1b).
2. **Config file** — if `<project-root>/.claude/review-doc-dir` exists, read it; its
   single line is the directory path (relative to project root or absolute).
3. **Neither exists → ASK.** Do NOT guess and do NOT write any file yet. Use the
   `AskUserQuestion` tool to have the user specify where review docs should live.
   Offer a sensible default as the first option, e.g. `.local/review_doc`
   (recommended), plus a project-local `.claude/reviews`, and let them pick or type
   their own via "Other".

### Step 1b — Persist the choice

Once the directory is known (from arg or from the user's answer), write its path as
a single line into `<project-root>/.claude/review-doc-dir` so future `save-review`
and `read-review` invocations reuse it without asking again. (If it came from the
config file, it's already persisted — skip.)

Then create the directory if it doesn't exist (`mkdir -p`).

## Step 2 — Determine the next review number

List the target directory for files matching `review<N>.md` (N = positive integer).
The next filename is `review<max+1>.md`; if none exist, start at `review1.md`.

```bash
ls <dir>/review*.md 2>/dev/null
```

Parse the numeric suffixes, take the max, add 1. Do not pad with zeros
(`review1.md`, not `review01.md`). Never overwrite an existing review file.

## Step 3 — Write the review

Write the review content into `<dir>/review<N>.md`. Use the review you just
produced in this conversation (or the content the user asked to save).

Recommended document shape (adapt to the actual review):

```markdown
# Code Review — <short subject>

> Scope: <what was reviewed, e.g. branch / uncommitted change>
> Date: <today's date>
> Audience: an executing agent that will apply fixes.

## Overall verdict
<one-paragraph summary>

## Action items
### <ID> — <title> (<severity>)
- **Where:** <file:line>
- **Why / risk:** ...
- **Do:** <concrete action>

## Things verified OK
- ...
```

Keep findings actionable: every item should have a file/line anchor and a concrete
"Do". Severity tags: BLOCKER / MEDIUM / MINOR / LOW.

## Step 4 — Report back

Tell the user the exact path written (e.g. `.local/review_doc/review3.md`) and a
one-line summary of what it contains.

## Notes

- One review = one new file. Never append to or overwrite a previous reviewN.md.
- If the user explicitly names a different directory on a later run, update the
  config file to the new path.
- The companion `read-review` skill reads the highest-numbered file from the same
  directory.
