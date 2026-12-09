# Server

Part of [SPEC.md](../SPEC.md#server). `swarmreview serve` runs swarmreview as a shared
service for one team: people, CI jobs and agents review on it. It holds the
model keys, clones, indexes and knowledge bases, and logs every review.

The server is for internal use. Every token belongs to someone on the team,
and every token sees every review and the usage totals; there are no admin
tokens or per-user visibility rules. Tokens name who asked, for the log,
daily limits, uploads and MCP rounds. Run it on a private network or VPN, or
behind a proxy that adds TLS: it speaks plain HTTP.

## Tokens

- A token is `swarmreview_` + base64url of 24 random bytes, shown once when made.
- `tokens.json` maps the SHA-256 (hex) of each whole token string to its
  name: `{"<hash>": "name", ...}`, names matching `[\w.@-]+`. Mode 0600,
  written with 2-space indentation by rename, read on every request, so
  adding or removing a token applies at once. (Older files may hold
  `{"name": ..., "admin": true}` entries; read them as the name.)
- A `tokens.json` that can't be read refuses every request with a clear
  error (status 500 and a message naming the file), and says so in the log.
- `swarmreview token add|list|remove` manage it on the server's own disk.

## HTTP API

JSON in and out; errors are `{"error": "..."}`. Every route but
`GET /v1/health` needs `Authorization: Bearer {token}`; a missing or unknown
token gets 401. Request bodies are capped at 200 MiB; a larger body gets 413
before it is read in full.

| Route | Does |
| --- | --- |
| `GET /v1/health` | `{"ok": true}`. No auth. |
| `GET /v1/capabilities` | `{execute, executeReason?, uploads}`: whether this server runs code (`executeReason` `disabled` or `no-confinement`) and takes uploads. The client asks only when `--execute` or `--upload` is used, before packing, so an unsupported flag fails before anything is sent. A client treats an answer it can't use (404, bad body, 10 s timeout) as unknown and carries on. |
| `POST /v1/reviews` | Start a review and stream it (below). |
| `GET /v1/reviews/{id}` | Rejoin a review: a stream again while it runs (the last progress line resent), or its one result line when it finished within the last hour; else 404. |
| `DELETE /v1/reviews/{id}` | Stop a review the token started. 200 `{cancelled}`. For a well-formed id the server has no job or kept result for (an upload still in transit), 202, remembered for 10 minutes so it never starts. 404 otherwise, including another token's review. |
| `GET /v1/reviews` | List reviews, newest first (below). |
| `GET /v1/reviews/{id}/status` | One review in the list's shape, plus live details (below). |
| `GET /v1/usage?by=user|repo|day&since=` | Usage totals by key (below). |
| `POST /v1/feedback` | File feedback (see [Feedback](../SPEC.md#feedback)). |
| `POST /mcp` | MCP over Streamable HTTP (below). |

### Starting a review

Checks, in order: 503 while restarting; 429 past the token's daily limit;
400 for a body it can't read; 403 for an upload when uploads are off; 409 when
the client already cancelled this id.

Body:

| Field | |
| --- | --- |
| `repo` | `owner/name` (letters, digits, `_.-`, no `.` or `..` parts) |
| `head`, `base` | Full 40-hex commit ids; `base` is the merge base |
| `baseName` | The base as the client named it, shown in the result |
| `bundle` | Base64 git bundle: the commits origin doesn't have (`HEAD --not --remotes=origin`), or with `upload` the whole history of `HEAD` |
| `upload` | Boolean; needs a bundle |
| `patch` | Base64 binary diff of uncommitted work against `HEAD`, untracked files included (made with a throwaway git index) |
| `description` | The intent |
| `issues` | The [issues the change names](review.md#linked-issues), read by the client and sent as it cut them: `[{number, title, state, body}]`. Anything but a list is refused (400). An entry is dropped unless it has both an integer `number` and a string `title`; the first 5 are kept, each `title` cut to 300 characters, `body` to 4,010 (a body that isn't a string reads as empty), and `state` read as `open` unless it is `closed` |
| `earlier` | Earlier findings still open, with replies; a `commit` that isn't 7–40 hex is dropped |
| `withdrawn` | The run's [withdrawn findings](review.md#withdrawn-findings): `[{file, line, endLine, title, reason, commit?}]`. Anything but a list is refused (400). An entry is dropped unless it has all of a string `file`, a string `title` and an integer `line`; the last 200 are kept, each `title` cut to 500 characters and `reason` to 2,000 (one that isn't a string reads as empty), an `endLine` that isn't an integer read as null, and a `commit` that isn't 7–40 hex dropped. These cuts add no mark |
| `since` | `{label (≤ 40 chars), changed, start?}`: what changed since the last round, and the [run's start](rounds.md#the-changes-size) as `{label (≤ 40 chars), size}` with `size` as a [history row's](github.md#hidden-markers). A `start` that isn't so formed is left out; without a well-formed `changed`, `since` is ignored whole |
| `options` | `swarm`, `verifyEach`, `execute`, `tier`, `effort` (every stage), `kb` (false turns the knowledge base off), `model` (ignored, with a progress note saying the server reviews by tier) |

The client may send header `swarmreview-review-id: {uuid}`; the server uses it when it
is a lower-case UUID not already in use, else makes one, and returns the id it
used in the same response header. The client packs the change within 200 MiB
less min(8 MiB, a eighth) of room for the rest (counting base64 as
⌈bytes ÷ 3⌉ × 4), and refuses before sending when it doesn't fit, naming the
five largest files. A shallow clone can't be uploaded, and the base must be an
ancestor of `HEAD`.

### The stream

`200`, `application/x-ndjson`, no caching; one JSON object per line:

- `{"type":"progress","message":"..."}`
- `{"type":"result","result":{...},"rounds"?:{...}}`
- `{"type":"error","message":"..."}`

A bare newline every 20 seconds keeps it alive. It ends after the result or
error. Progress messages start with different first words, since a client not
on a terminal prints a line only when its first word changes. While queued the
first line is `every reviewer is busy; waiting, {n} ahead in the queue`.

**Client side.** 90 seconds of silence (`SWARMREVIEW_QUIET_SECONDS`) counts as a
dropped connection, as does a connection error on the POST itself. The client
prints `reconnecting` and rejoins with `GET /v1/reviews/{id}`, waiting 1 s
and doubling to 15 s between tries, for up to 5 minutes from the last new
progress. 404 or 401 stops it. If it gives up, it says how long the review had
run, its last step, and that nothing was posted, and sends `DELETE` (unless the
server reported an error). Ctrl-C or a timeout that kills the client sends
`DELETE` too (3 s timeout), so a review nobody waits for stops spending.

### Running a review on the server

1. Under a lock per repository: fetch `+refs/heads/*:refs/remotes/origin/*`
   with prune (no tags); fetch a missing commit by id. A fetch the server's
   GitHub login can't read fails with "the server's GitHub login can't read
   {repo} ({git's message}): `swarmreview review --upload` sends the code itself";
   any other fetch failure says the server can't fetch and to try again.
2. Fetch the bundle into a temporary ref (deleted after).
3. Take a free worktree from the repository's pool (a new one when all are
   busy), check out `head` detached and forced, clean it, apply the patch.
4. Bring the worktree's index up to date, then review as on a laptop, at the
   tier's settings over the repository's own (read at the base), plus the
   client's options. The repository's `related` entries are cloned by name;
   their `path` is ignored. A review the server started itself
   (`start_review`) first reads the
   [issues the change names](review.md#linked-issues) with the server's
   `gh`, from its pull request, description and commits; one from a client
   uses the `issues` it sent.
5. Stream progress; keep the result.

Uploads go into a clone of their own per token and repository name, never
touching the clone of GitHub's repository by that name or another token's.
They get no knowledge base.

**Queue.** First in, first out, `--concurrency` at once (default 4). A queued
review whose client left more than 6 minutes ago (the client tries for 5)
doesn't start. A review that runs past `--review-timeout` (45 minutes, not
counting the queue) is stopped at once, its model calls cut off, and logged
as failed with what it spent: "the review ran over 45 minutes, the server's
limit, and was stopped".

**Restart.** On stop: stop every review and knowledge-base update, tell their
clients the server is restarting, turn away new work with 503, wait up to 2
seconds, log the stopped ones as "the server restarted during the review".

### Tiers and fallbacks

A review's tier is the one it asks for, else the repository's `tier` at the
base, else `standard`. The repository's `model` and a client's `--model` are
not followed: what a review spends on the server's keys is the server's to
say.

- **Routing a tier for a while.** `tiers.json` in the server's folder maps a
  tier to another (`{"standard": "flex"}`). Read for each review and each
  knowledge-base update, so it applies from the next one and stops when the
  file is removed. One hop only. Invalid entries are skipped and logged once.
  Each review routed is told so in its progress and logged at the tier it ran
  at.
- **Fallback.** When a tier's model fails a review (unavailable, a usage limit,
  an answer that can't be read), including part way through once findings are
  in, the review is made again on the tier's fallback model, with a progress
  line `falling back: {model} failed ({why}), so this review runs on {fallback}`
  and a warning. Not for a review that was stopped or failed for a reason that
  isn't the model's. A tier with no fallback fails.
- **Holding a model.** After a model is found unavailable, reviews skip
  straight to its fallback for 5 minutes, or 30 after a usage limit, and are
  told when it will be tried again. A success clears the hold. A failure that
  says nothing about the next review (one unreadable answer) holds nothing.
- A partial failure that loses only a secondary pass (the ensemble hunter)
  completes with a warning instead.

### Listing reviews

`GET /v1/reviews` answers `{"reviews": [...], "next"?: "..."}`, newest first:
reviews queued and running, then the usage log. Every token sees every
review.

| Query | |
| --- | --- |
| `state` | Comma-separated `queued`, `running`, `done`, `failed` |
| `user` | One token name's |
| `repo` | `owner/name`, or `upload:owner/name` |
| `since`, `before` | A date or ISO time |
| `limit` | 1 to 500, default 50 |
| `cursor` | The `next` of the previous page (`{at}~{id}`), with the same queries |

Each review: `id`, `kind` (`review` or `kb`), `user`, `repo`, `head`, `at`,
`seconds` (queue included), `state`, `tier`, `model`; while running
`startedAt`, `step`, `stage`; when done `score`, `findings` (by severity),
`files`, `additions`, `deletions` (a knowledge-base update has `pages`); when
failed `error`; `tokens` and `stages` (by stage with model); `costUsd` and
`costAtListPrice`.

`/status` adds, while queued or running: `estimate` (`medianSeconds`,
`p90Seconds`, `reviews`, the `tier` and size `band`), `throttle` (`retries`,
`last`, `at`), `slowCall` (`stage`, `seconds`, `usualSeconds`),
`timeoutSeconds`, `load` (`running`, `limit`, `queued`). When finished,
`result`: the review's summary, score, warnings, settings and every finding,
`shown` (the ids it showed), and each changed file's path, status and size in
place of the diff. Results are kept 30 days; after that the review is listed
without `result`.

**Estimate.** From the usage log's successful (`ok`) reviews of the last 14 days,
knowledge-base updates left out, at the same tier, or every tier's while the
review's tier isn't known yet (newest 200, at least 5): median and 90th percentile (nearest rank)
of `seconds`, matched first on size band (changed lines under 200, under
1,000, or more) when that band has 5. With fewer, no figure; once the review
has run 10 minutes, or while the server is full, it falls back to the general
"15–35 minutes" text. All these numbers are tuned over time.

**Throttling** counts every retry notice the model caller raised, with the
last one and when. **A slow call** is one running more than 3 times the median
of the review's finished calls of the same stage (at least 2) and at least 5
minutes, or 15 minutes (a third of the time limit) with none to compare.

### Usage

`GET /v1/usage` answers one row per key: `key`, `reviews`, `errors`,
`findings`, `medianSeconds`, the four token counts, and `byStage`
(`model`, `calls`, tokens, `toolCalls`, `costUsd`). Reviews that never left the
queue count toward nothing. `swarmreview usage` prints it.

## The usage log

`usage.db`, SQLite.

- `reviews`: `id` (text, key), `at` (ISO text), `user`, `repo`
  (`upload:owner/name` for uploads), `head`, `status` (`ok`, `error`,
  `unstarted`), `error`, `seconds` (real), `files`, `additions`, `deletions`,
  `score` (integer or null), `critical`, `major`, `minor`, `low`,
  `inputTokens`, `outputTokens`, `cacheReadTokens`, `cacheWriteTokens`,
  `options` (JSON: `tier`, `model`, `models`, `swarm`, `verifyEach`,
  `execute`), `stages` (JSON by stage: `model`, `calls`, the four token
  counts, `toolCalls`, `costUsd`; default `{}`). Indexed on `at`. Kept for
  good.
- `results`: `id`, `at`, `result` (JSON). Kept 30 days.
- Knowledge-base updates are logged as user `(knowledge base)`, `files` = pages
  rewritten.
- A review that failed before leaving the queue spent nothing: `unstarted`,
  listed as failed, counted in no total or daily limit, and at most 100 a token
  a day are logged.
- `results/{id}.json` holds each finished stream's last event for an hour, for
  rejoining.

Findings quote the code they are about, so the log holds as much of a
repository as its reviews said.

## Daily limit

`--max-reviews-per-day`: reviews a token may start in a UTC day, counting
logged reviews that started plus those running or reserved. More get 429 with
a message saying why. Unset by default.

## Knowledge-base upkeep

After each successful review of a repository fetched from GitHub, the server
brings its knowledge base up to its default branch (`origin/HEAD` as the
review's fetch left it), unless one ran in the last hour (counted from when it
ended) or one is running. Updates run one at a time across all repositories,
apart from the review queue, on a worktree from the pool. The first builds the
whole knowledge base. Updates are logged like reviews; one stopped by a
restart before its model started isn't. `--no-kb-updates` turns this off.

## Uploads

`swarmreview review --upload` sends the whole history for a repository the server
can't fetch. Kept 7 days after the upload's last review (`--keep-uploads`),
checked at start, every hour and when an upload arrives. At most 10 per token:
an eleventh evicts the least recently reviewed one that isn't busy, or is
refused while all ten are. Old histories under the same name that no review
uses are deleted. `--no-uploads` refuses them with 403.

## Folder layout

| Path | Holds |
| --- | --- |
| `tokens.json` | Tokens (hashed) |
| `tiers.json` | Tier routes (optional) |
| `usage.db` | The usage log and results |
| `results/` | Each finished review's last event, for an hour |
| `rounds/` | MCP rounds, per token and run |
| `checkouts/repos/{owner__name}` | A full clone per repository |
| `checkouts/worktrees/{owner__name}-{n}` | The worktree pool |
| `checkouts/indexes/…` | An index per worktree |
| `embeddings.db` | The shared embedding cache |
| `related/` | Clones of related repositories |
| `uploads/{token}-{hash}/{owner__name}/` | Uploads, each with its own clone, worktrees, index and `last-reviewed` |

Knowledge bases are not in the server's folder: they live under `kb/` in
swarmreview's home, as on a laptop.

## MCP

Both MCP servers speak JSON-RPC 2.0 with `initialize` (answering the client's
protocol version when it is one of `2025-11-25`, `2025-06-18`, `2025-03-26`,
`2024-11-05`, else the newest), `ping`, `tools/list` and `tools/call`.
Unknown method −32601, unknown tool −32602, a tool that throws is a result with
`isError` and the message. Notifications get 202 with no body. Batches are
answered. Tool output is text. Instructions are in
[exact-text.md](exact-text.md#mcp-instructions).

### Server tools (`/mcp`, stateless Streamable HTTP, POST only)

They review what has been pushed and never post.

- **`start_review`** `{repo (required), pr?, head?, base?, description?, tier?, replies?, fresh?}`.
  `pr` must be a positive integer; give `pr` or `head`, not both. `head` is a
  branch name pushed to GitHub, not a commit. `replies`:
  at most 50 `{finding, text}`, each text at most 4,000 characters.
  - A pull request is fetched as `refs/pull/{n}/head`; its base is `base`,
    else the pull request's base (`gh api repos/{repo}/pulls/{n}`, needing
    the server's `gh` or `GH_TOKEN`), else `origin/HEAD`. A branch name must
    be a valid branch name and is read from `origin`.
  - A run already queued or running gets 409, naming it.
  - Replies to a run the token never had are refused.
  - The review gets the run's open earlier findings, its
    [withdrawn findings](rounds.md#withdrawn-findings), what changed since the
    last round and the [run's start](rounds.md#the-changes-size), as a client
    would send them.
  - Answers `Started swarmreview review {id}[ at the {tier} tier| at the {tier} tier ({asked} reviews run at {tier} on this server for now)]: {head, 12} against {base name} (merge base {base, 12}). {round note} It takes a few minutes; call get_review with this id to follow it.`
- **`get_review`** `{id (required), wait_seconds? (0–50, default 30)}`. While
  pending: `Review {id} of {repo} at {head} is {queued|running}[ at the {tier} tier][: {step}] (queue position {n}; {m}m {ss}s elapsed; {a}/{b} reviewers busy, {q} queued). Call get_review again to wait for it.`
  and the estimate, throttling and slow-call sentences. When done: the review
  as Markdown, the earlier findings, the box in a fence, and the closing text.
  Reads any review kept in the log, not only the last hour's.
- **`list_reviews`**: one line per review,
  `- {id}  {repo} {head}  {state} [pos {n}, {m}m elapsed]: {step}  ({at})`.
- **`cancel_review`** `{id}`: `Review {id} stopped.`
- **`swarmreview_usage`** `{by, since}`: `- {key}: {n} reviews, {e} failed, {t} tokens`.
- **`send_feedback`**: as [Feedback](../SPEC.md#feedback).

The 50-second wait keeps each call under the usual 60-second tool timeout.

### Checkout tools (`swarmreview mcp`, stdio)

Newline-delimited JSON on stdin and stdout; anything else the CLI prints goes
to stderr. They review the checkout an agent is working in, as `swarmreview review`
does, on `$SWARMREVIEW_SERVER` when set, else on this machine.

- **`review`** `{tier (required), path?, replies?, post?, pr?, committed?, base?, intent?, fresh?, upload?}`.
  One review per checkout and branch at a time. Waits up to 45 seconds for
  the change to be packed and sent, then answers with the id and round
  (`Started swarmreview review {id} at the {tier} tier: …`), or that it is still
  getting the change ready. The local id is also the server's review id.
  `intent` is cut at 20,000 characters.
- **`get_review`** `{id, wait_seconds? (0–50, default 30)}`: progress (and, on a
  server, the estimate, throttling and slow calls from `/status`), or the
  result as `swarmreview review -f markdown` shows it, each finding with its id, then
  the box and the closing text.
- **`reply`** `{finding, text, path?}`: as `swarmreview reply`.
- **`cancel_review`** `{id}`: stops it, on the server too. Refused once it is
  posting to the pull request.
- **`send_feedback`**.

Closing the tools stops the reviews still running, giving a post up to a
minute to finish.
