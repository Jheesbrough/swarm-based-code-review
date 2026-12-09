# Swarm-based code review

A code review tool using agent swarms to efficiently provide powerful and cheap code reviews.
There is no code here. The specification is the source, written in
the [specification-as-source](https://github.com/Jheesbrough/specification-as-source-template) format.

## What it describes

A reviewer that uses many model calls on one change, each with a narrow job:

- **Context first.** It indexes the repository, gathers the code around the
  change, and adds pages from a knowledge base of what the product must keep
  doing.
- **Focused passes.** Several passes look for problems, each through one
  lens. They all read the same cached input, which keeps the extra passes
  cheap.
- **Every finding is checked.** A finding is checked against the code before
  anyone sees it.
- **Choosing is its own step.** One step decides which findings are worth a
  comment. The score, from 1 to 5, is worked out from what is still open and
  is not taken from the model.
- **Rounds.** A branch is reviewed, fixed and reviewed again. Each round
  checks what the last one left open, and a finding that was withdrawn stays
  withdrawn while its code stays the same.

It also covers the command line, a shared server for a team, posting to
GitHub pull requests, a Claude Code plugin and a GitHub Action.

All tweaked prompts and benchmarks for them can be found at:
[Measurements](SPEC.md#measurements).

## What's in it

| File | Covers |
|---|---|
| [SPEC.md](SPEC.md) | The rules, the map of parts, flows, interfaces, data, settings, the decisions behind the design, pitfalls and measurements |
| [spec/review.md](spec/review.md) | How a review is made: its input, the finding passes, verification, choosing, settling and the summary |
| [spec/rounds.md](spec/rounds.md) | Reviewing a branch in rounds |
| [spec/github.md](spec/github.md) | What is posted on a pull request and how it is read back |
| [spec/server.md](spec/server.md) | The shared server and the tools an agent calls |
| [spec/index.md](spec/index.md) | The index of a repository |
| [spec/context.md](spec/context.md) | Context gathering, the knowledge base, related repositories and the tools a review can use |
| [spec/exact-text.md](spec/exact-text.md) | Prompts and other model-facing text, word for word |

The spec calls the tool `swarmreview`, after its command.

## Building from it

Use your preferred coding agent at this repository and walk through your referred stack. Start it at [SPEC.md](SPEC.md).
[build from a spec](https://github.com/Jheesbrough/specification-as-source-template#building-from-a-spec).

[CC0](LICENSE).
