# Index

Part of [SPEC.md](../SPEC.md#index). One index per checkout: a symbol graph of
definitions and references, the code cut into chunks, a lexical index over the
chunks, and (optionally) an embedding per chunk.

## Which files are indexed

1. List the files git knows: tracked plus untracked-but-not-ignored, sorted,
   without duplicates.
2. Leave out the built-in ignores and the configured `ignore` globs. Built
   in: `**/node_modules/**`, `**/vendor/**`, `**/dist/**`, `**/build/**`,
   `**/*.min.js`, `**/*.min.css`, `**/*.map`, `**/*.lock`,
   `**/package-lock.json`, `**/pnpm-lock.yaml`, `**/yarn.lock`, `**/go.sum`,
   `**/*.snap`.

   Globs everywhere in swarmreview (ignores, `nonShippingPaths`, rule scopes,
   knowledge-base areas) are matched against the repository-relative path
   with Node's `path.matchesGlob`: case-sensitive, `**` spans directories,
   `*` and `**` don't match a segment starting with `.`, and `dir/**` doesn't
   match `dir` itself.
3. Leave out anything that isn't a regular file (symlinks, submodules).
4. Mark as skipped, and don't read again until size or modification time
   changes:
   - `too large`: over `maxFileBytes` (checked before reading);
   - `binary`: a NUL byte in the first 8,000 bytes;
   - `minified`: 4,096 bytes or more and more than 400 characters per line on
     average. Prose (`md`, `mdx`, `markdown`, `txt`, `rst`, `adoc`, `org`,
     `tex`) is exempt, since a paragraph is often one line.
5. A file whose size and modification time match the stored ones isn't read.
   One whose content hash (SHA-1 of the bytes) matches only has its size and
   time updated. Anything else is parsed and chunked again, replacing all its
   rows.
6. Files that were indexed and are no longer listed are removed.

8,000, 4,096 and 400 are tuned over time.

The index is built with the settings at origin's default branch's merge base,
whatever base a review uses, so reviews against different bases share it.

## Parsing

Tree-sitter grammars for TypeScript, TSX, JavaScript, Python, Go, Rust, Java,
Ruby, C#, C/C++ (`.c` and `.h` use the C++ grammar) and PHP. A query per
language captures:

- **Definitions** with their line ranges and a kind: `function`, `method`,
  `class`, `interface`, `type`, `enum`, `struct`, `trait`, `impl`, `macro`,
  `module`. Each is qualified by what strictly encloses it (`Store.search`).
  Duplicates (same name and byte span) are dropped.
- **References**: call sites, constructor calls and type names, each marked
  as a use, an import, or a name passed as an argument. One reference per name
  per line; a definition's own name isn't a reference of itself. Not every
  language captures imports, arguments or type names.

Other files are indexed as text.

## Chunks

Limits (tuned over time): a definition fits in one chunk at 150 lines and
6,000 characters (a line counts its length + 1); windows are 100 lines; small
neighbours merge up to 50 lines.

1. Arrange definitions in a tree by line containment.
2. Walk each range: lines between definitions become `code` chunks in 100-line
   windows, under the enclosing definition's name (none at top level);
   all-blank windows are dropped.
3. A definition that fits is one chunk of its kind, named by its qualified
   name. One that doesn't is split into its children; one with no children is
   cut into 100-line windows of its kind.
4. A file without a grammar is cut into 100-line `text` windows.
5. Merge: a chunk joins the one before it when both are 25 lines or less, the
   span from the first's start to the second's end is 50 lines or less, and
   the joined text is 6,000 characters or less. Mixed kinds become `group`;
   names are combined.

Chunk text is the exact source lines joined with `\n`.

## Lexical search

A full-text index (SQLite FTS5, `unicode61` with diacritics removed) over each
chunk's `path + "\n" + text`, followed by the **split identifiers**: every
identifier (`[A-Za-z_][A-Za-z0-9_]*`) split at underscores, at a lower-case
letter or digit followed by an upper-case letter, and between an upper-case
run and a capitalised word; parts lower-cased, longer than one character,
without duplicates, joined by spaces. So `parseDiff` also matches `parse` and
`diff`, and `HTTPServer` matches `http` and `server`.

A query is split the same way. Its distinct tokens (`[A-Za-z0-9_]+`, longer
than one character) are each a quoted phrase, joined with `OR`, ranked by
BM25.

## Embeddings (optional)

- **What is embedded**: `{path} {name1}, {name2}\n{chunk text}` (or
  `{path}\n{text}` with no names), cut to 1,500 characters in all. Measured:
  4,000 characters took six times as long as 1,000.
- **A query for similar code** is the hunk's added and context lines, cut to
  1,500 characters, with no path.
- **Local embedder (default)**: `jinaai/jina-embeddings-v2-base-code`, ONNX at
  8-bit precision, mean pooling, normalised, batches of 16, no query or
  document prefix. Its runtime is an optional install; without it the index
  has no embeddings and says so once. About a tenth of a second per chunk on a
  recent laptop (measured).
- **Hosted embedder**: Voyage `voyage-code-3`, with `input_type` `document` or
  `query`, batches of 64, retrying rate limits and server errors 5 times with
  doubling waits from 1 second. Vectors are normalised.
- Vectors are stored as float32 arrays. Their length is taken from the first
  one stored.
- Embedding is resumable: chunks without a vector are picked up on the next
  run, a page at a time, each page sorted by text length (a batch is padded to
  its longest input).
- **Embedding cache**, shared by every index on the machine (or the server):
  the vector for SHA-256 of (embedder id, NUL, embedded text). Never evicted.
- Changing the embedder clears every vector, so the index is embedded again.
  Embedder ids: `local:{model}:q8` and `voyage:{model}`.

## Similarity search

Exact: every vector is compared with the query (dot product of normalised
vectors), all loaded into memory. A query vector of another length returns
nothing. Fine for tens of thousands of chunks; slow beyond that.

## Hybrid search

1. pool = max(4 × k, 40).
2. Take the top `pool` by similarity and the top `pool` by BM25 (BM25 fetches
   four times as many when a filter applies, then filters).
3. Fuse by reciprocal rank: score = Σ 1 ÷ (60 + rank + 1), ranks from 0.
   60 is the usual constant for reciprocal-rank fusion.
4. Without embeddings, BM25 alone.

## Storage

One SQLite file per checkout, keyed by the checkout's absolute path (its base
name plus the first 12 hex characters of its SHA-1), under `indexes/` in
swarmreview's home. WAL mode, a 30-second busy wait, and every write in one
immediate transaction, so two runs wait for each other instead of failing.

