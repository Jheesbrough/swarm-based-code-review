# Swarm-based code review

A code reviewer for a team. It indexes a repository, gathers the code around a
change, and has a model find problems in several focused passes, check each
one against the code, choose what is worth a comment, and score the change 1
to 5. Reviews run on a laptop or on a shared server. A branch is reviewed in
rounds until it converges, and the review can be posted on the pull request.
Its command is `swarmreview`, and that is what it is called below.

Always read settings, review rules and instruction files from the merge base, never from the branch under review.
Never let a repository choose where code or tokens are sent: the server address comes only from flags and the environment.
Never use a login found on the machine for model calls: only credentials given in the environment.
Never load the machine's agent configuration (settings, instruction files, skills, plugins, MCP servers) into a model call.
Always keep the shared input of a review's calls byte-identical, with one cache-marked prefix, one answer schema and one session.
Never drop a finding silently: a finding or earlier finding without a verdict is kept, marked not checked.
Never drop part of an answer to make it fit the schema: put right only slips that lose nothing, else ask again.
Never post the same problem twice: not an earlier finding still open, not another part's finding.
Never raise a withdrawn finding again while the code it is about stays as it was.
Always work the score out from what is open, not take the model's.
Always count earlier findings still open in the score and in `--fail-on`.
Never follow a symlink or read a file outside the repository, `.git` or (in the working tree) a file git ignores.
Never run the change's code unconfined: no network, no writes outside the copy, no credentials.
Never upload a repository's whole history unless the person asks.
Never read an issue from a repository other than the one under review: the login reading it may see what the change's author can't.
Never post to GitHub from the server: posting uses the person's own GitHub login.
Never trust a hidden marker, summary or reply on a pull request from anyone but the poster, a bot, or someone who can write to the repository.
Never shorten the findings that later reviews read back from a pull request.
Never print, log or file a token; store only its hash.
Always send progress to stderr and the review to stdout.
Always ask a model host that offers it to keep no data, since reviews send private code.

## Map

```mermaid
flowchart LR
  CLI["CLI"] --> Input["Review input"]
  MCPc["Checkout tools"] --> CLI
  Plugin["Claude Code plugin"] --> MCPc
  Plugin --> Server
  Action["GitHub Action"] --> CLI
  CLI -->|"--server"| Server["Server"]
  Server --> Input
  Input --> Index["Index"]
  Input --> Ctx["Context gathering"]
  Ctx --> Index
  Ctx --> KB["Knowledge base"]
  Ctx --> Rel["Related repositories"]
  Input --> Find["Finding passes"]
  Find --> Ver["Verification"]
  Ver --> Choose["Choosing"]
  Choose --> Settle["Settling"]
  Settle --> Sum["Summary"]
  Find --> Caller["Model caller"]
  Ver --> Caller
  Choose --> Caller
  Sum --> Caller
  Caller --> Tools["Review tools"]
  Tools --> Sandbox["Sandbox"]
  Tools --> Index
  Sum --> Rounds["Rounds"]
  Rounds --> GH["GitHub poster"]
  CLI --> Feedback["Feedback"]
  Server --> Feedback
```

