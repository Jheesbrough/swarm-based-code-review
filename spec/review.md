# Review

Part of [SPEC.md](../SPEC.md). Covers the parts
[Review input](../SPEC.md#review-input), [Finding passes](../SPEC.md#finding-passes),
[Verification](../SPEC.md#verification), [Choosing](../SPEC.md#choosing),
[Settling](../SPEC.md#settling) and [Summary](../SPEC.md#summary). Prompt
text is in [exact-text.md](exact-text.md).

Token counts in this file are estimates: characters ÷ 3.5, rounded up
(tuned over time). Characters are counted as UTF-16 code units, here and in
every cut and limit in the spec.

A review's parts run one after another, so later parts know what earlier
parts post.

## Review input

### What is reviewed

1. **Base.** The merge base of `HEAD` and the base ref: the first of
   - `--base`;
   - the base branch of the pull request being reviewed or posted to;
   - the base branch of the branch's open pull request, when `gh` finds one;
   - the base `gh` recorded for the branch when it made or checked out its
     pull request (git config `branch.{branch}.gh-merge-base`);
   - origin's default branch (`origin/HEAD`), passed over when the branch it
     names no longer exists (a pruning fetch leaves it pointing at a branch
     deleted on origin);
   - the first of `origin/main`, `main`, `origin/master`, `master` that
     exists.

   A pull request's base is used as `origin/{branch}` when the checkout has
   that ref, else as the local branch. When the base found for the branch's
   open pull request, or the one `gh` recorded, isn't a commit in this
   checkout, the review warns
   (`the pull request's base {name} isn't in this checkout (git fetch origin {name}); reviewing against origin's default branch`)
   and goes on from origin's default branch. So a stacked pull request is
   reviewed against the branch it is stacked on, not the default branch.
   When `gh` is missing or can't find a pull request, that step is passed
   over without a word. A `--base`, or the base of the pull request named
   with `--pr` or posted to, that the checkout doesn't have fails the review
   (`unknown base ref: {ref}`).

   The base's name as resolved here (`origin/main`, or `--base` as typed) is
   what a [run](rounds.md#when-a-run-starts-again) records and compares.
2. **The after side.** The working tree, untracked files included and
   ignored files left out; or `HEAD` with `--committed` (and always when
   posting).
3. **The diff.** `git diff` from the merge base, with rename detection, 3
   lines of context, no colour, no external diff tools or text conversion,
   paths unquoted. Untracked files are added as all-added files.
4. **Files left out**, each listed with its reason: `ignored` (the new path
   matches a built-in or configured ignore glob), `binary` (git says so),
   `too large` (over `maxFileBytes`; a deleted file is measured at its old
   size), `minified` (as in the [index](index.md#which-files-are-indexed)).
   They are listed in diff order, then untracked files. The model is told
   their names, not their content
   ([Changed but not shown](#the-shared-input)).
5. **Later rounds with `laterRounds` `changed` or `light`.** Only files changed
   since the last round are reviewed; the others are "left out", and their
   earlier findings stay open, marked not checked.
6. **Nothing left to review.** No model call. The summary is "Nothing has
   changed since {last}" or "No changes to review.", earlier findings on files
   the change no longer touches are settled as no longer changed, and the
   score is worked out as usual.

Settings, rules and instruction files are read from the merge base, never the
branch: a branch must not loosen its own review.

### Earlier findings before any call

Each open earlier finding (from the rounds or the pull request) gets a status
before the model sees anything:

- file unchanged since the last round: open, not checked ("the file hasn't
  changed since round N");
- file left out this time: open, not checked, with the reason;
- file no longer in the change and the finding isn't about a file outside
  the change: `outdated` ("The pull request no longer changes this file.");
- otherwise the model settles it.

A finding whose file was renamed since it was raised is followed to the new
name (from the diff's renames, else `git diff -M` between the finding's
commit and `HEAD`) and checked there.

### Intent

```text
Branch: {branch}            (or: Detached HEAD)
Description:
{description, cut at 12,000 characters with "\n[cut]"}
Linked issues (named by the pull request or its commits):
{issues}
Commits, oldest first:
{commit messages}           (or: No commits yet; the change is uncommitted.)
```

The description is the pull request's title and body joined by a blank line
(from `--pr`, the current branch's pull request, or the server's lookup), or
`--intent`, which replaces it. The line is left out when there is none.
Commits are the full messages from the merge base to `HEAD`, oldest first,
merges included. They are listed `- {message}` with continuation lines
indented two spaces, keeping the newest whole messages that fit in 6,000
characters and starting with `- (N earlier commits not shown)` (or `commit`)
when any were dropped.

### Linked issues

An issue says what was asked for, which a description often only points at
("Fixes #59"). The issues a change names are read from GitHub and put in the
intent after the description, with a budget of their own. The two
"Linked issues" lines are left out when there are none.

**Which numbers.** In this order, each number once, the pull request's own
number left out:

1. the issues GitHub counts as linked to the pull request (closed by it, or
   linked by hand): GraphQL `closingIssuesReferences(first: 10)`, keeping
   those in the same repository;
2. numbers the description names after a keyword, then those the commit
   messages do;
3. numbers the description only mentions, then those the commit messages do.

The description here is the whole text the intent uses, before its cut: the
pull request's title and body, or `--intent` in their place. The commit
messages are all of them, oldest first, joined by blank lines. The
repository is the pull request's when there is one, else the one `origin`'s
URL names on GitHub; with neither, no issue is read.

A text names a number as `#12`, `{owner}/{name}#12` or
`https://github.com/{owner}/{name}/issues/12` (or `/pull/12`), matched without
regard to case:

```text
https?:\/\/github\.com\/([\w.-]+\/[\w.-]+)\/(?:issues|pull)\/(\d+)|(?<![\w./-])([\w.-]+\/[\w.-]+)#(\d+)\b|(?<![\w&#/])#(\d+)(?![\w-])
```

- Before matching, each of these is replaced by one space, in this order:
  fenced code (three backticks to the next three, or to the end), inline
  code (a backtick to the next on the same line) and HTML comments, a pull
  request template's for one (`<!--` to `-->`, or to the end).
- A number with another repository's name (compared without regard to case)
  is skipped: only the repository's own issues are read. On a server, its
  GitHub login might read an issue the change's author can't, and the text
  would end up in their review.
- A number comes after a keyword when the 30 characters before the match
  end with one of these, an optional colon and optional spaces, without
  regard to case:

```text
\b(?:close[sd]?|fix(?:e[sd])?|resolve[sd]?|refs?|references|part of|relate[sd]? to|related to|see|addresse?s?)\s*:?\s*$
```

**Reading them.** Only the first 10 numbers are looked up: the first 5 at
once, then, when those gave fewer than 5 issues, the next 5 at once. Issues
are kept in the order of the numbers, the first 5 found. Each lookup is
`GET repos/{owner}/{name}/issues/{n}` through `gh`, with a 10-second limit:

- a 404 or 410, or an answer with `pull_request` set, is not an issue and is
  skipped. GitHub also answers 404 for a repository the login can't see, so
  that case is skipped without a word unless the linked-issues query failed
  too;
- any other failure (no `gh`, not signed in, a timeout) stops the lookups
  after the group it is in. What was read is kept, and the review says once
  `reviewing without some of the issues the change names: {why}`: in a
  checkout as a note beside the progress, not one of the review's warnings;
  on a server as a progress line. `{why}` is each distinct failure,
  `can't read {repo}#{n} with gh: {gh's error}`, joined by `; `. A failed
  `closingIssuesReferences`
  (`can't read the issues linked to {repo}#{n} with gh: {gh's error}`) is
  reported the same way, and the numbers in the text are still looked up.

5, 10, the limits below and the keyword list are first guesses.

**Who reads them.** A review started from a checkout reads them with the
person's `gh`, after the progress line `reading the issues the change names`,
and sends them to a server with the change. A review a server starts itself
([`start_review`](server.md#server-tools-mcp-stateless-streamable-http-post-only))
reads them with the server's `gh` once the review is running, so starting
answers at once and a stop stops the lookups. The pull request is looked up
for this even when `--base` and `--intent` left nothing else to ask it. A
review stopped during the lookups ends there, before any reply given with it
is applied.

**In the intent.** `{issues}` is the issues joined by blank lines, each

```text
#{number} ({open|closed}): {title}
{body, trimmed}
```

(the first line alone when the body is empty). A body is cut at 4,000
characters with `\n[cut]` added, before it is trimmed. The issues together
get 12,000 characters, counting each issue's text and not the blank lines
between: the first that doesn't fit is cut to the characters left, with
`\n[cut]` added, when more than its first line + 200 are left, else left
out. Either way none follow it.

The issues are part of what the [first post's reuse](rounds.md#reusing-the-last-round-on-the-first-post)
compares, so an issue edited since the last round means a review, not a
reuse.

### Repository rules

Read from the merge base:

1. In the root and every directory on the path to a changed file (a deleted
   file's path counts), from the root down: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`,
   `.github/copilot-instructions.md`, then `.swarmreview/rules.md`.
2. Each file is cut at 8,000 characters (`\n[truncated]`) and all of them
   together at 24,000. When they don't all fit, the directories nearest the
   change win; a directory is skipped once fewer than 200 characters are
   left. They are output from the root down, so the most specific comes last.
   Each is headed `#### {path}`.
3. Then `AGENTS.md`, `CLAUDE.md` and `.swarmreview/rules.md` from other directories,
   shallowest first, each cut at 4,000 characters, while at least 400
   characters of the budget are left, headed
   `#### {path} (in another directory; follow it where it states rules for other parts of the repository)`.
4. Then, outside that budget, the configured rules under `#### Configured review rules`, one line
   each: `- {rule}`, or for an object rule
   `- [{id}, severity {severity}] {rule} (applies to {scope globs})`, leaving
   out what it lacks. A scoped rule is included only when a changed file's new
   or old path matches one of its globs.

The section is `(none)` when there are no rules.

All these limits are tuned over time.

### Splitting a large change into parts

- `overhead` = tokens of (system prompt + the finding prompt + rules +
  intent) + 2,000.
- Diff budget per part = max(8,000, ⌊(`contextTokens` − overhead) / 2⌋).
- A file's cost: tokens of its paths + 10, plus each hunk's (tokens of its
  header + 10 + Σ(tokens of each line + 3)).
- A line longer than ⌊(budget − file title) × 3.5 × 0.5⌋ characters is cut,
  with ` [line cut: N more characters]` appended.
- A hunk over the budget is split by lines into consecutive hunks, each with
  recomputed starts and counts. A file that fits is one piece; otherwise its
  hunks are packed into pieces.
- Pieces are packed into parts greedily, in diff order.

All these numbers are tuned over time.

### Budgets inside one part

- Knowledge base: `contextTokens` ÷ 4 ([how pages are fitted](context.md#fitting-pages-into-a-review)).
- Related repositories' code: `contextTokens` ÷ 10, fitted on its own.
- Under `routing: "adaptive"` with more than one part, a manifest of the other
  parts: min(4,000, 8 % of `contextTokens`).
- Related code from this repository: whatever is left after overhead, the
  diff, the knowledge base, the related repositories and the manifest.

### The shared input

Every call of a part (finding, verification, choosing) is sent:

1. The tool definitions (the same for every call of the part).
2. The [system prompt](exact-text.md#system-prompt).
3. One user block, marked for the prompt cache: each heading and each body
   is its own item, all joined by blank lines (`\n\n`), leaving out the
   empty optional sections:
   - `## Repository rules`
   - `## Knowledge base` (when there is one)
   - `## Related repositories` (when configured)
   - `## Intent`
   - `## Related code` (or `(none)`)
   - `## Other parts of this change` (the manifest, when there is one)
   - `## The diff`
   - `## Changed but not shown` (when files were left out)
4. The call's own prompt, as a second, uncached block.

The answer schema is the same for every call (see
[exact-text.md](exact-text.md#answer-schema)), since it is part of the cached
prefix.

Files left out of the review are named in the model's input but not shown;
they are also listed in the output.

**The diff section.** Each file is titled `### {path} ({status})`, status
`added`, `deleted` or `modified`, or
`### {old} → {new} (renamed)`. A file with no hunks shows
`(no content changes)`; binary files were left out before this. Each hunk starts with its
`@@ -o,ol +n,nl @@ {header}` line (right-trimmed), then each line as
`{new-side line number, right-aligned} {+|-|space} {text}`. The number column
is as wide as the largest new-side line number in the file; removed lines get
spaces there.

**Changed but not shown.** Every file left out for one of the four reasons
(not the files a `changed` or `light` round leaves unreviewed), the same
list in every part, so a review doesn't say a lockfile wasn't regenerated
when it only wasn't shown. The paragraph below, a newline, then one line per
file, `` - `{path}` ({reason}) ``, for the first 60 (a first guess), then
`- and {n} more`. A file has the first reason that applies, in the order
above:

```text
The change also changes these files, left out of the diff above. Don't say the change leaves one of them out, unchanged or not regenerated: it changed. Where a finding depends on what one holds now, read it with the tools if you have them, or else say what you assumed.
```

**The manifest.** The line
`This change is split across {n} parts; you are reviewing part {i} of {n}. Other parts of this same change also modify the files below — use read_file or grep to inspect them before assuming a caller, test, or companion update is missing:`
then one line per other part, `- Part {k}: ` and its files as
`` `path` (+a/-d) `` joined by `, `. When the budget runs out, a part's list
ends `, (+N more files)`, or the remaining parts become
`- (+N more parts omitted to fit context budget)`.

## Finding passes

### Which passes run

| Setting | Passes |
| --- | --- |
| `swarm` off, or a `light` later round | One pass, `find`, with the [single finding prompt](exact-text.md#the-single-finding-pass-swarm-off). |
| `routing: "fixed"` (default) | The [focus passes](exact-text.md#focus-passes-routing-fixed) `code`, `state`, `product`, `screen` (only when a changed file is UI code, below), `lifecycle`, `edges`, `claims`, `tests`; plus close readings. |
| `routing: "adaptive"` | The [lenses](exact-text.md#specialist-lenses-routing-adaptive) `logic_contracts`, `state_lifecycle`, `edges_tests`; plus adaptive close readings, the gap hunt and the ensemble hunter when they apply. |
| A later round with open earlier findings and code changed since | Also the [pass over the fixes](exact-text.md#the-pass-over-the-fixes), `fixes`, once per review. |

**UI code**, for the `screen` pass: a path that isn't a test file
(`.test.`/`.spec.`/`_test.`/`_spec.` before the extension, or `_test.go`) and
that ends in `.tsx`, `.jsx`, `.vue`, `.svelte`, `.css`, `.scss`, `.less`,
`.html`, `.swift`, `.kt`, `.m`, `.mm`, `.storyboard` or `.xib`, or sits under
a `components`, `screens`, `views`, `pages`, `ui`, `frontend` or `styles`
directory (case-insensitive).

Close readings are planned per part, over that part's files.

| Call | Stage |
| --- | --- |
| Single find, focus passes, lenses, fixes pass, gap hunt | `find` |
| Close readings | `sweep` |
| Ensemble hunter | `ensemble` |
| Verification, per-finding checkers, settling | `verify` |
| Choosing | `choose` |
| Summary rewrite (one part or several), diagram redraw | `summary` |
| Knowledge-base planning and pages | `kb` |

**Close readings (`routing: "fixed"`).** Only when the part has 400 or more
changed (added or removed) lines across two or more files. The number of
groups is min(`closeReadings`, ⌈changed lines ÷ 300⌉), `closeReadings`
defaulting to 8. Each file, in diff order, goes to the group its middle
changed line falls in (by running total), so groups stay even. Each group is
one pass, `close reading N`, with the [close-reading prompt](exact-text.md#close-reading).
400, 300 and 8 are tuned over time; on 26 pull requests where six passes had
missed one of another code review's findings, adding close readings took the
candidates from 52 % to 69 % of them
([measured](../SPEC.md#measurements)).

**Close readings (`routing: "adaptive"`).** `closeReadings: 0` turns them off
too (the `flex` presets do). Skipped when the fixes pass runs.
Without an ensemble: only at 1,200 or more changed lines, or 600 or more with
20 or more changed files. With an ensemble: only at 20 or more files and
1,200 or more lines, or, in a review in parts, 12 or more files and 800 or
more lines. At most 2 groups, over production source files (leaving out
Markdown, `doc/`/`docs/` and test files) unless fewer than 2 of those
changed. Tuned over time.

**The pass over the fixes** runs in one part only: the last part when
`investigate` is above 0 (it reads the other parts' files with its tools),
else the last part holding a file changed since the last round. It gets every
earlier finding that isn't outdated, the point it changed since, and every
file changed since then, left-out files included. It also gets the
[withdrawn findings](#withdrawn-findings), and how the change's
[size](rounds.md#the-changes-size) now compares with its size at the run's
first measured round, when the run has one: fixes are where a change grows.

**Gap hunt.** With `gapHunt`, `routing: "adaptive"` and `swarm`, after the
first passes finish and at least one of them other than `fixes` succeeded:
one more call, given up to 40 distinct lines `- {file}:{line} [{severity}] {title}`
from what they found (fixes included).

**Ensemble hunter.** Under `routing: "adaptive"`, when `models.ensemble`
names a model other than the finding model: one more pass on that model,
running alongside the primary passes (gap hunt included) rather than after
them.

### How they run

- Every pass gets the part's shared input and the same tools.
- Investigation rounds (`maxTurns`): `investigate` for find, focus, close
  reading and fixes passes; min(`investigate`, 4) for the gap hunt and the
  ensemble; 2 for adaptive close readings when an ensemble runs. 4 and 2 are
  tuned over time. `investigate` 0 means no tools at all.
- **The first call leads.** It starts alone; the others start when its answer
  begins to stream (or when it fails), so they read the shared input from the
  cache its request wrote rather than each writing it. A single call has no
  lead.
- At most 16 passes of a group run at once (8 focuses + 8 close readings;
  each Claude Code process is about 250 MB, so this is a memory cap). The
  ensemble is its own group alongside. The model caller's process-wide limit
  also applies.
- A pass that fails becomes a warning: `the {pass} failed ({message, at most 200 characters}), so {what went unreviewed}`, with the part's label.
  The review fails when no primary pass other than `fixes` succeeded; the
  ensemble succeeding alone does not save it.

### Placing candidates

- Matching the model's path to a changed file: strip a leading `./` or `/`
  and try an exact match (also against renamed files' old paths, mapped to
  the new); then strip a leading `a/` or `b/` and try again; then a suffix
  match at a `/` boundary either way. Taken only when exactly one file fits.
  Fixes-pass findings are matched against the whole change, others against
  their own part, then against other parts' files when the line shows there.
- No match: the finding is kept with the model's path, outside the diff, and
  on a pull request goes under "Comments outside the diff".
- In a review in parts, a finding on a line another part shows is moved there:
  it gets its comment on that line, and that part is told it is posted.
- `inDiff`: the line is an added or context line of the file's new side (line
  0 counts for a deleted file). A finding outside the diff is kept and marked
  so.
- `sinceLast`: the finding touches code changed since the last round
  ([how that is worked out](rounds.md#code-changed-since-the-last-round)).
- Ids are integers counting from 1 across the whole review.
- Each finding records the pass that raised it (`pass`).

## Verification

### One verification call (default)

- Prompt: [verification](exact-text.md#one-verification-pass), with
  `{{MERGE}}` or `{{ADAPTIVE_MERGE}}` by routing.
- `maxTurns`: ⌈`investigate` ÷ 2⌉.
- Candidates are given as one JSON array, indented by one space, each
  object's fields in this order:
  `id, evidence, file, line, endLine, severity, category, title, explanation, confidence`,
  then `pass` and `sinceLast` when set.
- Earlier findings this part settles are given the same way, as an array
  with
  `id` (`E{k}`, k = its position in the whole review's list of earlier
  findings as given: on a pull request, the summary's findings without a
  thread in stored order, then threads in GitHub's order, then open local
  rounds not yet on the pull request; in rounds, id order), `file, line,
  endLine, severity, title, explanation, replies`. An earlier finding keeps
  the line it was posted at; lines are never remapped across commits, only
  files across renames. Each earlier finding is settled in
  the first part with its file.
- When `choose` is off, it also gets what other parts post and the open
  earlier findings settled elsewhere, for deduplication only. Each list fits
  in min(3,000, 6 % of `contextTokens`) tokens: one compact JSON line per
  finding (`id` when it has a string id, `file, line, title, explanation`
  cut at 240 characters with `…`), dropping the explanation when it doesn't
  fit, then `(+N more findings omitted to fit context budget)`.
- It gets the [withdrawn findings](#withdrawn-findings), last.
- When the answer can't be read even after the model caller's repair turn,
  the call is made once more from the start. If that fails too, the review
  fails: an answer without its verdicts would pass for one that found
  nothing.

### Verifying each finding (`verifyEach`)

- One checker per candidate ([prompt](exact-text.md#a-checker-for-one-candidate-verifyeach))
  and per open earlier finding ([prompt](exact-text.md#a-checker-for-one-earlier-finding-verifyeach)),
  8 at a time (tuned over time), each with ⌈`investigate` ÷ 2⌉ rounds.
- A checker's `merged` is ignored. A checker whose call fails gives no
  verdict.
- Then one [settling call](exact-text.md#settling-what-the-checkers-confirmed),
  no tools, retried once from the start if unreadable. It gets the confirmed
  candidates (a checker kept it, or the checker failed), each with `checked`
  (the checker's reason, or "not checked") and the checker's severity; the
  open earlier findings with their status and reason; what other parts post;
  the [withdrawn findings](#withdrawn-findings). The checkers themselves
  aren't given those.
- From settling: it can drop a finding (including one whose checker failed)
  and re-grade severity and `merged`; confidence stays the checker's.
  Settling's summary is the part's summary.

### Applying verdicts

- No verdict for a candidate: kept, reason "not checked by the verification
  pass". A finding is never dropped silently.
- An empty reason becomes "the verification pass gave no reason".
- **Merging.** Only a kept finding absorbs others. Each finding is absorbed at
  most once and never into itself; chains resolve to their root. An absorbed
  finding is dropped with reason
  "the same problem as finding {n}, which names this place", and the keeper's
  explanation gets `\n\nThe same problem is also at ` and each absorbed
  place on another file or line as `` `file:line` ``, distinct, joined by `, `,
  then `.`. Grading the keeper by its worst
  place is the model's job (the prompt asks for it); nothing raises its
  severity afterwards.
- An earlier finding with no verdict stays open, "not checked by the
  verification pass".

### Withdrawn findings

A finding an earlier review or round withdrew (on the author's answer, or
resolved by hand) is not raised again under a new id while the code it is
about stays as it was.

- **Where they come from.** The run: the checkout's
  [rounds](rounds.md#withdrawn-findings), the
  [pull request's summary](github.md#withdrawn-findings), or a server's own
  rounds. Each is `{file, line, endLine, title, reason, commit?}`.
- **Renames.** One whose file is no longer in the change is followed to the
  file's new name, as an earlier finding is (the diff's renames, else
  `git diff -M` from its `commit`).
- **Telling the passes.** The pass over the fixes, verification (or
  settling, with `verifyEach`) and choosing each get the
  [list with its reasons](exact-text.md#withdrawn_section), the same whole
  list in every part, and drop a candidate that raises one again unless the
  code changed in a way the reason no longer covers. Withdrawn findings get
  no verdict.
- Only what earlier reviews withdrew is in the list. A finding this review
  withdraws is in front of the same verification call as the candidates,
  which is asked not to repeat it.
- **After all parts**, [settling](#duplicates-across-parts-and-against-earlier-findings)
  drops what still repeats one in unchanged code.

## Holding back

Runs in each part after verification and before choosing, so choosing spends
its picks on what can post. Nothing runs it again on the final result. In a later round or a later review of a
pull request:

- a finding that touches code changed since the last round is marked
  `sinceLast` ("in code changed since the last round") and never held back;
- otherwise critical and major findings are never held back, nor findings of
  the fixes pass, nor the finding a fixes-pass finding was merged into;
- every other finding is held back (`heldBack` = "round N" or "review N"):
  counted among the smaller notes, listed with `--all`, not offered to
  choosing, not posted.

When "changed since" can't be worked out (the last reviewed tree is gone, say
after a force push), nothing is held back.

## Choosing

With `choose` on (default):

- Offered: every candidate not held back and not merged away, including the
  ones verification dropped.
- They are listed as one JSON array, indented by one space, each with
  `id, file, line, category, title, explanation, evidence`, then under `routing: "adaptive"` `verdict` (`kept` or `dropped`)
  and `pass`, then `checked` (verification's reason). Never severity or
  confidence, so choosing judges from the evidence.
- It is told verification's summary, score and reason; the earlier findings
  still open (in full for this part's files, or every file in the part with
  the fixes pass; the rest compacted as above); what other parts post; and
  the [withdrawn findings](#withdrawn-findings).
- Prompt: [with a quota](exact-text.md#with-a-quota-routing-fixed) under
  `routing: "fixed"`, [without](exact-text.md#without-a-quota-routing-adaptive)
  under `routing: "adaptive"`. A model that posts too much (in practice the
  Codex models) also gets [TRIGGER_BAR](exact-text.md#trigger_bar).
- `maxTurns` 1. Not retried from the start.
- Each verdict with `keep` true on an offered id gets the next rank, in the
  order given. A finding verification dropped that it picks becomes kept, with
  the severity and confidence choosing gave; one verification kept keeps
  verification's grades.
- Its summary, score and reason replace verification's when the summary is
  not empty and the score is 1 to 5. Highlights and diagram stay
  verification's.
- **Nothing picked, adaptive.** If choosing picked nothing, verification
  scored 3 or lower, nothing is open or posted elsewhere, and some kept finding
  would show (at or above `minSeverity` and `minConfidence`), all such
  findings are posted, with a warning.
- **On failure**, the kept findings at or above `minSeverity` and
  `minConfidence` are posted instead, with verification's summary and a
  warning (`chooseFailed`).

### What shows

A finding shows (is posted, listed by default, and counts in the score) when
it is kept, not held back, at or above `minConfidence`, and then either has a
rank (with `choose`) or is at or above `minSeverity` (without). Where shown
findings are listed (output, pull request), they are ordered by severity, then
rank; the result's full list of findings is sorted as in [Sorting](#sorting). Everything else kept is "folded": counted,
listed with `--all`, and on a pull request folded under "smaller notes".

## Settling

Deterministic, no model.

### Duplicates across parts and against earlier findings

Two findings are **the same issue** when:

- they are on the same file (exact path) and their line ranges
  (`line`..max(`line`, `endLine`)) come within 5 lines of each other, and
- their titles, lowercased with every run of non-alphanumerics made a space,
  are equal; or the shorter is at least 12 characters and is contained in the
  longer; or, taking each title's words longer than one character minus
  stopwords, each has at least 2 words, one set is a subset of the other, and
  the smaller has at least half as many words as the larger.

So "Missing null check for user" and "Missing null check for account" are two
findings. The thresholds are tuned over time; the rule was tightened after a
looser one merged distinct findings.

After all parts:

1. Every kept finding that is the same issue as an earlier finding still open
   (no verdict counts as open; renamed paths followed) is dropped, "duplicate
   of an earlier finding still open". This runs on a one-part review too.
2. Every kept finding that is the same issue as a
   [withdrawn finding](#withdrawn-findings), and touches no code changed
   since the last round or review, is dropped, "repeats a finding an earlier
   review withdrew". In changed code the reason it was withdrawn may no
   longer hold, so there the passes, which were told of it, decide. They
   also decide alone when what changed is unknown (a first review, or a last
   round whose tree is gone). This runs on a one-part review too.
3. In a review in parts, of two findings that will post in different parts and
   are the same issue, the more severe stays; on equal severity one in the
   diff beats one outside it, else the first stays. The other is dropped,
   "duplicate of finding in another part".

A part whose posted findings change here is marked as having a stale summary.

### Stale summaries

A part's summary is stale when it was written before something changed what
posts: with choosing, a kept finding was held back or was ranked but won't
post; without, a kept finding won't post; or settling dropped one of its
posted findings.

## Summary

- One part with a summary that isn't stale: its summary stands.
- Otherwise one [summary call](exact-text.md#the-summary-of-a-review-in-parts-or-a-one-part-summary-written-again)
  on the `summary` stage model. Its shared input is the intent only, with no
  tools. `{parts}` is, for each part, `### Part {i}: {summary}`, then
  `Score {s}: {reason}` (or a note that the part's summary predates what
  posts), then its posting findings as `- [{severity}] {file}:{line} {title}`
  and its still-open earlier findings as `- [earlier open, {severity}] …`;
  then the open earlier findings on files not checked this time. Held-back
  and below-threshold findings are left out, so the summary agrees with what
  posts. Retried once from the start if unreadable.
- If it fails on a one-part review, the old summary stands with a warning. On
  a review in parts, the review fails.
- The model's overall score is capped at the lowest score of any part whose
  summary isn't stale. This becomes `modelScore`.

### Diagram check

GitHub shows a Mermaid diagram it can't parse as "Unable to render rich
display"; before this check about 1 posted diagram in 16 failed (measured).

1. Strip a surrounding code fence.
2. Parse with Mermaid's own parser, in a worker with a 30-second limit (tuned
   over time). If the parser itself can't run, times out or crashes, post the
   diagram unchecked and say so in the progress.
3. If it fails, try again with backticks removed (a label opening with a name
   written as code is read as Markdown).
4. If that fails, one [redraw call](exact-text.md#drawing-a-diagram-again)
   with the parser's error (`summary` stage, intent-only shared input, no
   tools, answer schema `{diagram}`). Check the new one the same way.
5. If it still fails, post without a diagram and give the parser's error in
   the progress.

## Score

### Shipping

A finding is about what ships when its category is `bug`, `security`,
`performance`, `reliability` or `compatibility` (or missing), and its file
(the renamed path when followed) matches no `nonShippingPaths` glob. So a
bloat finding, which the prompts ask for as `maintainability`, is reported
without taking the score below 4 or starting another round of fixes.

### The 1 to 5 score

Worked out from everything open after the review: what shows, plus the
earlier findings still open.

| Score | When |
| --- | --- |
| 1 | A shipping `critical` is open. |
| 2 | Else a shipping `major` is open. |
| 3 | Else a shipping `minor` is open, unless the policy makes it 4. |
| 4 | Else anything is open (low findings, non-shipping findings), or shipping minors under: `hybrid` when the model's own score is 4 or more; `high-confidence` when no shipping minor is high confidence (missing confidence counts as high). |
| 5 | Nothing is open. |

`strict` is the policy with neither exception. Under `hybrid`, the model's
score counts only when the model ran and every open earlier finding was
actually checked this time.

The reason shown is the model's own when the worked-out score equals the
model's and the model gave a reason; otherwise a fixed sentence for the score.
The model's score and reason are kept as `modelScore` and `modelScoreReason`.

| Score | Sentence |
| --- | --- |
| 5 | `Nothing is open.` |
| 4, shipping minors open under `high-confidence` | `Only medium-confidence minor notes remain (high-confidence policy).` |
| 4, shipping minors open under `hybrid` with the model's score 4 or more | `Model judged the remaining minor findings safe to merge.` |
| 4 otherwise | `Only low findings, or ones about docs, tests, non-shipping paths, maintainability or style, are open.` |
| 3, 2, 1 | `A {minor\|major\|critical} problem in what ships, such as: {title}.` or, with several, `{n} {severity} problems in what ships, such as: {title}.` The title is the first such finding's, on one line, without a final full stop |

### Health and burden

`burden` is the sum over open findings (rounded to 2 decimals):

| Open finding | Weight |
| --- | --- |
| Non-shipping, any severity | 0.4 |
| Shipping critical | 12 |
| Shipping major | 5 |
| Shipping minor, high or unset confidence | 2.0 |
| Shipping minor, medium confidence | 1.2 |
| Shipping minor, low confidence | 0.6 |
| Shipping low | 0.3 |

`health` is 100 with nothing open, else round(100 · e^(−burden ÷ 10)) clamped
to 5..99. All weights are tuned over time. Health shows progress across
rounds while the 1 to 5 score sits still.

### Sorting

Final order: kept first, then severity, then file, then line.

## JSON output

`swarmreview review -f json` prints one object. CI scripts read it, so its fields
are kept stable.

- `base`, `baseRev`, `head`: the base as named, the merge base, the head.
- `config`: the effective settings.
- `files`, `leftOut` (when some were left out): `[{path, oldPath, status}]`.
- `skipped`: `[{path, reason}]`, reason `ignored`, `binary`, `too large` or
  `minified`.
- `findings`: every finding (see below), sorted as in [Sorting](#sorting).
- `shown`, `folded`: finding ids.
- `summary`, `highlights`, `diagram`, `score`, `scoreReason`, and when known
  `health`, `burden`, `modelScore`, `modelScoreReason`.
- `earlier`: `[{ref, status (open, fixed, withdrawn, outdated), reason, checked?, resolvedFile?}]`.
- `warnings`: strings.
- `context`: `[{kind, path, startLine, endLine, reason}]`.
- `batches`: the number of parts.
- `scope` for a `changed`/`light` later round: `{since, reviewed, of, light?}`.
- `usage`: `{inputTokens, outputTokens, cacheReadTokens, cacheWriteTokens, toolCalls}`;
  `usageByStage`: the same by stage (or `other`) plus `model`, `calls` and
  `costUsd` when known.
- `chooseFailed` when choosing failed or posted nothing and the kept findings
  were posted instead.
- `rounds` for a run in the checkout: `{branch, rounds, refs (finding id →
  L-id), stillOpen (tracked findings), settled ([{finding, status, reason}]),
  recorded}`; or `pullRequest` once the run is on the pull request: the same
  fields plus `number`, `summaryUrl` after a post, `postFailed`.

A finding: the [answer schema's](exact-text.md#answer-schema) fields
(`file, line, endLine, severity, category, title, explanation, evidence,
suggestion, confidence`) plus `id` (integer), `kept`, `verifyReason`,
`inDiff`, and when set `rank`, `mergedInto`, `heldBack` (the round label),
`sinceLast`, `pass`.

The server's result event carries the same review result before the CLI adds
`files` in this shape, `shown`, `folded`, `rounds` and `pullRequest`; it has the
full diff files instead, its `base` is the base as the client named it, and the
event's `rounds` (for MCP runs) is `{on, rounds, refs, stillOpen, settled}`.