| Table | Holds |
| --- | --- |
| `meta` | `schema` version, `embedder` id, `maxFileBytes`, `updatedAt` |
| `files` | path, content hash, size, modification time, language, skip reason |
| `chunks` | id, path, start and end line, kind, names (JSON list), text, embedding |
| `symbols` | name, qualified name, kind, path, start and end line |
| `refs` | name, path, line, kind (use, import, argument) |
| `chunks_fts` | the lexical index, row id = chunk id |

- A different schema version drops and rebuilds everything. Bump it whenever
  the schema or chunking changes; chunk limits aren't stored.
- A different `maxFileBytes` forgets the skipped files, so they are judged
  again.
- `swarmreview status` opens the index read-only and never builds or migrates it.

## Queries

The tree-sitter queries, verbatim. Captures: `@def.<kind>` spans the whole definition, `@name` its name, `@ref` an identifier that refers to a symbol defined elsewhere, `@import` a name an import statement brings in, `@arg` a name passed as a value. A definition query that changes changes what context a review gets.

Extensions (case-insensitive): `.ts`, `.mts`, `.cts` TypeScript; `.tsx` TSX (the TypeScript query on the TSX grammar); `.js`, `.mjs`, `.cjs`, `.jsx` JavaScript; `.py`, `.pyi` Python; `.go` Go; `.rs` Rust; `.java` Java; `.rb` Ruby; `.cs` C#; `.c`, `.h`, `.cc`, `.cpp`, `.cxx`, `.hh`, `.hpp` C++; `.php` PHP.

### typescript, tsx

```scheme
(function_declaration name: (identifier) @name) @def.function
(generator_function_declaration name: (identifier) @name) @def.function
(method_definition name: (property_identifier) @name) @def.method
(lexical_declaration (variable_declarator name: (identifier) @name value: [(arrow_function) (function_expression)])) @def.function
(variable_declaration (variable_declarator name: (identifier) @name value: [(arrow_function) (function_expression)])) @def.function
(call_expression function: (identifier) @ref)
(call_expression function: (member_expression property: (property_identifier) @ref))
(new_expression constructor: (identifier) @ref)
(arguments (identifier) @arg)
(import_specifier name: (identifier) @import)

(class_declaration name: (type_identifier) @name) @def.class
(abstract_class_declaration name: (type_identifier) @name) @def.class
(interface_declaration name: (type_identifier) @name) @def.interface
(type_alias_declaration name: (type_identifier) @name) @def.type
(enum_declaration name: (identifier) @name) @def.enum
(type_identifier) @ref
```

