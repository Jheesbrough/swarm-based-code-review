# GitHub posting

Part of [SPEC.md](../SPEC.md#github-poster). The hidden markers and comment
commands below are a **fixed format**: pull requests swarmreview has already
reviewed hold them, and a later review reads them back. Keep them exactly.
The visible layout is free, but people are used to it.

Every GitHub call goes through the person's `gh` (REST, and GraphQL for
threads), so comments appear under their name.

## Hidden markers

All are HTML comments. Every payload is `base64url(JSON)` of UTF-8 JSON, with
no padding.

| Marker | Where | Read back with |
| --- | --- | --- |
| `<!-- swarmreview_summary -->` | First line of the summary comment | Substring match |
| `<!-- swarmreview_reviews:{n} -->` | Second line of the summary | `<!-- swarmreview_reviews:(\d+) -->`; missing means 0 |
| `<!-- swarmreview_history:{b64} -->` | Next line, when there is history | `<!-- swarmreview_history:([A-Za-z0-9_-]+) -->` |
| `<!-- swarmreview_start:{b64} -->` | Next line, when a review has measured the change | `<!-- swarmreview_start:([A-Za-z0-9_-]+) -->` |
| `<!-- swarmreview_outside:{b64} -->` | Next line, when findings without a thread are tracked | `<!-- swarmreview_outside:([A-Za-z0-9_-]+) -->` |
| `<!-- swarmreview_withdrawn:{b64} -->` | Next line, when findings have been withdrawn | `<!-- swarmreview_withdrawn:([A-Za-z0-9_-]+) -->` |
| `<!-- swarmreview_finding:{b64} -->` | First line of each line comment | `<!-- swarmreview_finding:([A-Za-z0-9_-]+) -->` |

Each regex takes the first match.