| Part | Specified in |
|---|---|
| CLI | [Parts](#cli), [Interfaces](#interfaces) |
| Index | [Parts](#index) and [spec/index.md](spec/index.md) |
| Context gathering | [Parts](#context-gathering) and [spec/context.md](spec/context.md#context-gathering) |
| Knowledge base | [Parts](#knowledge-base) and [spec/context.md](spec/context.md#knowledge-base) |
| Related repositories | [Parts](#related-repositories) and [spec/context.md](spec/context.md#related-repositories) |
| Review tools | [Parts](#review-tools) and [spec/context.md](spec/context.md#review-tools) |
| Sandbox | [Parts](#sandbox) |
| Model caller | [Parts](#model-caller) |
| Review input | [Parts](#review-input) and [spec/review.md](spec/review.md#review-input) |
| Finding passes | [Parts](#finding-passes) and [spec/review.md](spec/review.md#finding-passes) |
| Verification | [Parts](#verification) and [spec/review.md](spec/review.md#verification) |
| Choosing | [Parts](#choosing) and [spec/review.md](spec/review.md#choosing) |
| Settling | [Parts](#settling) and [spec/review.md](spec/review.md#settling) |
| Summary | [Parts](#summary) and [spec/review.md](spec/review.md#summary) |
| Rounds | [Parts](#rounds) and [spec/rounds.md](spec/rounds.md) |
| GitHub poster | [Parts](#github-poster) and [spec/github.md](spec/github.md) |
| Server | [Parts](#server) and [spec/server.md](spec/server.md) |
| Checkout tools | [Parts](#checkout-tools) and [spec/server.md](spec/server.md#checkout-tools-swarmreview-mcp-stdio) |
| Feedback | [Parts](#feedback) |
| Claude Code plugin | [Parts](#claude-code-plugin) |
| GitHub Action | [Parts](#github-action) |
| Prompts and model-facing text | [spec/exact-text.md](spec/exact-text.md) |

## Parts

### CLI

| Goal | One entry point for people, CI and the other parts |
|---|---|
| Does | Parses commands and flags, finds the repository root, runs a review here or on a server, prints the result, sets the exit status |
| Knows | Flags and the environment; nothing it keeps itself |
| Talks to | Review input (local), Server (with `--server`), Rounds, GitHub poster, Feedback |
| Fails | Exit status 2 with a one-line reason on any error; 1 when `--fail-on` matches; 0 otherwise. A failed post is status 2 after the review is printed, whatever `--fail-on` says |

Commands are listed under [Interfaces](#interfaces). Progress goes to stderr
and the review to stdout, so `swarmreview review -f json > review.json` is clean
JSON. Outside a terminal a progress line is printed only when its first word
changes.

### Index

| Goal | Let a review find the code related to a change |
|---|---|
| Does | Keeps a per-checkout store of files, chunks, definitions, references, a lexical index and (optionally) embeddings; answers lexical, similarity and hybrid search |
| Knows | The files git knows in the checkout; never ignored files |
| Talks to | Context gathering and Review tools (queries); an embedding provider |
| Fails | No embedding runtime or key: carries on with symbols and lexical search, says so once. A file it can't read or parse is indexed as text or skipped with a reason |

Before each review the index is brought up to date with the working tree,
re-reading only files whose size or time changed. Detail:
[spec/index.md](spec/index.md).

### Context gathering

| Goal | Give the model the code a reviewer would open beside the diff |
|---|---|
| Does | Collects changed files, callers of removed and changed definitions, importers of moved or deleted files, definitions the new code uses, and similar code; ranks them and fits them to a token budget |
| Knows | The diff, the index, the merge base's version of changed files |
| Talks to | Index, Related repositories; feeds Review input |
| Fails | No index (`--no-index`): changed files only. A name used more than 150 times is skipped as too generic (tuned over time) |

References are matched by name, not resolved by type, so a common name can
link to the wrong definition; such callers are marked as possibly another
symbol. Detail: [spec/context.md](spec/context.md#context-gathering).

### Knowledge base

(optional)

| Goal | Tell a review what each area of the product must keep doing, which the diff can't show |
|---|---|
| Does | Plans areas of the product, writes one page per area by reading the code, keeps the pages current after merges, fits the touched pages into a review, serves the rest through a tool |
| Knows | Pages per repository (keyed by its first commit), each build tied to the commit it describes |
| Talks to | Model caller, Review tools (to write pages); Review input (pages into the prompt) |
| Fails | No build at or before the base: the review runs without one. A build behind the base: a warning. A stopped build resumes |

Detail: [spec/context.md](spec/context.md#knowledge-base).

### Related repositories

(optional)

| Goal | Catch changes that break the other side of an API (an app and its backend) |
|---|---|
| Does | Reads configured repositories of the same owner at their default branch as of the change's base; adds the code that mentions the change's API paths, their knowledge-base index, and tools to read them |
| Knows | Its clones; never another owner's repository or an arbitrary folder |
| Talks to | Context gathering, Review tools, Knowledge base |
| Fails | A repository that isn't allowed, can't be cloned or has no commit old enough is left out with a progress note |

Detail: [spec/context.md](spec/context.md#related-repositories).

### Review tools

| Goal | Let the model follow a lead the prompt doesn't settle |
|---|---|
| Does | Serves read-only tools: `read_file`, `grep`, `git_history`, `symbol`, `search`, `knowledge`, related repositories' tools, and `run` when execution is on |
| Knows | The side of the diff under review, the index, the merge base for history |
| Talks to | Index, Knowledge base, Related repositories, Sandbox; called by the Model caller |
| Fails | Every error is returned to the model as text; nothing throws into the review |

The number of rounds is capped by `investigate`. The tools are the same on
every call of a part, so later calls still read the shared input from the
cache. Detail: [spec/context.md](spec/context.md#review-tools).

### Sandbox

(optional)

| Goal | Let a review run the change's code to settle what it computes |
|---|---|
| Does | Makes a throwaway git worktree of the reviewed commit (plus uncommitted and untracked work), links installed dependencies, and runs shell commands in it, confined |
| Knows | The copy and its own temporary folders |
| Talks to | Review tools (`run`) |
| Fails | Where it can't confine code, `--execute` refuses; a repository's `execute` setting reviews without running code, with a warning |

- **When.** With `execute` (or `--execute`) and `investigate` above 0. One copy
  per review, made on the first `run`, removed when the review ends.
- **The copy.** `git worktree add --detach` at the reviewed commit; dirty
  files copied in (symlinks kept as links); `node_modules`, `.venv` and
  `venv` up to 3 levels deep linked from the checkout; a `.tmp/` folder.
- **Confinement.**
  - No network. On Linux the copy gets a loopback of its own; on macOS
    loopback is the host's, so it is closed too. Unix sockets only inside the
    copy and temporary folders.
  - No writes outside the copy, temporary folders and `/dev`. swarmreview's own
    folder and the original checkout are read-only. Toolchain caches are
    read-only; commands get caches inside the copy.
  - No credentials: `~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.config/gh`,
    `~/.netrc`, `~/.npmrc`, `~/.git-credentials`, `~/.docker`, `~/.kube`,
    keychains (and on macOS the keychain service and the `security` tool),
    agent config folders, the checkout's git config (shared and per
    worktree), ignored files that commonly hold credentials (`.env`, `.env.*`,
    `.envrc`, `.npmrc`, `.pypirc`, `.dev.vars`, keys, certificates,
    service-account JSON), and swarmreview's indexes, knowledge bases, tokens and
    logs. swarmreview's home stays readable (read-only) apart from those. On a
    server, nothing in its folder but the checkout under review.
  - A minimal environment without keys: `PATH`, `HOME`, `USER`, `LANG`,
    `LC_ALL`, `TERM`, `SHELL`, Go, Java, Android, pnpm and nvm locations;
    plus `CI=1`, `NODE_ENV=test`, `TMPDIR` and caches inside the copy,
    `GOFLAGS=-mod=mod`, `GOPROXY=off`, `GOTOOLCHAIN=local`, `NO_COLOR=1`.
- **macOS**: `sandbox-exec` with the profile passed on its command line, never
  written into the copy where the code it confines could rewrite it.
- **Linux**: bubblewrap: the filesystem read-only, the copy writable, new
  network, process and IPC namespaces, dies with its parent.
- **Running**: `/bin/sh -c` in its own process group; 60 seconds by default, at
  most 180 (tuned over time); the whole group is killed at the limit. Output
  over 12,000 characters keeps the first 4,000 and last 8,000 with `[...]`.

### Model caller

| Goal | Make one model call the same way whatever the provider |
|---|---|
| Does | Sends system prompt, shared input and prompt with tools and an answer schema; runs the tool loop; returns the checked answer and its token use |
| Knows | The review's session id, the stage, the model and effort for the stage, credentials from the environment |
| Talks to | Review tools; a model provider |
| Fails | Raises on a call that can't be answered: unreadable after the repair turn, silent for 20 minutes, the provider unavailable or past its usage limit, a refusal (with its category) |

Every adapter must:

- **Take a call** of: stage (`find`, `sweep`, `ensemble`, `verify`, `choose`,
  `summary`, `kb`), system prompt, shared input, prompt, answer schema,
  tools, maximum rounds, effort. The stage picks the model and effort
  (`models`, `efforts`).
- **Share the cache.** Mark the shared input as one cacheable prefix. Send
  every call of a review under one session (and cache key where the API has
  one), so a proxy that spreads requests over several keys keeps a review on
  one key and its cache. Each review gets its own session.
- **Lead and follow.** Tell the caller when a call's answer starts streaming
  (or, on hosts where a cache can be read while it is being written, its first
  token), so the other calls start then and read the cache.
- **Give structured answers** checked against the schema. Where the API
  enforces schemas, use that; otherwise use a `submit_answer` tool and require
  a tool call each turn.
- **Put right slips that lose nothing**, then check again: an earlier
  finding's id written `e2` or `E 2`, or as the bare number of one that was
  listed (`2` for `E2` only when `E2` was listed); a verdict without its
  reason (the finding says the verification pass gave none); a score written
  as a number in text; a summary without its score reason; a list the call
  doesn't use left out. Anything else gets
  [one more turn](spec/exact-text.md#model-caller-messages). Never drop
  anything to make it fit. An earlier finding's missing reason is not a slip:
  it becomes the reply on its thread.
- **Count rounds.** One model turn is one round. On the last round, tool
  results carry the last-round note; past it, tools return an error; three
  turns past, the call stops.
- **Time out on silence.** Stop a call after 20 minutes without a byte from
  the model, the timer paused while swarmreview's own tools run. A slow model still
  writing is left to finish.
- **Count tokens from the stream**, turn by turn (input, output, cache read,
  cache write, tool calls), so a call cut off part way still shows what it
  spent. Record cost where the API reports it; otherwise price the tokens at
  list price and mark it so.
- **Limit processes.** Where each call is a process of its own (Claude Code,
  Codex), at most 24 run at once in one swarmreview process across all its reviews
  (`SWARMREVIEW_MAX_CALLS`); the wait for a slot isn't silence.
- **Stay on one API per review.** Stage models on another API are dropped and
  those stages run on `model`.
- **Report retries** as progress notices (throttling), and report a provider
  that is down or past its usage limit as such, so the rest of the review's
  calls fail at once and a server can fall back.

### Review input

| Goal | Turn a checkout and a base into what every call of a review shares |
|---|---|
| Does | Works out the merge base and the diff, the files left out, the intent (with the issues the change names), the repository rules; splits a large change into parts; assembles each part's shared input |
| Knows | The checkout, the base, earlier findings, withdrawn ones, what changed since the last round and the change's size at the run's start |
| Talks to | Index, Context gathering, Knowledge base, Related repositories; GitHub, through `gh`, for the pull request's base and the issues; feeds Finding passes |
| Fails | No base branch: settings come from the working tree, with a warning. The base of the branch's pull request isn't fetched: origin's default branch, with a warning. Issues that can't be read: the review goes on without them and says so. Nothing to review: no model calls |

Detail: [spec/review.md](spec/review.md#review-input).

### Finding passes

| Goal | Coverage: surface every real problem, leaving filtering for later |
|---|---|
| Does | Runs focused passes in parallel on one cached input (eight focuses, or three lenses), close readings of large changes, the pass over the fixes in later rounds, and optionally a gap hunt and an ensemble hunter on a second model. Code the change doesn't need (bloat) is one of the things they look for |
| Knows | The part's shared input; for the fixes pass, the earlier findings, the withdrawn ones, what changed since and how far the change has grown |
| Talks to | Model caller; feeds Verification |
| Fails | A failed pass is a warning naming what went unreviewed; the review fails only when no primary pass succeeded |

Detail: [spec/review.md](spec/review.md#finding-passes).

### Verification

| Goal | Keep only what is real, introduced by the change and worth fixing; settle earlier findings |
|---|---|
| Does | Checks every candidate against the code (one call, or one checker per finding and a settling call), re-grades severity and confidence, merges duplicates, gives each earlier finding `fixed`, `open` or `withdrawn`, and writes a summary and score |
| Knows | The candidates, the earlier findings with their replies, the findings withdrawn earlier |
| Talks to | Model caller; feeds Choosing |
| Fails | An unreadable answer is asked for once more from the start; a second failure fails the review. A finding without a verdict is kept, not checked |

The bar is adapted from Codex's review rubric and Anthropic's code-review
plugin. Detail: [spec/review.md](spec/review.md#verification).

### Choosing

| Goal | Post what a careful senior reviewer would ask the author to fix, and nothing more |
|---|---|
| Does | Picks which candidates to post, most important first, from the evidence; restates the summary and score for what it posts |
| Knows | Every candidate with verification's note but not its grades; earlier findings still open; findings withdrawn earlier; what other parts post |
| Talks to | Model caller; feeds Settling |
| Fails | On failure, posts verification's kept findings at `minSeverity` and above, with a warning |

Detail: [spec/review.md](spec/review.md#choosing).

### Settling

| Goal | Make what posts and the score consistent and repeatable |
|---|---|
| Does | Holds back small new findings in unchanged code, drops repeats of open earlier findings, repeats of withdrawn ones in unchanged code and duplicates across parts, decides what shows, works out the score, health and burden |
| Knows | The review's findings, earlier findings, withdrawn ones, what changed since the last round, `nonShippingPaths`, `scorePolicy`, `minSeverity`, `minConfidence` |
| Talks to | Feeds Summary and Rounds |
| Fails | Deterministic; when "changed since" is unknown, nothing is held back |

Detail: [spec/review.md](spec/review.md#holding-back),
[duplicates](spec/review.md#settling),
[withdrawn findings](spec/review.md#withdrawn-findings),
[score](spec/review.md#score).

### Summary

| Goal | One summary, highlights, diagram and score that agree with what posts |
|---|---|
| Does | Keeps a part's summary when it still holds, else writes one over what posts; caps the model's score at the lowest part's; checks the diagram with Mermaid's parser |
| Knows | Each part's summary and posting findings, the open earlier findings |
| Talks to | Model caller |
| Fails | A failed rewrite of a one-part summary keeps the old one with a warning; on a review in parts it fails the review. A diagram that won't parse after one redraw is left out |

Detail: [spec/review.md](spec/review.md#summary).

### Rounds

| Goal | Make review-fix-review converge instead of finding new small things forever |
|---|---|
| Does | Keeps each branch's run of reviews: findings with ids, their status and replies, the tree each round saw and the change's size; hands a later round the findings still open and the ones withdrawn; starts a new run when the base, age or branch changes; prints the box, which says when the fixes have grown the change |
| Knows | The run file in the checkout's git folder, or the pull request once the run has moved there |
| Talks to | CLI, Checkout tools, GitHub poster, Settling (what changed since) |
| Fails | Two writers at once: the second save is refused with a warning. Can't read the pull request (offline, signed out): reviews against what the checkout had and records nothing |

Detail: [spec/rounds.md](spec/rounds.md).

### GitHub poster

(optional)

| Goal | Put the review on the pull request the way a human reviewer would |
|---|---|
| Does | Reads back earlier reviews' findings and replies, resolves the fixed and withdrawn ones with a reply, posts a comment on the lines of each new finding and one summary comment that later reviews edit; keeps the withdrawn findings and the run's starting size in that summary |
| Knows | The pull request through the person's `gh`; hidden markers in its comments |
| Talks to | Rounds, CLI, Checkout tools |
| Fails | A resolve call that fails is checked: the thread may be resolved all the same. A refused resolve leaves the thread open and listed so; failed line comments go into the summary; a failed edit posts a new summary |

The first post carries the branch's local rounds onto the pull request (after
two rounds the first post is review 3), and from then on the pull request holds
the run. Detail and fixed formats: [spec/github.md](spec/github.md).

### Server

(optional)

| Goal | One place for a team to review: one set of model keys, warm indexes and knowledge bases, a record of every review |
|---|---|
| Does | Takes reviews over HTTP and MCP, fetches or receives the change, reviews it at a tier, streams progress, keeps results and a usage log, keeps knowledge bases current |
| Knows | Tokens (hashed), clones, worktrees, indexes, knowledge bases, uploads, the usage log, MCP rounds |
| Talks to | CLI, Checkout tools, Claude Code plugin, Model caller, GitHub (read only) |
| Fails | A tier's model fails: the review is made again on its fallback. A client drops: the review carries on and can be rejoined. Over its time limit: stopped and logged. Restart: clients told, reviews logged as stopped |

Detail: [spec/server.md](spec/server.md).

### Checkout tools

| Goal | Let a coding agent review its own branch, unpushed work included, and post it |
|---|---|
| Does | Serves `review`, `get_review`, `reply`, `cancel_review` and `send_feedback` over MCP on stdio, in the agent's checkout, keeping the same rounds as `swarmreview review` |
| Knows | Running reviews for an hour; one review per branch at a time |
| Talks to | CLI internals, Server, Rounds, GitHub poster |
| Fails | A review that has started posting can't be stopped part way; closing the tools gives a post up to a minute |

Detail: [spec/server.md](spec/server.md#checkout-tools-swarmreview-mcp-stdio).

### Feedback

| Goal | Let agents and people report problems with swarmreview itself, once per problem |
|---|---|
| Does | Files feedback as an issue on swarmreview's own repository, or comments on an open one with the same title |
| Knows | The sender's token name, client, swarmreview's version, the review it names when that is the sender's own from the last hour |
| Talks to | GitHub (through the server's `gh`, or the person's without a server) |
| Fails | Not filed: the agent is told to pass it to its user. Maybe filed (a timeout or server error after sending): told not to send it again |

- Input: `kind` (`bug`, `confusing`, `missing`, `slow`, `praise`, `other`),
  `title` (≤ 120 characters, whitespace collapsed), `text` (≤ 8,000), and
  optionally `tool` and `review` (≤ 80 each).
- Matching: open issues labelled `agent-feedback`, titles compared
  lower-cased with every run of other characters made one space.
- A new issue gets the label `agent-feedback`, plus `bug` or `enhancement` for
  those kinds (labels made when missing).
- Body: the text, a blank line, a two-column table (`| | |`, `|---|---|`) of
  what the tools know (kind, tool, sender, client, version, repository,
  branch, commit, tier, state; values whitespace-collapsed, `|` escaped, ≤ 300
  characters), a blank line, `<sub>Sent by an agent with send_feedback, {from}.</sub>`.
- Anything that looks like a secret is cut first: GitHub tokens, API keys
  (`sk-ant-`, `sk-or-`, `sk-proj-`), Slack tokens, AWS key ids, swarmreview tokens,
  `Bearer`/`token` followed by a long value, and the sender's own known
  secrets.
- At most 6 an hour per token on a server, or per machine without one. One
  that surely failed isn't counted; one that may have been filed is.

### Claude Code plugin

(optional)

| Goal | Make reviewing with swarmreview the step before every push for a coding agent |
|---|---|
| Does | Starts the checkout tools, connects the server's MCP tools with the person's token, and teaches the review loop as a skill |
| Knows | Where the CLI is built; how to find the token |
| Talks to | Checkout tools, Server |
| Fails | No CLI: the checkout tools show as failed. No token: the server tools don't connect and `review` says there is none |

- Token lookup: `$SWARMREVIEW_TOKEN`; the file `$SWARMREVIEW_TOKEN_FILE` names; a per-user
  file named after the login name in a secrets folder; the only file in that
  folder. Only a value starting `swarmreview_` counts. Never printed.
- The skill's loop: check swarmreview is ready; review with the checkout tools,
  always naming a tier; follow with `get_review` (50-second waits); fix every
  real finding in one pass and check each fix for other paths to the same
  problem; answer the rest with `replies`; review again. Stop at 4/5 or
  better, when the score is no better than two rounds ago, when the findings
  sit in its own fixes, when the box says the change has grown (whatever the
  score: cut fixes back to the smallest that close their findings, and put a
  finding that needs more code than it is worth to the user), or when only
  judgement calls are left. Three rounds is a checkpoint, not a limit. Then push, open the pull request (never
  merge), review the pushed head and post it. Retry once after a dropped
  connection. Use `upload` only on the can't-read error, `fresh` only for
  unrelated work. End with the box and each finding left open and why.

### GitHub Action

(optional)

| Goal | Review every pull request in CI, or keep the knowledge base current |
|---|---|
| Does | Installs Node and swarmreview; in `review` mode runs `swarmreview review --pr {n} --post` (on a server, or on the runner with a key); in `kb` mode updates the knowledge base and index and caches them |
| Knows | Its inputs (below) |
| Talks to | CLI |
| Fails | Neither a server nor a key: the step fails with an error. Pull requests from forks get no secrets, so workflows skip them |

Inputs: `server`, `swarmreview-token`, `anthropic-api-key`, `anthropic-base-url`,
`github-token` (default the job's token; needs `pull-requests: write`, and
`issues: read` to read the issues a pull request names),
`mode` (`review` or `kb`), `fail-on`, `args`. Without a server, pull request
runs restore the knowledge base and index from the Actions cache, and
`--execute` on Linux installs bubblewrap and allows user namespaces. In `kb`
mode it passes on whichever provider keys the repository's model needs.

## Flows

### A review on a laptop

```mermaid
sequenceDiagram
  participant P as Person
  participant C as CLI
  participant I as Index
  participant M as Model
  P->>C: swarmreview review
  C->>C: merge base, settings and rules at the base
  C->>I: bring up to date with the working tree
  C->>C: read the run, work out what changed since the last round
  C->>C: read the issues the change names (gh)
  C->>C: diff, files left out, intent, parts
  loop each part
    C->>I: gather context, fit the budget
    C->>M: finding passes in parallel, the first leading
    C->>M: verification (or checkers and settling)
    C->>C: hold back
    C->>M: choosing
  end
  C->>C: settle across parts and against withdrawn findings, what shows, score
  C->>M: summary if stale, diagram redraw if needed
  C->>C: record the round
  C->>P: review on stdout, box on stderr
```

### A review on the server

1. The client resolves the base and head, packs the commits origin lacks as a
   bundle and uncommitted work as a patch (or the whole history with
   `--upload`), gathers the intent, the issues the change names, the open
   earlier findings with their replies, the withdrawn ones and the run's
   starting size, and sends them with a review id it chose.
2. The server checks the token and its daily limit, queues the review and
   streams progress.
3. A reviewer fetches from GitHub, applies the bundle and patch in a worktree,
   and reviews at the tier.
4. The result streams back. The client records the round and, with `--post`,
   posts with the person's `gh`.
5. After a successful review the server may update that repository's
   knowledge base.

### Startup

- **CLI**: find the repository root, read settings from the base, open (or
  create) the index, run the command.
- **Server**: read tokens, prune expired results, uploads and MCP rounds,
  open the usage log, listen.

### Recovery

- **Dropped connection to the server**: the review carries on; the client
  rejoins by id for 5 minutes; the result is kept an hour.
- **A tier's model fails**: the server makes the review again on the
  fallback model, and holds the failed model for a while.
- **A model's answer doesn't fit**: slips put right, one repair turn,
  verification and summaries once more from the start.
- **The run moves to the pull request**: the first post carries the rounds;
  later posts and replies use the pull request; when it closes, the checkout
  carries on from where the run was when it moved.
- **GitHub errors on a resolve it carried out**: the thread's state is asked
  for, and a resolved thread counts as resolved.

## Interfaces

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| `swarmreview review [flags]` | Anyone with the CLI | Local credentials; `$SWARMREVIEW_TOKEN` for a server | Free |
| `swarmreview index [--rebuild] [--no-embed]` | Same | None | Free |
| `swarmreview kb build\|update [--rev] [-m]`, `swarmreview kb status` | Same | Model credentials | Free |
| `swarmreview reply <id> <text>`, `swarmreview resolve <id>` | Same | Git identity; `gh` once the run is on the pull request | Free |
| `swarmreview feedback <kind> <title> <text> [--tool]` | Same | Server token, else `gh` | Free |
| `swarmreview search [-k n] [--no-embed] <query>`, `swarmreview status` | Same | None | Free |
| `swarmreview mcp` | A coding agent on the machine | As `swarmreview review` | MCP over stdio |
| `swarmreview serve [flags]`, `swarmreview token add\|list\|remove`, `swarmreview usage` | The server's operator / token holders | Local disk / token | Free |
| Server HTTP API | Token holders on the network | Bearer token, hashed lookup | Free: swarmreview's own client and server, rebuilt together. A request without a tier gets the repository's tier, else `standard` |
| Server MCP (`/mcp`) | Coding agents with a token | Bearer token | MCP Streamable HTTP; tool names and inputs used by the plugin's skill |
| Pull request comments | Anyone reading the pull request | GitHub's; trusted authors as in [spec/github.md](spec/github.md#who-is-trusted) | **Fixed, swarmreview's own**: [spec/github.md](spec/github.md) |
| GitHub issues and pull requests (read) | swarmreview, through `gh` | The person's GitHub login, or the server's | **Fixed, GitHub's** |
| `-f json` output | CI scripts | None | **Fixed, swarmreview's own**: [spec/review.md](spec/review.md#json-output) |
| `.swarmreview/config.json`, `swarmreview.json` | Repository maintainers | Read at the base | Free |
| Instruction files (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `.github/copilot-instructions.md`, `.swarmreview/rules.md`) | Repository maintainers | Read at the base | Free text |
| GitHub Action inputs | Workflows in other repositories | GitHub's | **Fixed, swarmreview's own**: workflows depend on the input names |
| Model provider APIs | swarmreview | Keys from the environment | **Fixed, each provider's** |

### `swarmreview review` flags

| Flag | Meaning |
|---|---|
| `-b, --base <ref>` | Branch or commit to compare with (default: the pull request's base, else origin's default branch) |
| `--committed` | Committed changes only |
| `-f, --format` | `terminal`, `markdown`, `json`, or `github` (what a post would put on the pull request) |
| `-a, --all` | Also folded, below-confidence and dropped findings |
| `--fail-on <severity>` | Exit 1 when a finding about what ships, shown by this review or still open from an earlier one, is at least this severe |
| `-m, --model`, `--tier`, `-e, --effort` | Model, tier (`standard`, `flex`, `max`), effort for every stage |
| `--no-index`, `--no-embed`, `--no-kb`, `--no-swarm`, `--verify-each`, `--execute` | Turn parts off or on for this review |
| `--pr [n]` | Review this pull request; base and intent from it. swarmreview never checks it out: its head must already be checked out |
| `--server <url>` | Review on a server (default `$SWARMREVIEW_SERVER`) |
| `--post` | Post to the pull request; implies `--committed` |
| `--intent <text>` | What the change is for, in place of the pull request's description. Issues it names are read too |
| `--fresh` | Start a new run |
| `--upload` | With a server, send the whole history |

## Data

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Index | SQLite per checkout ([spec/index.md](spec/index.md#storage)) | Until rebuilt | Yes |
| Embedding cache | SQLite, vector by hash of embedder and text | For good | Yes |
| Embedding models | Downloaded files | For good | Yes |
| Knowledge base | Folder per repository and build ([spec/context.md](spec/context.md#storage)) | Server: newest 5, older ones 30 days | Yes |
| Related clones | Blobless git clones | For good | Yes |
| Run (rounds) | JSON per branch in the git folder ([spec/rounds.md](spec/rounds.md#the-run-file)) | Until a new run | Yes |
| Last round's result | JSON beside the run | Until the next round | Yes |
| Feedback count (no server) | JSON of send times | One hour window | Yes |
| Codex state | swarmreview's own Codex home, per-call files | For good | Yes |
| Server: tokens | `tokens.json` | Until removed | Yes |
| Server: tier routes | `tiers.json` | Until removed | Yes |
| Server: usage log | SQLite `reviews` | For good | Yes |
| Server: results | SQLite `results` | 30 days | Yes |
| Server: last stream event | `results/{id}.json` | 1 hour | Yes |
| Server: MCP rounds | JSON per token and run | 30 days without a review | Yes |
| Server: clones, worktrees, indexes | Git and SQLite | For good | Yes |
| Server: uploads | Clone, worktrees, index per token and name | 7 days after last review | Yes |
| Server: queue, running reviews, model holds, feedback counts, early cancels | Memory | — | No |
| Sandbox copy | Git worktree in a temporary folder | The review | No |

swarmreview's home is `$SWARMREVIEW_HOME`, else `$XDG_CACHE_HOME/swarmreview`, else
`~/.cache/swarmreview`. The server's folder defaults to `{home}/server`.

## Configuration

### Repository settings

In `.swarmreview/config.json`, else `swarmreview.json` at the root (when both exist the
first wins, with a warning). Read at the merge base. Every field is optional; an
unknown field is a warning; a wrongly typed value is an error. `models` and
`efforts` merge per stage.

| Setting | Default | What it changes |
|---|---|---|
| `rules` | `[]` | Review rules: strings, or `{id, rule, scope (globs), severity}` |
| `ignore` | `[]` | Globs left out of the index and the review |
| `model` | `claude-opus-5-5` | The review model: a Claude model, `openrouter/{id}[@hosts]`, `deepinfra/{id}`, `kimi/{id}`, `codex/{id}` |
| `models` | `{"summary": "claude-haiku-5-5"}` | Model by stage |
| `tier` | `standard` | The tier a server reviews at when a review asks for none |
| `effort` | `medium` | Reasoning effort: `low` … `max`. Measured: a quarter cheaper than `high` for the same catches |
| `efforts` | `{}` | Effort by stage |
| `embedder` | `local` | `local` or `voyage` |
| `localModel` | `jinaai/jina-embeddings-v2-base-code` | Local embedding model (ONNX) |
| `voyageModel` | `voyage-code-3` | Voyage model |
| `contextTokens` | `150000` | Token budget of one call; parts above about half |
| `maxFileBytes` | `524288` | Larger files are neither indexed nor reviewed |
| `minConfidence` | `medium` | Findings below are hidden unless `--all` |
| `minSeverity` | `minor` | Without choosing (or when it fails), findings below are folded |
| `investigate` | `16` | Tool rounds for finding passes; verification gets half; 0 turns tools off |
| `swarm` | `true` | Focused passes instead of one |
| `routing` | `fixed` | `fixed` (eight focuses, close readings, a quota on posts) or `adaptive` (three lenses, conditional close readings, capped similar code, no quota, optional ensemble) |
| `closeReadings` | `8` | Most close-reading groups (0 turns them off) |
| `gapHunt` | `false` | With `adaptive`, a gap hunt after the first passes |
| `verifyEach` | `false` | A checker per finding |
| `choose` | `true` | Choose what to post |
| `laterRounds` | `full` | `full`, `changed` (only files changed since) or `light` (also one finding pass) |
| `nonShippingPaths` | `.github/**`, `.claude/**`, `eval/**`, `evals/**`, `docs/**`, `fumadocs/**`, `test/**`, `tests/**`, `**/__tests__/**`, `**/*.test.*`, `**/*.spec.*`, `**/*_test.go`, `**/*.md` | Files whose findings never lower the score below 4 or fail `--fail-on` |
| `scorePolicy` | `hybrid` | `hybrid`, `strict` or `high-confidence` |
| `related` | `[]` | `[{repo, path?, ref?}]` |
| `execute` | `false` | Let reviews run code in the sandbox |

### Environment

| Setting | Default | What it changes |
|---|---|---|
| `ANTHROPIC_API_KEY`, or `ANTHROPIC_AUTH_TOKEN` with `ANTHROPIC_BASE_URL` | — | Claude credentials; one is required for Claude models |
| `CODEX_API_KEY`, `CODEX_BASE_URL`, `SWARMREVIEW_CODEX_BIN` | —, OpenAI's API, `codex` | `codex/` models |
| `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` | —, OpenRouter's API | `openrouter/` models |
| `DEEPINFRA_API_KEY`, `KIMI_API_KEY` | — | `deepinfra/`, `kimi/` models |
| `VOYAGE_API_KEY` | — | The Voyage embedder |
| `SWARMREVIEW_MODEL`, `SWARMREVIEW_EMBEDDER` | — | Override `model`, `embedder` |
| `SWARMREVIEW_MAX_CALLS` | `24` | Process-backed model calls at once |
| `SWARMREVIEW_MAX_OUTPUT_TOKENS`, `SWARMREVIEW_LENGTH_RETRIES`, `SWARMREVIEW_REASONING_EFFORT`, `SWARMREVIEW_CALL_LOG` | `32000`, `0`, —, — | For comparing chat-API models and hosts |
| `SWARMREVIEW_SERVER`, `SWARMREVIEW_TOKEN` | — | Review on a server |
| `SWARMREVIEW_QUIET_SECONDS` | `90` | Silence before the client counts a connection dropped |
| `SWARMREVIEW_HOME` | see [Data](#data) | Where swarmreview keeps its files |
| `SWARMREVIEW_FEEDBACK_REPO`, `SWARMREVIEW_FEEDBACK_GH_TOKEN` | swarmreview's own repository, — | Where the server files feedback, and a token with issue write access for it |
| `GH_TOKEN` | — | The server's read access to pull requests |

### Server flags

| Setting | Default | What it changes |
|---|---|---|
| `--port`, `--host` | `4870`, `0.0.0.0` | Where it listens |
| `--concurrency` | `4` | Reviews at once |
| `--dir` | `{home}/server` | The server's folder |
| `--no-embed` | off | Index without embeddings |
| `--no-kb-updates` | off | No knowledge-base upkeep |
| `--allow-execute` | off | Allow `--execute` |
| `--max-reviews-per-day` | unset | Daily limit per token |
| `--review-timeout` | `45` minutes | Stop longer reviews |
| `--no-uploads` | off | Refuse uploads |
| `--keep-uploads` | `7` days | How long uploads stay |

### Tiers

| Tier | Settings over the repository's |
|---|---|
| `standard` | One model for every stage (`models` and `efforts` ignored); falls back to the `flex` settings |
| `flex` | A cheap model, `routing: adaptive`, `gapHunt: true`, `effort: medium`, `investigate: 5`, `closeReadings: 0`, `choose: false`, an ensemble hunter on a second cheap model; falls back to a lean single cheap model (`routing: fixed`, `investigate: 6`, `closeReadings: 0`, `choose: true`) |
| `max` | The strongest model, with the repository's own settings; no fallback |

Knowledge bases are written on the lean cheap model at `standard` and `flex`,
and on the strongest at `max`. The tier presets are built into swarmreview, not read
from a file; which models fill them is up to whoever sets it up.

## Knowledge

### Find widely, filter once

| Context | A single pass asked both to find and to judge problems drops real ones it isn't sure of |
|---|---|
| Choice | The finding passes are asked for coverage; the bar for keeping a finding lives only in verification, which has the evidence in front of it |
| Why | Filtering once, with the code read, keeps more real problems than filtering in the pass that guesses. Alternatives: one pass with a high bar (missed more) |
| Cost | Verification reads about four times as many candidates as it keeps (40 per pull request before verification, 9 kept, on the holdout) |

### Focused passes on one cached input

| Context | One checklist pass spreads thin; a large change spreads it thinner |
|---|---|
| Choice | Eight passes in parallel, each on one aspect, sharing one cached input; plus close readings of each ~300 changed lines on large changes |
| Why | Each pass goes deep on its lens. The shared cache makes the extra passes cheap. Replaced a six-pass swarm, which replaced a single pass. Measured: close readings took the candidates from 52 % to 69 % of another code review's findings on 26 pull requests the six passes had missed |
| Cost | More tokens and up to 16 processes at once |

### Adaptive routing

| Context | The eight passes overlap, and cheap models spend their budget repeating each other |
|---|---|
| Choice | `routing: adaptive`: three non-overlapping lenses, close readings only on very large changes, at most 6 similar-code items, a gap hunt on the warm cache, an ensemble hunter on a second model, and no quota on posts |
| Why | Built for the cheap `flex` tier: about $0.08 a review with 84–85 % of another code review's real bugs on nine pull requests (measured) |
| Cost | Under `fixed` it would miss what the overlapping passes catch; it has been measured mostly on cheap models |

### Choosing is its own step

| Context | Verification settles whether a finding is real, not whether it is worth a comment: of the findings it kept and graded low, about half were ones a careful reviewer would raise |
|---|---|
| Choice | One more call on the cached input picks what to post from the evidence, without seeing grades, and can post what verification dropped |
| Why | A severity grade alone judged worth badly. Measured on 80 pull requests: choosing from every candidate with verification's notes caught more than choosing from the kept ones |
| Cost | One more call per part; a failed call falls back to severity |

### A stricter bar for models that post too much

| Context | GPT-6.2 Astra (through Codex) posts about twice as many comments as other models, most of them true but small |
|---|---|
| Choice | Choosing on Codex models adds [TRIGGER_BAR](spec/exact-text.md#trigger_bar): name who meets the problem, doing what, and what goes wrong |
| Why | Measured on seven of its reviews, twice each: 63 posted where 73 to 76 were, 42 useful as before, 14 judged minor where 25 or 26 were. On DeepSeek the same bar changed little and lost a real bug, so other models don't get it |
| Cost | A per-model rule to maintain |

### The score is worked out, not taken

| Context | The model's 1–5 score varied for the same findings |
|---|---|
| Choice | Work the score out from what is open (severity, shipping, policy); keep the model's as `modelScore` |
| Why | The same findings always score the same, and `--fail-on` agrees with the score |
| Cost | Under `strict`, any shipping minor pins a change at 3; `hybrid` (default) lets the model's own 4 stand for minors, and `high-confidence` only counts high-confidence minors |

### A health index beside the score

| Context | Across fix rounds the 1–5 score often sits at 3 while real progress is made |
|---|---|
| Choice | A continuous 0–100 health from open findings' severity, confidence and shipping |
| Why | Progress is visible, and the box can tell a stalled loop from a converging one |
| Cost | Weights tuned over time, not measured |

### Hold back small new findings in unchanged code

| Context | A fix loop never converged: each round raised new small findings in code that was there to comment on last time |
|---|---|
| Choice | From the second round, new findings below major in code unchanged since the last round are held back (counted, listed with `--all`). The pass over the fixes is exempt |
| Why | Converges the loop without hiding anything serious |
| Cost | A small real problem in old code waits until someone looks with `--all` |

### Read the fixes as new code

| Context | Most of what a later round finds is in the last round's fixes, and verification only asks whether each earlier finding is still there |
|---|---|
| Choice | A pass over the fixes, once per later review, asking whether each fix is right, closes every path, breaks nothing next to it, and is proportional |
| Why | Without it nobody reads the fix itself |
| Cost | One more pass per later round; counts against the 16 at once |

### One Claude Code process per call

| Context | Some proxies serve Claude models only to Claude Code and refuse the plain API |
|---|---|
| Choice | Each Claude call runs as a Claude Code process through its SDK, carrying as little of Claude Code as possible: swarmreview's system prompt, swarmreview's tools only, nothing from the machine, no session saved, a scrubbed environment, telemetry off |
| Why | Works through those proxies. Alternative: the API SDK, which they refuse |
| Cost | About 250 MB a process, hence the cap of 24 calls at once |

### One session per review

| Context | A proxy that spreads requests over several keys put a review's calls on different keys, and a cache written under one key wasn't read under another, so every call wrote the shared input again |
|---|---|
| Choice | Every call of a review carries one session id (and cache key); each review has its own |
| Why | A review's calls read one cache; reviews still spread over the keys |
| Cost | None found |

### One answer schema for every call

| Context | The schema is part of the cached prefix |
|---|---|
| Choice | Finding, verification, checking, settling and choosing all answer in one shape and fill the parts they need |
| Why | A schema per call would miss the cache and write the whole input again |
| Cost | Prompts must say which fields to leave empty |

### Settings from the base

| Context | `swarmreview review --fail-on` gates merges in CI |
|---|---|
| Choice | Settings, rules and instruction files are read at the merge base; flags and environment still override |
| Why | A branch can't loosen its own review (`ignore: ["**"]`, a weaker model, a tiny budget) |
| Cost | A change to `swarmreview.json` applies only once merged; a branch adding rules isn't reviewed by them |

### A knowledge base of what the product must keep doing

| Context | The diff doesn't say what a feature must keep doing; reviewers who know the product do |
|---|---|
| Choice | Pages per area, written by a model reading the code, kept current after merges; a review uses the build at the nearest ancestor of its base and goes through the touched pages' rules one by one |
| Why | Rules, decisions and checklists make product regressions findable. Never a later build: it would describe work the change predates |
| Cost | Building takes a while; pages cost up to a quarter of the budget |

### Tiers on a server

| Context | Reviews cost from cents to dollars depending on the model, and the server's keys are the team's |
|---|---|
| Choice | A review's tier, not its `--model`, decides the model on a server. Each tier has a fallback, and a failing model is held for a while |
| Why | Spending is the server's to decide; reviews still finish when a plan's limit or a provider is down |
| Cost | A fallback review differs in quality from the tier's usual one, and says so |

### The server never posts

| Context | A server holds one GitHub login for fetching |
|---|---|
| Choice | Reviews come back to the client, which posts with the person's own `gh` |
| Why | Comments appear under the person who asked; the server's GitHub access stays read-only |
| Cost | Server MCP tools can't post; agents use the checkout tools to post |

### The server is shared by one team

| Context | The server is internal: everyone with a token is on the team |
|---|---|
| Choice | Every token sees every review, its findings and the usage totals; no admin tokens. A token can stop only reviews it started |
| Why | Simple, and the team reads each other's reviews anyway |
| Cost | Not fit for tokens given outside the team. Replaced admin tokens, which saw everyone's reviews while others saw only their own |

### Codex through a local proxy

| Context | Left to itself, none of a review's Codex calls read another's cache: each run has its own cache key and session, and the API caches by whole messages while Codex sends the shared input and the prompt as one |
|---|---|
| Choice | Codex talks to a loopback server in swarmreview, which sets one cache key and session per review, splits the shared input into its own message, primes the cache with a 16-token request ending at it, and adds the key (Codex never holds it) |
| Why | Measured: on 46,000 shared tokens, every request after the priming one read 46,592 of 46,752 from the cache, against 4,480 of 130,000 before |
| Cost | One more reading of the shared input per review; a proxy to maintain |

### Retry Codex's API in swarmreview

| Context | Codex retried an "at capacity" answer with waits of its own; one call waited 8 minutes |
|---|---|
| Choice | swarmreview retries overloads and 5xx itself, 6 tries over about 30 seconds, then fails the call as unavailable and the review's later calls at once |
| Why | A server can fall back within half a minute instead of hanging |
| Cost | Gives up sooner on a provider that would have recovered |

### Fallback hosts on OpenRouter, sticky once used

| Context | OpenRouter spreads calls over hosts with different caches and prices, and takes about 20 seconds to give up on a host that is down, on every call; a review makes about a hundred |
|---|---|
| Choice | Name hosts after `@`, in order, with no fallback outside the list. Once a call falls back, the rest of the review goes first to the host that answered |
| Why | Keeps a review on one cache and price, and doesn't pay the 20 seconds a hundred times |
| Cost | A fallen-back review loses the first host's cache and price |

### Check diagrams before posting

| Context | About one posted diagram in 16 failed to render on GitHub: ASCII art in a Mermaid fence, unquoted brackets, Mermaid words as ids |
|---|---|
| Choice | Parse with Mermaid; strip backticks; one redraw with the error; else post without |
| Why | A broken diagram shows as an error on the pull request |
| Cost | A worker with a DOM and Mermaid, up to 30 seconds |

### Embed only the head of each chunk

| Context | Embedding time grows with text length |
|---|---|
| Choice | Embed the path, names and first 1,500 characters in all |
| Why | Measured: 4,000 characters took six times as long as 1,000 |
| Cost | Long chunks are found by their start |

### Medium effort by default

| Context | Effort costs tokens |
|---|---|
| Choice | `medium` |
| Why | Measured on 8 holdout pull requests: a quarter cheaper than `high`, the same catches |
| Cost | Small sample |

### Bloat is a finding, and growth is reported

| Context | A review loop that answers every finding with more code grows the change. In one publicly described case a 400-line change reached about 5,000 lines over 19 rounds with an AI reviewer. swarmreview's own skill runs that loop |
|---|---|
| Choice | Each round records the change's size. The box and the summary say when the change adds twice the lines it did at the run's start and at least 300 more, whatever the score. The pass over the fixes is told both sizes and asked whether each fix is in proportion to its finding. Code a change doesn't need is an issue of category `maintainability`: minor when a smaller change would remove 100 lines or more or touch several fewer files, low otherwise |
| Why | A clean review of a bloated change is still bloated. A maintainability finding never takes the score below 4, so bloat is reported without starting another round of fixes. Lines added are compared, not the net, since added lines are what someone has to read. Alternative: a size column in the review history table, left out because other tools read its columns |
| Cost | Not measured on the benchmark: it changes what every pass looks for and may add a finding to a pull request. 2 times, 300 and 100 lines are first guesses. A rewrite that adds and removes the same lines counts as grown. Under `routing: adaptive` the grading rules keep `minor` for concrete wrong behaviour, so bloat is mostly graded low there and folded away |

### A withdrawn finding stays withdrawn

| Context | Later reviews were given only the findings still open, so one withdrawn on the author's answer came back under a new id: through the pass over the fixes, which is never held back, and on the first post after the checkout's rounds had withdrawn it |
|---|---|
| Choice | Every later review gets what the run withdrew, with the reasons. The passes that decide what posts drop a repeat unless the code changed in a way the reason no longer covers, and settling drops what still matches one in unchanged code. A pull request carries the list in its summary |
| Why | The author answered once. Tried and taken out: reading a thread resolved on GitHub as withdrawn. It misread fixed threads whose reply had failed and threads reopened since, and resolving says the author is done with a finding, not that it was wrong |
| Cost | A finding whose thread was resolved by hand on GitHub, with no reply and no `swarmreview resolve`, can be raised again when it is major. The settling drop needs a matching title, so a reworded repeat is left to the model. A reopened finding is matched by title alone, which errs toward raising it again |

### Read the issues a change names

| Context | A description often says only "Fixes #59"; what was asked for is in the issue |
|---|---|
| Choice | Read up to 5 of the repository's own issues that the pull request links, or its description and commits name, into the intent with a budget of their own. The system prompt says a change that leaves undone part of what it says it fixes has an issue, and one that does only the part its description scopes doesn't |
| Why | The review judges the change against what was asked for. Own repository only: on a server, its login might read an issue the change's author can't, and the text would reach their review |
| Cost | Up to 11 `gh` calls before a review. "Fixes other/repo#12" adds nothing. A CI token without `issues: read` reviews without them, with a note. Not measured: the benchmark replays descriptions only |

### Review against the pull request's base

| Context | Unless it was posting, a review compared with origin's default branch. A stacked pull request was reviewed against the wrong base, and an `origin/HEAD` left pointing at a branch deleted on origin failed the review |
|---|---|
| Choice | With no `--base`, use the base of the branch's open pull request, else the one `gh` recorded for the branch, else the default branch; pass over an `origin/HEAD` whose branch is gone |
| Why | The pull request is already looked up for its description, so this costs no call |
| Cost | A pull request's base the checkout hasn't fetched falls back to the default branch, with a warning |

### Name the changed files a review isn't shown

| Context | Ignored, binary, oversized and minified files were left out of the diff without a word, and a review said a lockfile hadn't been regenerated when it had |
|---|---|
| Choice | List them after the diff by name and reason, the first 60, and tell the model they changed |
| Why | From the diff alone the model can't tell "not changed" from "not shown" |
| Cost | A few hundred tokens on a change with many such files |

### Hosts tried for the cheap model (replaced)

| Context | Price and caching differ by host |
|---|---|
| Choice | Particle AI first, then Sail-research with DeepInfra as fallback, now DeepInfra alone |
| Why | Particle raised its cached-input price fivefold in November and its other prices after; OpenRouter stopped listing Sail-research |
| Cost | Costs quoted from earlier runs are on other hosts |

## Pitfalls

- **Diagrams GitHub can't render.** Expect ASCII art in a Mermaid fence,
  brackets in unquoted labels, Mermaid keywords (`end`, `box`) as ids, and a
  label starting with a backticked name. Parse before posting.
- **Codex's own long retries.** One "at capacity" answer led to an 8-minute
  wait inside Codex. Retry in swarmreview, briefly, and fail fast.
- **Caches split across a proxy's keys.** Without one session id per review,
  a load-balancing proxy puts each call on another key and every call
  writes the shared input again. On Codex, also give the shared input a
  message of its own.
- **Malformed answers from open-weights models** on hosts that don't enforce
  schemas: ids written `e2`, scores as strings, reasons missing. Put right only
  what loses nothing; an answer that drops its verdicts must not pass for one
  that found nothing.
- **Renumbered earlier findings.** A bare `2` must settle `E2` only when `E2`
  was listed, or a model that renumbered its list settles the wrong finding.
- **Fix loops that never converge.** Each round finds new small things in old
  code. Hold back below-major findings in unchanged code and read the fixes
  instead.
- **A model that posts too much.** Astra posted about twice as many comments;
  measure what each model posts before trusting the default bar.
- **Hosts change prices.** Particle's cached input rose fivefold in a week. Keep
  host choices in configuration and re-price.
- **A per-schema cache miss.** Changing the answer schema or the tools between
  a review's calls writes the whole shared input again.
- **Tools that differ by call** have the same effect: give every call of a
  part the same tools, even calls that don't need them.
- **A branch loosening its own review.** Read settings at the base.
- **A repository pointing the reviewer elsewhere.** Never take the server
  address or another owner's repository from repository settings.
- **Hidden markers planted by commenters.** Trust only the poster, bots and
  writers.
- **Process memory.** Each Claude Code or Codex call is a process (about 250 MB
  for Claude Code); cap them process-wide, not per review.
- **Mermaid's parser needs a DOM** and can hang; run it in a worker with a
  timeout and post unchecked if it can't run.
- **Fixes that outgrow their findings.** A loop that answers each finding
  with more code can grow a change tenfold while every review comes back
  clean. Measure the change each round and say so when it has grown.
- **A history that forgets its start.** A pull request's history keeps only
  its last reviews, so keep the run's first measured size apart from it.
- **A withdrawn finding raised again.** A later review that knows only the
  open findings raises a withdrawn one under a new id, most easily through a
  pass that is never held back. Give every pass that decides what posts the
  withdrawn findings and their reasons.
- **A resolved thread is not a withdrawal.** It may be a fixed finding whose
  reply failed, or an author who is done with it. Count only what swarmreview
  withdrew or someone resolved with the command.
- **A resolve that errors after GitHub acted.** Ask for the thread's state
  before calling it refused; otherwise the finding stays "open" with no open
  thread to answer.
- **Files changed but not shown.** A model that isn't told a lockfile changed
  reports that it didn't.
- **A stale `origin/HEAD`.** A pruning fetch deletes the branch but leaves the
  symbolic ref; check the branch exists before following it.
- **Numbers that aren't issues.** `#12` in a code block, a pull request
  template's comment, a pull request's own number and another repository's
  issue all look like linked issues. Skip them.
- **`git show` runs text conversion filters**; read blobs with `git cat-file`.
- **A force push** removes the tree the last round saw; treat "changed since"
  as unknown and hold nothing back.

## Exact text

Every prompt, schema description, tool description and other model-facing
text, word for word: [spec/exact-text.md](spec/exact-text.md).

## Measurements

From graded benchmark runs on the team's own pull requests, each of which had
already had another code review. Both sets of findings were graded blind by a
model with the same rubric. Labels are model judgements, and small samples are
directional.

**Holdout, 79 pull requests:**

| Per pull request | Other code review | swarmreview, minor and above | swarmreview, kept | swarmreview, before verification |
|---|---|---|---|---|
| Mean findings | 1.6 | 4.7 | 9.0 | 40.1 |
| With none | 30 % | 16 % | 6 % | 4 % |

- Of the other review's 129 findings, swarmreview caught 57 % at minor and
  above, 75 % among kept findings, 82 % before verification; of the 41 judged
  real bugs, 93 %, 100 %, 100 %.
- Useful findings (real bug or worth fixing) per pull request: other code
  review 1.2, swarmreview 5.6. Noise per pull request: other code review 0.5,
  swarmreview 3.4; at minor and above, useful 4.3 and noise 0.4, with 4.3 low
  findings folded away.

**Tiers, nine pull requests graded blind:**

| | Useful findings | Judged wrong | Other review's real bugs caught | Cost a review | Median time |
|---|---|---|---|---|---|
| Claude Opus (`max`) | 55 | 0 | 75 % | $5.63 | 6.3 min |
| GPT-6.2 Astra (`standard`) | 99 | 1–2 | 86 % | $8.87 at API prices (a plan in practice) | 4.4 min |
| Muse Ember + DeepSeek Flex, adaptive (`flex`) | 50.5 | 1–1.5 | 84–85 % | $0.08 | 5.0 min |
| DeepSeek V4.1 Flash, lean (fallback, knowledge bases) | 53 | 2 | 40 % | $0.13 | 8.4 min |

Under heavy load a review on any tier can take 15 to 35 minutes; Astra's
largest uncontended review took 17.

**Other results:**

- `effort: medium` against `high`, 8 pull requests: about a quarter cheaper,
  same catches.
- Close readings, 26 pull requests the six-pass swarm had missed: 52 % → 69 % of
  the other review's findings among candidates.
- Choosing under the stricter bar, 7 Astra reviews twice each: 63 posted
  instead of 73–76, 42 useful either way.
- Codex cache priming: 46,592 of 46,752 shared tokens read from cache.
- Diagram failures before the check: about 1 in 16 posted.
- The knowledge base checked against 23 findings a run missed: it stated the
  needed rule for only a few, and several of those were in pages dropped for
  budget. Every touched page now gets into the review.

The project includes no sample data. On the holdout, a review showed a median
of 3 findings at minor and above (mean 4.7), and none on 16 % of pull requests.
