# Rounds

Part of [SPEC.md](../SPEC.md#rounds). Reviewing a branch is a loop: review,
fix, review again. Each review of a branch is a round of one run. The next
round checks again each finding still open, the way a later review of a pull
request does, rather than showing it as new.

## Where a run is kept

- In a checkout: one JSON file per branch at
  `{git dir}/swarmreview/rounds/{branch, URL-encoded}.json`. Each worktree has its own
  git dir, so its own runs, and nothing is ever committed. Written to a
  temporary file and renamed.
- On a pull request, once the first post has carried the run there: the
  pull request's comments hold it ([GitHub](github.md)). The checkout file
  records that the run moved (`pr`).
- On a server, for reviews started with its MCP tools: one file per run in
  `rounds/`, named by SHA-256 of `[token name, repo lower-cased, ["pr", n] or
  ["branch", name], base name]`. A run is one pull request or one branch,
  named as the caller named it, against one base. Deleted after 30 days
  without a review.

## The run file

```text
{ version: 1, branch, base, born?, pr?: { number, at }, rounds: [Round], findings: [Tracked] }
```

- `born`: the branch's creation, `{commit}@{unix time}` from the oldest entry
  of its reflog, which must be a "branch: Created from" entry.
- **Round**: `commit`, `at` (ISO time), `score`, `found`, `fixed`,
  `withdrawn`, `outdated`, `open`, and when known `health`, `burden`,
  `sinceLast` (only above 0), `tree` (the tree the round saw), `size`
  (`{added, removed, files}`, [the change's size](#the-changes-size)).
- **Tracked** finding: `ref` (its id), `file`, `line`, `endLine`, `severity`,
  `category`, `confidence`, `title`, `explanation`, `commit`, `offDiff` (its
  file isn't in the change), `round` (raised in), `status` (`open`, `fixed`,
  `withdrawn`, `outdated`), `reason`, `settledIn`, `replies` (each
  `{name}: {text}`, the name from git's `user.name`, else "the author"),
  `resolvedFile` (followed through a rename).

This format is swarmreview's own; a rebuild may choose another, since nothing outside
reads it.

## Ids

`L{n}`: n is one more than the number of findings the run has ever tracked.
Findings are never removed, so ids are never reused. Only findings that show
are tracked.

## When a run starts again

A new run (round 1, nothing to check) starts when:

- there is no file, or it has no rounds and hasn't moved to a pull request;
- `--fresh` (or `fresh: true`);
- the base differs from the run's;
- the last round (or the move to the pull request) is more than 14 days old,
  unless the run is on a pull request that is still open;
- the branch was deleted and made again under the same name (its `born`
  differs). An unknown `born` on either side never restarts a run. Rebasing
  or merging the base in carries on the same run.

A detached `HEAD` has no branch, so each review there stands alone. A review
with nothing to review is still a round: it settles the findings on files the
change no longer touches.

## Recording a round

- Each open finding with no verdict stays open (taking the "not checked"
  reason when there is one). `open` updates its reason and renamed path. Any
  other verdict settles it, with `settledIn`.
- New shown findings are added with new ids.
- The round's `found` is the number shown, `fixed`/`withdrawn`/`outdated` what
  it settled, `open` every finding still open, `health` and `burden` from the
  result, `sinceLast` how many new findings are in code changed since the last
  round, `size` the change's size when the review looked at any file.
- **Two writers.** If the file on disk has a different number of rounds than
  was read, the save is refused with a warning. Replies are combined (on-disk
  first). A finding resolved by hand meanwhile stays resolved, and the round's
  counts, score, health and burden are worked out again.

## Replies and resolving

- `swarmreview reply {id} {text}` appends a reply. The next round shows it to the
  model with the finding, and the round withdraws the finding when the reply
  shows it isn't a problem and nothing in the code contradicts that. A fixed
  or withdrawn finding can't be replied to.
- `swarmreview resolve {id}` sets it `withdrawn`, "Resolved by hand by {name}.", in the
  last round, and works that round's `withdrawn`, `open`, score, health and
  burden out again.
- Once the run is on the pull request, both go there instead (see
  [GitHub](github.md#comment-commands)). Ids from the rounds (`L3`) still work.
  `swarmreview reply` posts the reply itself, in the finding's thread or as a
  `swarmreview reply {id}: {text}` comment. `swarmreview resolve` posts nothing: it stops,
  telling the person to resolve the finding on the pull request, by resolving
  its thread or commenting `swarmreview resolve {id}`.

## Withdrawn findings

Every finding of the run with status `withdrawn`, whatever withdrew it (a
review, with or without a reply, or `swarmreview resolve`), is given to each later
round, oldest first by the round that settled it and then by id, so the round
doesn't raise it again under a new id
([how a review uses them](review.md#withdrawn-findings)). Each goes as its
file (the renamed path when followed), line, end line, title, its reason as
recorded and its commit (the head it was raised at). A server's rounds do the
same for reviews started with its tools. The first post
[carries them to the pull request](github.md#withdrawn-findings), which keeps
them from then on.

## The change's size

Each round records how big the change was, so a run can say when its fixes
have grown it: a loop where every finding is answered with more code is how a
400-line change becomes 5,000 lines.

- **Size**: `{added, removed, files}`: the added lines and removed lines in
  the diff's hunks, and the number of files, over the whole change as the
  review's diff has it: the files it reviewed and the files a `changed` or
  `light` round passed over as unchanged. A renamed file with no other change
  is a file with no lines. Files left out of the review (ignored, binary, too
  large, minified) don't count. A review whose diff has no such file records
  no size.
- **The run's start** is its first round with a size, called `round {n}` or
  `review {n}`. Runs from before sizes were recorded start at their first
  sized round. On a pull request the start is kept in a
  [marker of its own](github.md#hidden-markers), since the history there
  keeps only its last reviews. The first post turns the checkout's rounds
  into the pull request's first reviews, sizes included, so the start
  carries over with its number (round 1 becomes review 1). Where a checkout
  still has rounds of its own beside a pull request's start, the earlier of
  the two by time is the start.
- **Grown**: the change now adds at least 2 times the lines it added at the
  start, and at least 300 more. Lines added are compared, not the net: added
  lines are what someone has to read. 2 and 300 are first guesses.
- A round with no size of its own is compared with nothing: it shows no
  growth, whatever the rounds before it measured.
- A later round's pass over the fixes is
  [told both sizes](exact-text.md#other-fill-ins).

## Code changed since the last round

Used to hold back findings and to mark `sinceLast`.

- Each round saves the tree it reviewed: a copy of the git index, `git add -A`
  into the copy, `write-tree` (so untracked files are in it and ignored ones
  aren't, and the real index is untouched). With `--committed` it is `HEAD`'s
  tree.
- The next round diffs that tree against the current one (or `HEAD`'s when
  posting). The baseline is the newest of: the last local round's tree, or the
  last reviewed commit in the pull request's history.
- A changed range is each hunk's new-side span including its 3 context lines,
  so lines next to an edit count as part of it. A deleted file, or one with no
  hunks, counts as wholly changed. A finding touches changed code when its
  range overlaps one.
- When the diff fails (a tree or commit that no longer exists), "changed" is
  unknown and nothing is held back.

## Reusing the last round on the first post

When the last local round reviewed exactly what a first `--post` would (the
same committed tree, base, merge base, intent, settings, and open findings with
the same reply counts), no replies are given, and no swarmreview review is on the
pull request yet, the post reuses that round's result instead of reviewing
again. The checkout keeps that result beside the run file
(`{branch}.last.json`) only for a round that reviewed the whole change, saved
a tree, ran the model, chose successfully and had no warnings.

## The box

Printed after each review (stderr after a post; in a code fence in Markdown):

```text
swarmreview · {round|review} {n} on {branch|#pr}
  Score:   [… → ]{s1}/5 → {s2}/5 …
  Health:  [… → ]{h1} → {h2} ({+d})
  Found:   {total} across {N} {round|review}s ({k} new this {round|review})
  Fixed: {f}[ · Withdrawn: {w}][ · No longer changed: {o}] · Still open: {n}
  Size:    +{a1} → +{a2} … lines added
  {hint}
```

- Score and health show the last 8 rounds, with `… → ` in front when there
  are more. With one health value: `Health:  {h}/100`. With one round:
  `Found:   {total}`.
- `round` in a checkout, `review` on a pull request.
- Size shows the lines added in those of the last 8 rounds that have a size,
  with `… → ` in front when the run has more than 8 rounds. With one such
  round: `Size:    +{added} −{removed} lines in {n} file[s]` (the `−` is
  U+2212). The line is left out when none has a size. Numbers have thousands
  separators (`1,240`).

Hints, each on its own line (thresholds tuned over time). The growth hint
shows whatever the score, first: a clean review of a bloated change is still
bloated. Of the rest, at 4/5 or better only the score hint shows; below that,
the other two can both show:

| When | Hint |
| --- | --- |
| The change has [grown](#the-changes-size) since the run's start, and this round isn't the start | `The change has grown from +{a} to +{b} lines since {round n}[ ({x.x}×)]. Check that against what it is for: cut fixes that outgrew their findings back to the smallest that close them, and put a finding that needs more code than it is worth to the user instead.` Both counts have thousands separators. The ratio is rounded to one decimal and left out when the start added no lines. |
| Score 5 and nothing open | none |
| Score 4 or better | `Score reached 4/5: no critical or major shipping issues remain; fixing the remaining findings is optional.` |
| At least 2 rounds, 2 or more found this round, and more than half of them in code changed since the last round | `{x} of {y} new findings are in code changed since the last {round}: consider whether a simpler fix for the earlier findings would do.` |
| At least 3 rounds, and against the round two back: the score is no better, open findings didn't fall, and burden didn't fall below 0.85 of it | `No better than 2 {round}s ago: what's left may be a question about the design rather than more fixes.` |

A finding counts when it shows by default, not what `--all` adds.