**`swarmreview_finding`**: one object, keys in this order: `file`, `line`,
`endLine` (integer or null), `severity`, `category`, `confidence`, `title`,
`explanation`. `endLine` is written `null` for a single line; keys with no
value (a missing category) are left out; `line` 0 is written. On reading, the
entry needs string `file` and `title`; an unknown severity reads as `minor`,
an invalid confidence is dropped. The finding's line is the marker's (GitHub's
moving thread line isn't used) and its commit is the thread's first comment's
original commit.

**`swarmreview_history`**: an array of reviews, oldest first, each
`{commit, at, score, found, fixed, withdrawn, outdated, open, health?, burden?, sinceLast?, size?}`
(the [round](rounds.md#the-run-file) fields without `tree`). On reading, a
row needs a string `commit`; a non-string `at` reads as `""`, counts that
aren't finite numbers ≥ 0 read as 0, `health` is kept only within 0..100,
`burden` only ≥ 0, `sinceLast` only as an integer above 0, `size` only as
`{added, removed, files}` of whole numbers ≥ 0 with `files` above 0. The
marker holds the last 50 reviews.

**`swarmreview_start`**: one object, `{review, size, at}`: the number of the run's
first review that [measured the change](rounds.md#the-changes-size), its
size and its time. Growth is measured from it however long the run gets,
since `swarmreview_history` keeps only its last rows. When the newest trusted
summary has a `swarmreview_start`, it is copied, never worked out again. Otherwise
it is the first row with a size in the history about to be written (before
that is cut to 50), numbered as the history table numbers its rows. The
first post's history includes the checkout's rounds (below), so a start
measured in the checkout carries over. On reading it needs a valid `size`
(as above) and an integer `review` of 1 or more; a non-string `at` reads as
`""`.

**`swarmreview_outside`**: an array of findings without a thread, each with keys in
this order: `since` (ISO time first posted), `file`, `line`, `endLine`,
`severity`, `category`, `confidence`, `title`, `explanation`, `commit` (the
head it was posted at), and `offDiff: true` when its file isn't in the change.
On reading, an entry needs string `file`, `title`, `explanation` and an
integer `line`. A finding carried from one review to the next keeps its first
`since`.

**`swarmreview_withdrawn`**: an array of the findings the run withdrew, oldest
first, each with keys in this order: `file`, `line`, `endLine` (integer or
null), `title`, `reason`, and `commit` when known. On reading, an entry needs
string `file` and `title` and an integer `line`; a non-integer `endLine`
reads as null, a non-string `reason` as `""`, and a `commit` that isn't 7 to
40 hex characters is dropped. The marker holds the newest 100 (a first
guess). See [Withdrawn findings](#withdrawn-findings).

These hidden payloads are not shortened to fit a comment: what later reviews
read back is the whole record (see [Shortening](#summary-comment) for the one
exception, the oldest history rows and withdrawn entries).

## Finding ids

`S` + the first 6 hex characters of SHA-256 of `file + "\0" + title` (the raw
title). For an earlier finding, `file` is the path stored in its marker, never
a path followed through a rename, so ids people already used keep working. Two
findings with the same file and title share an id. Ids from local rounds
(`L3`) work on the pull request only from the checkout that holds the run's
mapping.

## Comment commands

A pull request comment that starts (after optional whitespace) with:

```text
/^\s*swarmreview (reply|resolve) (S[0-9a-f]{6})\b:?\s*([\s\S]*)$/i
```

- `swarmreview reply {id}: {text}` answers a finding without a thread, as a reply in
  a thread would. Empty text is ignored. The colon is optional.
- `swarmreview resolve {id}` resolves it by hand; later reviews leave it out. Text
  after it is ignored.
- Case doesn't matter; the id is read as `S` + lower-case hex.
- They count only from trusted authors (below), only for findings in the
  newest trusted summary's `swarmreview_outside`, and only when written at or after
  the finding's `since`.
- A reply is passed to the model as `{login}: {text, first 2,000 characters}`.

When swarmreview itself answers a finding without a thread (`swarmreview reply` once the run
is on the pull request), it posts `swarmreview reply {id}: {text}`.

## Who is trusted

Markers, summaries and replies count only from:

- the identity posting now (GraphQL `viewer`; logins compared lower-cased
  without `[bot]`);
- any bot account (REST `user.type` `Bot`, or GraphQL `__typename` `Bot`);
- anyone GitHub reports `admin`, `maintain` or `write` permission for
  (`GET repos/{owner}/{repo}/collaborators/{login}/permission`); when that
  can't be read, only the repository's owner.

Otherwise anyone who can comment could plant a finding for swarmreview to resolve, a
summary for it to overwrite, or a reply that gets a real finding withdrawn.

## Reading the earlier reviews back

1. **Summaries.** Page through the issue comments (100 a page). The newest
   trusted comment with `swarmreview_summary` (by update time) supplies the review
   count, history, the run's start, the findings without a thread and the
   withdrawn findings. The comment to edit is the
   last one (in list order, oldest first) with `swarmreview_summary` written by the
   identity posting now, or, when the `viewer` query fails, by a bot. Otherwise the review starts a summary of its
   own. So a review from a laptop and one from an Action keep the same
   findings, each in its own summary.
2. **Threads.** Page through review threads (GraphQL, 100 a page). Skip
   resolved threads. A thread counts when its first comment carries a
   `swarmreview_finding` marker from a trusted author; its replies from trusted
   authors are passed to the model (`{login}: {text}`, 2,000 characters each).
   Read every comment of a thread, not just the first 20.
3. **Resolving a thread yourself** takes its finding out of later reviews.
   It is not read as a withdrawal (below).

## Withdrawn findings

The summary carries every finding the run withdrew, so a later review
[doesn't raise it again](review.md#withdrawn-findings) under a new id.

What a review reads back as withdrawn, oldest first:

1. the newest trusted summary's `swarmreview_withdrawn`;
2. then the findings without a thread that someone resolved with a
   [`swarmreview resolve` comment](#comment-commands), each with the reason
   `Resolved by hand by {login}.`

One entry is kept per finding (by [id](#finding-ids)): when several entries
share an id, the last one stays, in the last one's place. An entry whose
title (trimmed, lower-cased) is the title of an earlier finding read back as
open is left out: someone reopened its thread, so it is open again and
checked as such. Titles are compared, not files, because the open finding has
the path it was found on and the entry may have the path it was renamed to.

Nothing else is read as withdrawn. In particular a resolved thread never is,
whatever its replies: resolving says the author is done with the finding, not
that it was never a problem, and a thread swarmreview resolved as fixed whose reply
failed looks the same. So a finding with a thread is withdrawn only by a
review, on a reply in the thread.

What a post writes: what it read back; then, on the first post, the findings
the branch's [rounds](rounds.md#withdrawn-findings) withdrew; then each
earlier finding this review withdrew (on its renamed path when followed), but
not one whose thread GitHub refused to resolve, which stays open. One entry
per finding again, the newest 100 kept.

## Settling earlier findings

For each earlier finding the review settles:

- **Fixed**: resolve the thread, then reply `Fixed in {head, 7 characters}: {reason}`.
- **Withdrawn**: resolve, then reply `Withdrawn: {reason}`.
- **No longer changed** (its file left the pull request): resolve, then reply
  with the reason, `The pull request no longer changes this file.`
- **Still open**: leave the thread alone and list it again in the summary.

The thread is resolved before the reply (GraphQL
`resolveReviewThread(input: {threadId})`, then REST
`POST repos/{o}/{r}/pulls/{n}/comments/{id}/replies`): a reply on a thread
that then failed to resolve would be posted again by every later review. A
finding without a thread is settled in the summary only.

**When the resolve call fails**, ask GitHub whether the thread is resolved
anyway (GraphQL `node(id) { ... on PullRequestReviewThread { isResolved } }`),
since a call can time out after GitHub acted:

- resolved: carry on as if the call had succeeded, reply included;
- not resolved, or that can't be read either: GitHub refused. Nothing is
  replied, the rest still posts, and the finding counts as open in the score,
  the run and the summary, with the reason
  `GitHub refused to resolve its thread, so it stays open; this review found it {fixed|withdrawn|no longer changed}: {reason}`.
  The score, health and burden are worked out again with it open before the
  summary is written, and the printed review, `-f json` and `--fail-on`
  follow them. It is not a failed post: stderr gets
  `swarmreview: couldn't resolve {thread url} ({error}); it stays open`.

A failure is any error from the call, whatever its kind. When the resolve
works and the reply fails, the finding still counts as settled, and stderr
says the thread was resolved without a reply.

## Posting

Line comments first, then the earlier findings are settled (above), then the
summary.

1. Line comments in one call: `POST repos/{o}/{r}/pulls/{n}/reviews` with
   `commit_id` = head, `event: "COMMENT"`, empty body, and one comment per
   finding on a line (`path`, `line`, `side: "RIGHT"`, and `start_line`,
   `start_side: "RIGHT"` for a range). If the call fails, every line finding
   goes into the summary instead. Then read the review's comments back (all
   pages) to link each finding.
2. The summary: edit the comment found above (`PATCH issues/comments/{id}`),
   else (or if that fails) `POST issues/{n}/comments`.
3. Print the [box](rounds.md#the-box) and
   `posted to #{n}: {x} comments on lines, {y} earlier findings resolved, summary at {url}`.

A finding goes on a line when it is in the diff and its line is above 0. It
covers a range only when `endLine` > `line` and both ends are on the new side
of one hunk; otherwise it goes on its first line. A suggestion is attached
when the finding is a single line or its range is in one hunk. Findings
carried from local rounds never get a suggestion.

`--format github` prints what a post would put on the pull request, applying
the same placement and suggestion rules, without posting.

## Line comment

Lines joined with `\n`:

1. The `swarmreview_finding` marker.
2. `**{badge}** · {category} · **{title on one line}**`. Badges: `🔴 Critical`,
   `🟠 Major`, `🟡 Minor`, `⚪ Low`.
3. A blank line, then the explanation.
4. Optionally `<sub>{note}</sub>`. A finding carried from local rounds has
   `Still open from the rounds of review before this pull request: {reason}`.
5. Optionally `<sub>How this was checked: {evidence}</sub>`.
6. Optionally a suggestion: a fence of backticks one longer than the longest
   backtick run in the text (at least 3) followed by `suggestion`, the text,
   the closing fence.
7. `<details><summary>Prompt to fix with AI</summary>`, the fix prompt,
   `</details>`.

The fix prompt is in a fence of at least 5 backticks marked `markdown`:

```text
This is a comment left during a code review.

Path: {file}
Line: {line or line-end}

**{title}**

{explanation}

---

For each issue above, check whether it is valid and should be fixed. If so, fix it directly.
```

With several findings, the first line is
`These are comments left during a code review.` and each finding's block
starts `### Issue {n}`.

## Summary comment

In order:

1. The markers.
2. `## Confidence score: {n}/5`, then the score's reason.
3. When health is known: with more than one review that has health,
   `<sub>Health: {h}/100 ({+d} since review {r}) · Open: {a} → {b} → …</sub>`
   (the last 6 open counts); else `<sub>Health: {h}/100</sub>`.
4. The change's [size](rounds.md#the-changes-size), from the history rows
   that have one: with more than one,
   `<sub>Lines added: +{a1} → +{a2} → …</sub>` (the last 6); with one,
   `<sub>Size: +{added} −{removed} lines in {n} file[s]</sub>`. Numbers have
   thousands separators. The history table's columns are read by other
   tools, so size goes here and not there.
5. When the change has [grown](rounds.md#the-changes-size) since the review
   in `swarmreview_start`, and that isn't this review: `> [!NOTE]` / `> ` and the
   box's [growth hint](rounds.md#the-box), naming `review {n}`. It shows
   whatever the score.
6. `### Findings`: a numbered list, `{n}. **{badge}** {[title](comment url) or title}`,
   then `` · `{file}:{lines}` `` for this review's line findings, or
   ` · from an earlier review` for earlier ones still open, or
   ` · from an earlier review, found settled, but GitHub wouldn't resolve its thread`
   for one whose resolve was refused.
7. The "Prompt to fix with AI" block for this review's findings.
8. `### Summary`: the summary, then highlights as `- …`.
9. `<details open><summary>Diagram</summary>` and a `mermaid` block, when
   there is a diagram.
10. `### Since the last review`: `- Fixed: {link}. {reason}`,
   `- Withdrawn: …`, `- No longer changed: …`. Findings resolved by hand:
   `- Withdrawn: {title}. Resolved by hand by {who}.` Withdrawals carried from
   local rounds: `In round {n}, before the pull request: {reason}` (or
   `Before the pull request: {reason}`). An earlier finding with no verdict:
   `Not checked this time.`
11. `### Comments outside the diff`: each
   `` **{badge}** · `{file}:{lines}` · **{title}** · `{id}` `` (plus
   ` · from an earlier review`), the explanation, and optionally
   `Suggested replacement for those lines:` with a plain fence. Then:
   `<sub>These have no thread. To answer one, comment on the pull request <code>swarmreview reply &lt;id&gt;: &lt;what to say&gt;</code>, which the next review reads; to resolve one by hand, <code>swarmreview resolve &lt;id&gt;</code>.</sub>`
12. Smaller notes: `<details><summary>{n} smaller notes</summary>` with the
    folded findings (held-back ones included) in full, without ids.
13. With 2 or more reviews in the history, the history table:
    `<details><summary>Review history: {n} reviews · {found} found · {fixed} fixed[ · {w} withdrawn] · {open} still open</summary>`
    (totals over the whole history), then
    `| Review | Commit | Score | New | Fixed | Withdrawn |[ No longer changed |] Still open |`
    with one row per review, the commit as 7 hex characters. The "No longer
    changed" column appears only when some review has one. The first row's
    number is max(1, reviews − rows + 1).
14. Each warning as `> [!WARNING]` / `> {text}`.
15. ``<sub>Not reviewed: `{path}` ({reason}), …</sub>``.
16. Footer:
    `<sub>Reviews ({n}) · Last reviewed commit: [{subject}](https://github.com/{o}/{r}/commit/{sha}) · Reviewed by swarmreview</sub>`,
    the subject cut to 47 characters + `...` past 50, with `[` and `]`
    removed.

Runs of 3 or more newlines outside code fences are collapsed to 2, and the
body ends with one newline.

**Shortening.** GitHub caps a comment at 65,536 characters; swarmreview aims for
64,000. Try in order and use the first that fits:

1. As above.
2. Smaller notes become `<sub>{n} smaller notes left out to fit the comment.</sub>`,
   the history table shows the last 10 reviews (its title still counts them
   all), and explanations under "Comments outside the diff" are cut to 600
   characters (`…`) without their suggestions.
3. Also drop the fix prompt, the highlights and the diagram, and show only the
   titles of findings outside the diff.
4. Still too long: shorten what people see further (the summary text, then the
   findings list). The hidden markers are not shortened, except that when
   they alone don't fit, the oldest reviews are dropped from `swarmreview_history`
   until they do, then the oldest entries from `swarmreview_withdrawn` (losing one
   only means a later review may raise it again). `swarmreview_start` is kept. Open
   findings in the markers are never cut, nor is any explanation or reason
   clipped; if they alone are over GitHub's limit, the post fails and says
   so.

## Pull request lookup

`gh pr view [n] --json number,url,headRefOid,baseRefName,title,body,state`.
With no number and no upstream, the one open pull request from a branch of the
same name (`gh pr list --head {branch} --state open`), only when exactly one
matches. `--post` refuses when `HEAD` isn't the pull request's head.
