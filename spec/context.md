# Context

Part of [SPEC.md](../SPEC.md). Covers [Context gathering](../SPEC.md#context-gathering),
[Knowledge base](../SPEC.md#knowledge-base),
[Related repositories](../SPEC.md#related-repositories) and
[Review tools](../SPEC.md#review-tools). Token estimates are characters ÷ 3.5.

## Context gathering

Candidate items, each a range of one file with a reason and a priority. Items
are read from the side of the diff under review, so they always match the
diff; a symlink is read as its target path, never followed.

| Item | Priority | Reason shown to the model |
| --- | --- | --- |
| A changed file, whole (up to 1,200 lines and 60,000 characters) | 100 | `changed file, after the change` |
| For a larger changed file, each chunk overlapping a hunk | 95 | `code around the change` |
| A caller of a removed definition | 85 − n | `uses {qualified}, which this change removes` |
| A certain importer of a deleted or moved file | 85 | `imports {old}, which this change deletes` / `imports {old}, which this change moves to {new}` |
| A caller of a changed definition | 80 − n | `uses {qualified}, which this change modifies` |
| An uncertain importer | 72 | `may import {old}, which this change …; matched by module name only` |
| A definition the added lines use | 70 | `definition of {qualified}, used by the change in {file}` |
| Code in a related repository | 70 | see [Related repositories](#related-repositories) |
| Similar code, per hunk, the top 3 | 50, 49, 48 | `similar to the change in {file}` |

- **n** is the number of callers of that definition taken so far, counting this
  one, so the first caller is 84 or 79.
- A caller that passes the name as an argument says `passes` instead of `uses`.
- When the name has more than one definition, the caller's reason ends
  `; may refer to another symbol with the same name` and its priority drops
  by 10.

**Changed and removed definitions.** On the new side, definitions whose range
holds an added line. On the old side, the file at the merge base is parsed;
definitions holding a removed line are changed, and removed when their
qualified name is gone from the new side. Removed wins over changed. Callers
are found by simple name.

**Limits** (tuned over time):

- A name with no references, or more than 150, is too generic to follow.
- At most 6 callers per definition, one per chunk.
- Names shorter than 3 characters are not followed.
- A definition the new code uses is included only when its name has 1 or 2
  definitions.
- Similar code comes from outside the changed files and stale paths: the 3
  nearest chunks per hunk by hybrid search. Under `routing: "adaptive"`,
  similar items are merged by range (reasons joined with `; `) and capped at
  6 in all.

**Importers.** Candidates are files whose text matches the module's base name.

- JS-like: a quoted string containing `/{name}` (optionally with an
  extension) that ends at the quote. A relative path is resolved against the
  importer's directory, and is certain when it equals the target with a JS
  module extension stripped. `index` and `__init__` also match their
  directory. Anything else that matches is uncertain.
- Python: `from X import …` and `import X`. Dotted relative imports are
  resolved. An absolute import whose path is a suffix of the target is
  certain; one whose last segment equals the name is uncertain.
- Importers inside the changed files are left out.

**Fitting the budget.**

1. Sort by priority, highest first; ties keep the order files, callers,
   importers, definitions, similar.
2. An item whose range lies entirely within an item already taken from the
   same file is not repeated: its reason is added to that item's (joined with
   `; `), unless that item is a whole changed file or already has the reason.
3. Otherwise its cost is the tokens of the rendered item. Skip an item that
   doesn't fit and go on, so smaller items later can still fit.
4. A changed file too big to fit whole falls back to the chunks around its
   changes, so the rest of its code can still be used.

**Rendering.** Under `## Related code`, each item as
`#### {path}:{start}-{end} ({reason})` and then its lines, each with its line
number right-aligned to the width of the last one and two spaces. `(none)`
when there are no items.

## Knowledge base

Pages describing what each area of the product must keep doing. Written by a
model reading the code, after merges, and read by every review.

### Storage

- Keyed by the repository's identity: its root commit (the lexicographically
  smallest when there are several), first 16 hex characters. All worktrees
  and clones share it.
- One directory per build, named by the first 16 characters of the commit it
  describes, holding `plan.json` (the areas), `{slug}.md` per area, `index.md`
  and `meta.json` (`commit`, `builtAt`, `areas`, and `updatedFrom` for an
  update). `meta.json` is written last, by rename, and marks the build
  complete; a directory without it is ignored.
- `index.md`: `# Knowledge base (built at {commit, 12 characters})`, then one
  line per area, `- {slug}: {title}. {summary} ({globs, comma-separated})`.
- A review uses the build at the nearest ancestor of its merge base (walking
  the base's history newest first), never one built later, which would
  describe work the change predates. A review warns when the build is behind
  the base.
- The server keeps the newest 5 builds per repository and deletes older ones
  past 30 days.

### Building

1. **Plan.** One call ([prompts](exact-text.md#planning-areas)), up to 8
   rounds, with the directory tree. Clean the answer: slugs lower-cased,
   other characters made `-`, trimmed; drop empty or repeated slugs and areas
   whose globs match no file.
2. **Cover the rest.** Product files (not ignored, not generated, vendored,
   lock files or assets) that no area matches get areas of their own in one
   more call (up to 6 rounds), when there are at least max(3, 1 % of the
   files) of them.
3. **Write pages**, 4 at a time, one call per area (up to 30 rounds) with the
   review tools at the commit. A build that stopped resumes, writing only the
   pages it lacks.
4. Write `index.md`, then `meta.json`.

### Updating

1. Start from the nearest earlier build. With none, or one at the same
   commit, build instead.
2. Changed files: `git diff --name-only --no-renames` from that build's commit.
3. Plan areas for changed files no area matches (at least 3 of them).
4. Rewrite the page of each area owning a changed file, and write pages for new
   areas, from the old page, `git log` of the area's changed files (up to 300
   paths, messages in full, cut at 40,000 characters) and their diff (cut at
   80,000 characters, `\n[cut: N more characters]`), up to 20 rounds
   ([prompt](exact-text.md#updating-a-page)). Copy the other pages.

### Fitting pages into a review

- Changed paths are the old and new paths of every changed file.
- Touched pages: areas with a page whose globs match a changed path, ordered by
  how many changed files each owns.
- Budget `contextTokens` ÷ 4 (tuned over time). Going through the pages
  smallest first, each gets ⌊what is left ÷ pages left⌋ and uses what it
  needs; what it doesn't use passes on. Every touched page gets in.
- A page longer than its share is trimmed: split it at each `## ` and `### `
  heading. Keep the opening (counted with 60 tokens extra). Rank the other
  sections: `## Change checklist`, `## Decisions` and `## Depends on` first,
  then by how many times they mention a changed path, its base name or its
  base name without extension (names over 3 characters), then page order.
  Add them greedily while they fit, output in page order, then
  `[Left out to fit: {titles; …}. The knowledge tool reads the whole page.]`.
- The section is the index, then `Pages for the areas this change touches:`
  and each page as `### {slug}` and its text; or, with none touched,
  `No page matches the changed files; the knowledge tool reads any page.`

## Related repositories

A product often spans repositories (an app and the backend it calls). Each
entry of `related` names `owner/name`, and optionally a local clone `path`
and a `ref`.

**Who may be read.** A related repository must have the same GitHub owner as
this one, and this repository's `origin` must be on GitHub; otherwise none is
read. The list comes from the repository under review and is read with the
reviewer's credentials, so this stops a cloned repository from pulling
another owner's private code, or another folder on the machine, into its
review.

**Where it is read from.**

- `path`, relative to the root, only when it is a git repository whose
  `origin` is the named repository. Never fetched. A server ignores `path`.
- Otherwise a clone in swarmreview's home (`repos/{owner}__{name}`), made with `gh`
  or else over HTTPS, without file contents until needed (blobless), and
  fetched before each review. One clone at a time per directory.

**Which commit.** The last commit on its default branch (or `ref`, which must
be a plain ref name) whose commit time is at or before the merge base's: the
backend as it was when the app change was written.

**What a review gets.**

- A line per repository in the `## Related repositories` section:
  `{owner/name}, at {commit, 12 characters} (its default branch when this change was based). Read it with the {alias}__ tools.`,
  followed by its knowledge-base index when it has one.
- **The other side of API calls.** API paths in the changed lines (quoted
  strings starting `/api/` or `/v{digits}/`, cut at the first `${`, `:name`
  or `{`, trailing slashes removed, at least 3 segments, at most 12 paths):
  each is searched for literally in the related repository, and for the first
  3 matches the code from 12 lines before to 25 after goes in as related code,
  path `{owner/name}/{file}`, priority 70, reason
  `in {owner/name}, the related repository: it mentions {path}, which this change calls or serves`.
  These items are fitted in their own budget, `contextTokens` ÷ 10.
- **Tools named after it**: `{alias}__read_file`, `{alias}__grep`,
  `{alias}__git_history`, and `{alias}__knowledge` when it has a knowledge
  base. The alias is the repository name lower-cased, each run of other
  characters made `_`, trimmed, at most 40 characters (`related` if empty).
- Knowledge bases built with related repositories add a "Depends on" section
  to each page.

## Review tools

Read-only, the same for every call of a part. Descriptions and parameters are
in [exact-text.md](exact-text.md#review-tools). Every path must be relative to
the root; absolute paths and `..` are refused. Files are read as they are on
the side of the diff under review. `.git` and, when reviewing the working
tree, files git ignores are not readable.

| Tool | Output |
| --- | --- |
| `read_file` | `{path}:{start}-{end}` then numbered lines (number right-aligned, two spaces). At most 300 lines per call; `[{path} has N lines; this shows a-b]` when there is more. `{path}: no such file after the change`, `{path}: binary file` (NUL in the first 8,000 bytes), `{path}: not readable (ignored by git or inside .git)`. |
| `grep` | `git grep -n -I -E`, at most 20 matches per file, in the reviewed commit or the working tree with untracked files. `path:line:text`, the first 150 lines, then `[N more lines; narrow the pattern or glob]`. `no matches`, or `grep failed, so this says nothing about matches: {error}`. |
| `git_history` | With a commit: `git show --stat --patch`, `{short hash} {date} {author}`, subject and body, first 400 lines. Without: the last 15 commits before the change (from the merge base) touching the path, `{hash} {date} {author}: {subject}`. `no history`, `no commit {id}`. |
| `symbol` | Up to 8 definitions, each `definition: {qualified} ({kind}) {path}:{start}-{end}` and its first 25 lines; `[N more definitions]`; `used at ({n}[+]):` and up to 60 `path:line`; `imported at:` and up to 30. Files that differ from the index are left out. `no symbol named {name} in the index`. |
| `search` | Hybrid search, default 8 results, at most 15; each `{path}:{start}-{end} ({names})` and its first 12 numbered lines. Stale chunks left out. `no results`. |
| `knowledge` | The page, or `no page for {area}; areas: {slugs}`. Area slugs must match `[a-z0-9][a-z0-9-]*`. |
| `run` | `exit code N` or `timed out after N s`, then the output (see [Sandbox](../SPEC.md#sandbox)). |

Every output is cut at 24,000 characters with
`[output cut at 24000 characters; narrow the request]`. All these caps are
tuned over time.

**Rounds.** A round is one model turn; the tools called in turn n belong to
round n. On the last allowed round each tool result ends with a note that it
is the last round. Past it, a tool call returns an error saying no more tools
may be used and to answer now. Three turns past it, the call is stopped.
