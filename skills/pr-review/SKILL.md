---
name: pr-review
description: >
  Pull-request review that verifies every claim against the code before
  asserting it, proves numeric findings with a runnable dry run, and triages
  what is worth raising. Use when the user asks to review a pull request by
  number, URL, or branch with an open PR, or says "review #N", "what's wrong
  with this PR", "is this mergeable", or casually "take a look at 414?". For
  an uncommitted local diff with no PR, leave it to the harness's own code
  review command. Posts findings to GitHub only when the user asks for that.
---

# PR Review

Prove each finding in the code rather than matching familiar patterns. An untraced finding is a guess, and a guess costs the author more time than saying nothing.

**Tradeoff:** This biases toward fewer, verified findings over broad coverage. If the user wants a quick skim, give one and say that is what it is.

## 1. Ground First

**Read the intent before the diff. Read the PR without touching the tree.**

- If given a ticket or spec link, read it first. The diff shows what the code does; only the spec says what it was meant to do.
- Read the PR description and commit messages. Authors state tradeoffs there and sometimes admit what was deferred.
- Fetch as a ref, not a checkout: `git fetch origin pull/<N>/head:pr-<N>`. Avoid `gh pr checkout`, which mutates a tree that may hold uncommitted work. Mention the ref afterwards so it can be deleted.
- Look at source and tests separately. Put attention where the logic concentrates.
- Keep the review scoped to the requested repositories and traced dependencies. A nearby folder or shared domain terminology does not establish relevance.

No spec is fine. Review the diff on its own terms.

## 2. Verify Before Asserting

**The spec, the commit message, and the variable name tell you intent. Only the code tells you behavior.**

Every plausible finding gets checked, and a real share will not survive. Four that did not, from one review:

- "This path is probably unreachable" → the loop reset the variable unconditionally. Reachable, and the finding was backwards.
- "This bug is latent" → an endpoint called it directly. Live, not latent.
- "This endpoint is missing auth" → sibling endpoints used the same framework default. Not a finding.
- "This field feeds the checker" → the spec said so; nothing read it.

Before describing what a change breaks:
- Find the caller and read it. A field nothing reads cannot break anything.
- For stateful findings, replay the smallest realistic example through the PR's callers in production order. Include the initial stored state and the event that changes it, such as delayed input, a rerun, or a state change between read and write. Use the real functions with an in-memory store or mocks when services are unavailable, and report what the dry run exercised.
- Read back every line range you cite. Wrong line numbers make an author distrust the rest of the review.
- Check CI, then check what green means. A suite can pass while never reaching the changed paths, and a test can assert the wrong value.
- Trace missing values and explicit zero separately through selection, validation, and downstream callers. Write the exact field names and values in the example; `None` and `0` can produce different conditions and request states.
- For bundled records, verify ingest order and the selection query. A stored value may never reach the consumer if another record wins. Any proposed fallback must account for stale evidence.
- Trace configuration and input through their consumers before claiming a runtime effect. Distinguish what validation accepted from what later operations did. State the limits of isolated probes.

When verification contradicts something you already said, correct it in one sentence and move on.

## 3. Prove Numbers By Running Them

**Do not reason about arithmetic in prose. Run it.**

- Write the few lines and run them. That is how you find out you were wrong before the author does.
- Choose inputs that make the right answer obvious. A boundary at the exact midpoint forces a symmetric result, so any asymmetry is the code's doing rather than the input's.
- Give a worked example the reader can check in their head.

## 4. Defect vs Decision

**Do not prescribe a fix when the code cannot tell you which behavior was intended.**

Some findings are bugs. Others are places where two behaviors are both defensible. For the second kind, use a **Question** block instead of **Suggestion**: ask which outcome is intended and explain the consequence of each. Do not disguise a preferred implementation as a domain question.

An acknowledged breaking change may still deserve clarification about its operational consequences, but is not automatically an accidental defect. When one comment includes a verified bug and a separate domain choice, give the bug a suggestion and the choice a question.

A confident wrong fix is worse than a clear question, and the author may know a domain constraint you do not.

## 5. Triage and Report

Rank verified findings by impact. Give each finding a bold claim, a short explanation of what causes it and why it matters, a worked example, and a **Suggestion**. Use **Question** for a decision the author needs to clarify.

Base the review recommendation on merge impact. Recommend **Changes Requested** when a finding needs to be addressed before merge. If all findings can be addressed after merge, recommend **Approve** and identify those comments as non-blocking.

Include enough detail for the author to reproduce the example and check the result. Show the relevant starting state and inputs, what actually happened, and what should happen. Include intermediate steps when they explain the outcome. Use a table for sequential events or whenever it makes the example clearer. Use a short paragraph or bullets when those are easier to read.

```markdown
**Pagination skips the first item on page two.**

- The second page starts at index 3 when the page size is 2.
- An item disappears from the results.

**Worked example**

| Step | Input | Actual result | Expected result |
| --- | --- | --- | --- |
| Page 1 | [A, B, C, D], size 2 | [A, B] | [A, B] |
| Page 2 | Same input and size | [D] | [C, D] |

**Suggestion**

- Start page two at index 2. Add a test that checks consecutive pages for missing items.
```

## 6. Post Only When Asked

Return a written summary by default. A request to draft or post findings authorizes a pending review. An explicit request to submit a review or request changes authorizes submitting with the requested GitHub disposition. Preserve any unrelated pending comments and confirm their inclusion before publishing them.

Before posting, check the PR head and the viewer's pending review. Anchor on the live GitHub diff hunks (`gh api repos/.../pulls/<N>/files`). Include the verified commit ID when creating the pending review.

- No pending review yet: REST `POST /pulls/<N>/reviews` with `commit_id` and `comments`, omit `event`. That creates `PENDING`.
- A pending review already exists: GitHub allows one per user per PR, and REST returns 422. Append with GraphQL `addPullRequestReviewThread` against its id.
- Read pending drafts: list reviews to find the user's `PENDING` review, then query its `comments` through GraphQL, including bodies, paths, lines, and pagination. Verify drafts against the current PR head before editing.
- Edit a pending comment: GraphQL `updatePullRequestReviewComment`. REST `PATCH /pulls/comments/<id>` 404s on pending comments; they also do not appear in `GET /pulls/<N>/comments`.
- Comments must anchor inside a diff hunk. Outside one they fail silently or degrade to file-level. Check hunk ranges before choosing anchors.
- Keep internal priority labels out of comment bodies. Severity ranking is for the summary, not the author's inbox.
- Read every affected comment back and compare its body and anchor with the intended result. For draft requests, verify the review remains `PENDING`.
- For an authorized submission, verify the saved comments and head before submitting the pending review through REST `POST /pulls/<N>/reviews/<review_id>/events` with the requested event, such as `REQUEST_CHANGES`. Read back the state and comment anchors after submission and return the review link. After an uncertain write, read the review state before retrying.

Scope covers review, reporting, and authorized GitHub review actions.