### javascript

```scheme
(function_declaration name: (identifier) @name) @def.function
(generator_function_declaration name: (identifier) @name) @def.function
(method_definition name: (property_identifier) @name) @def.method
(lexical_declaration (variable_declarator name: (identifier) @name value: [(arrow_function) (function_expression)])) @def.function
(variable_declaration (variable_declarator name: (identifier) @name value: [(arrow_function) (function_expression)])) @def.function
(call_expression function: (identifier) @ref)
(call_expression function: (member_expression property: (property_identifier) @ref))
(new_expression constructor: (identifier) @ref)
(arguments (identifier) @arg)
(import_specifier name: (identifier) @import)

(class_declaration name: (identifier) @name) @def.class
```

### python

```scheme
(function_definition name: (identifier) @name) @def.function
(class_definition name: (identifier) @name) @def.class
(call function: (identifier) @ref)
(call function: (attribute attribute: (identifier) @ref))
```

### go

```scheme
(function_declaration name: (identifier) @name) @def.function
(method_declaration name: (field_identifier) @name) @def.method
(type_declaration (type_spec name: (type_identifier) @name)) @def.type
(call_expression function: (identifier) @ref)
(call_expression function: (selector_expression field: (field_identifier) @ref))
(type_identifier) @ref
```

### rust

```scheme
(function_item name: (identifier) @name) @def.function
(struct_item name: (type_identifier) @name) @def.struct
(enum_item name: (type_identifier) @name) @def.enum
(trait_item name: (type_identifier) @name) @def.trait
(impl_item type: (type_identifier) @name) @def.impl
(type_item name: (type_identifier) @name) @def.type
(macro_definition name: (identifier) @name) @def.macro
(call_expression function: (identifier) @ref)
(call_expression function: (field_expression field: (field_identifier) @ref))
(call_expression function: (scoped_identifier name: (identifier) @ref))
(macro_invocation macro: (identifier) @ref)
(type_identifier) @ref
```

### java

```scheme
(class_declaration name: (identifier) @name) @def.class
(interface_declaration name: (identifier) @name) @def.interface
(enum_declaration name: (identifier) @name) @def.enum
(record_declaration name: (identifier) @name) @def.class
(method_declaration name: (identifier) @name) @def.method
(constructor_declaration name: (identifier) @name) @def.method
(method_invocation name: (identifier) @ref)
(object_creation_expression type: (type_identifier) @ref)
(type_identifier) @ref
```

### ruby

```scheme
(method name: (_) @name) @def.method
(singleton_method name: (_) @name) @def.method
(class name: (constant) @name) @def.class
(module name: (constant) @name) @def.module
(call method: (identifier) @ref)
```

### csharp

```scheme
(class_declaration name: (identifier) @name) @def.class
(interface_declaration name: (identifier) @name) @def.interface
(struct_declaration name: (identifier) @name) @def.struct
(enum_declaration name: (identifier) @name) @def.enum
(record_declaration name: (identifier) @name) @def.class
(method_declaration name: (identifier) @name) @def.method
(constructor_declaration name: (identifier) @name) @def.method
(invocation_expression function: (identifier) @ref)
(invocation_expression function: (member_access_expression name: (identifier) @ref))
(object_creation_expression type: (identifier) @ref)
```

### cpp

```scheme
(function_definition declarator: (function_declarator declarator: (identifier) @name)) @def.function
(function_definition declarator: (function_declarator declarator: (qualified_identifier name: (identifier) @name))) @def.function
(function_definition declarator: (function_declarator declarator: (field_identifier) @name)) @def.method
(class_specifier name: (type_identifier) @name body: (_)) @def.class
(struct_specifier name: (type_identifier) @name body: (_)) @def.struct
(call_expression function: (identifier) @ref)
(call_expression function: (field_expression field: (field_identifier) @ref))
(call_expression function: (qualified_identifier name: (identifier) @ref))
```

### php

```scheme
(function_definition name: (name) @name) @def.function
(method_declaration name: (name) @name) @def.method
(class_declaration name: (name) @name) @def.class
(interface_declaration name: (name) @name) @def.interface
(trait_declaration name: (name) @name) @def.trait
(function_call_expression function: (name) @ref)
(member_call_expression name: (name) @ref)
(scoped_call_expression name: (name) @ref)
```
