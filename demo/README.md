# A build record as a discourse graph that an agent can read and write

A real game simulation's build record (4,492 notes: sources, quoted evidence, claims, questions, hypotheses, experiments, results and issues; 3,511 relations) kept in the Discourse Graphs grammar, with:

- **an MCP server** (TypeScript): an agent reads the graph and writes new notes; a write is refused unless it quotes its record file verbatim and fits the grammar;
- **a canvas** (tldraw 3.14.2): any note's neighbourhood drawn as cards and labelled arrows;
- **database rows** for the Discourse Graphs Supabase schema, loaded through its own `upsert_concepts` function into a hosted Supabase project.

The plugin referred to throughout is the Obsidian plugin of the [Discourse Graphs repository](https://github.com/DiscourseGraphs/discourse-graph).

![one value from its source to the result that tested it](docs/canvas-nmda-share.png)

```
pnpm install
pnpm test       # unit tests on the real vault (packages/graph, and the stdio test in apps/mcp), about 10 s; two of them call the vault's Python check as an independent referee
pnpm start      # stdio MCP server (its own package, apps/mcp)
```

Claude Code: `claude mcp add trusoma-dg -- pnpm --dir /path/to/demo start`

The notes are the single source: every table, configuration file and database is generated from them and compared byte for byte at each commit.

## MCP server

| tool                                                                                                               | what it does                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| search_nodes, get_node, get_linked_nodes, get_schema, get_relationships, get_relation_types, get_node_neighborhood | read the graph; the names and argument names follow the Discourse Graphs proof-of-concept MCP server                                                                                                                                                            |
| trace_value                                                                                                        | one model value's whole path: sources and verbatim quotes behind it, the hypotheses it informs, the runs and readings that tested them (failed ones included)                                                                                                   |
| list_gaps                                                                                                          | values with no related note (1,151 today, all Parameter notes: settings with no source), hypotheses no run has tested, hypotheses blocked by an open issue                                                                                                      |
| check                                                                                                              | the vault's commit check: validate every note, compare every generated file                                                                                                                                                                                     |
| add_note                                                                                                           | write a Question, Hypothesis, Experiment or Result note. The quote must be verbatim text of the named record file and every link must resolve to a note of the right type. A refusal returns its reasons and writes nothing. Left out when `TRUSOMA_READONLY=1` |

Writing is TypeScript only. `packages/graph/src/validate.ts` (zod) holds the rules: required properties, the quote found verbatim in its record file, the 31 allowed triples. `packages/graph/src/write.ts` writes the note file (a Question is titled with its quote) and adds the relations its links imply, with the ones the vault derives for a Result (it informs the question behind the tested hypotheses; a failed or null result of a one-hypothesis experiment opposes that hypothesis). A refused write leaves no trace. Two tests hold the writer to the vault's own Python tool: every probe-record note already in the vault is reproduced byte for byte from its properties, and after a write the vault's Python check (the one every commit runs) passes, generated files included.

Value notes (claims, evidence, sources) are not written by the server: they change generated configuration files and stay with the Python tool.

## Canvas (`apps/canvas`)

A tldraw 3.14.2 canvas over a static export of the vault, as a reading view: the canvas fills the window and the search and detail panels float over it. Search a note, and its neighbourhood (1 to 4 hops, 1 at the start) is drawn as cards with one labelled line per relation; a small neighbourhood is read top to bottom along its relations (what supports a note is above it, what it informs is below), a larger one in ranks by node type. A card shows a result's reading (pass, fail, no-signal). The canvas records are those of the Discourse Graphs Obsidian plugin: `discourse-node` cards with their props, `discourse-relation` shapes with tldraw's arrow props and relationTypeId, each end held by a `discourse-relation` binding, and the plugin's node migration sequence. What this view adds for drawing (the card's headline and reading, the line's routing hints) is kept in each shape's `meta`. "Save canvas" writes the drawing as the plugin's canvas file (frontmatter `tldr-dg`, the delimited JSON block, one wikilink and block reference per card).

```
cd apps/canvas
pnpm run build      # exports public/graph.json from the vault, type-checks, builds
pnpm run preview    # http://localhost:4173 (esbuild serve)
```

The published site puts the illustrated page (`site/index.html`, one static file drawn with three.js) at its root and this canvas under `explore/`. `packages/graph/test/site.test.ts` compares that page's note and relation counts with the vault.

Checked in a browser on 2026-11-15: the start view draws 4 cards and 4 relations for the value NMDA_SHARE_E16 (its evidence, the hypothesis it informs and the result that tested it); two hops draws 7 cards and 9 relations, back to the source (`docs/canvas-nmda-share.png`). The saved file loads into a tldraw store put together as the plugin does (its shape, binding and migration definitions restated here): 8 shapes and 8 bindings for the start view. Opened in Obsidian 1.15.1 with the plugin (Discourse Graph 1.8.0) on 2026-11-15: the plugin's canvas view draws the 4 cards and 4 labelled relations with no console error, and each card's block reference resolves to its note (`docs/obsidian-canvas.png`, file `docs/Canvas - NMDA share E16.md`).

## Database rows (`packages/graph/src/dgExport.ts`, `packages/graph/scripts/load-hosted.ts`)

The vault as the rows the Discourse Graphs Postgres function `upsert_concepts` takes, following the Obsidian plugin's own conversion: 50 schema rows (10 node types, 7 relation types, 31 allowed triples), one row per note and per relation.

```
pnpm run db:hosted
```

loads them into a hosted Supabase project that holds the Discourse Graphs schema, pushed with `supabase db push` (CLI 2.122.0, 84 of 84 migrations), by the same steps the Obsidian plugin takes: the `create-space` edge function makes the space and its account, the client signs in as that account, `create_account_in_space` gives the author, and the rows go through `upsert_concepts` under row-level security with supabase-js 2.118.0. 6,711 of 6,711 rows, no errors, unchanged on a second load, one claim read back, and a client that is not signed in reads no rows (2026-11-15, repository commit 1ae4c00). No service-role key is read; a local environment file, which is not in git, holds the project address, the public key and the space password. The counts of the last load are in `docs/hosted-load.json`. The schema's two edge functions (`create-space`, `create-group`) are deployed from their source unchanged, with the repository's import maps and configuration; `create-group` is deployed and refuses an anonymous caller, and has not been used to make a group. The rows are compared one by one with the output of the plugin's own conversion code (`test/theirConversion.test.ts`, run when `DG_REPO` is set).

## Compatibility check (`packages/graph/scripts/check-upstream.ts`)

```
DG_REPO=/path/to/discourse-graph pnpm run check:upstream
```

The vault is read and written in Obsidian with the Discourse Graphs plugin, so what this software writes has to stay readable by it. The check reads a checkout of the plugin's repository and compares: canvas record definitions and canvas file constants, the versions of the shared packages, the lint preset and formatting (the preset is the plugin's, as `@repo/eslint-config`), row equality with the plugin's own conversion, and the recorded hosted load. A dependency the plugin's repository does not have is listed as an exception, not counted as a pass; the MCP SDK, used only in `apps/mcp`, is named as an addition. CI runs the check on every push against a pinned commit.
