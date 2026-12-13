# Documentation map

What each document in this project is for, who reads it, how long it lives, and **where a given fact
belongs**. Start here when you have something to write down and are not sure which file it goes in.

## Where does it go?

The kind of sentence you are writing usually settles it:

| If you are writing...                                                                   | It belongs in                                                     |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| "the system does X"                                                                     | the specification                                                 |
| "X is out of scope"                                                                     | the specification's scope                                         |
| "we chose X because Y"                                                                  | an ADR                                                            |
| "X used to be Y, now it is Z"                                                           | the changelog                                                     |
| "we should do X", or "X is worth doing once Y is true"                                  | the plan, naming any trigger Y                                    |
| "we knowingly differ from the reference/spec here", or "X is unhandled, and we know it" | `docs/quirks.md`, accepted-wrong behaviour pinned by a test       |
| "X is deliberately not tested"                                                          | `docs/testing.md`                                                 |
| "source A says X, and I checked"                                                        | a research note                                                   |
| "this code is like this because..."                                                     | a comment beside it, or an ADR it names if the reason spans files |
| "this code used to..."                                                                  | the commit message, never a comment                               |
| "this code should also..."                                                              | the plan; a `TODO` names the entry                                |
| "the API accepts X"                                                                     | the machine-readable contract, linked from the specification      |
| "an agent working here needs to know X"                                                 | `AGENTS.md` if routing or a hazard, else the fact's own document  |
| "this is how each document is used"                                                     | this file                                                         |

## Layout

```text
DOC-MAP.md               this file - the map
README.md                orientation, one screen, links outward
AGENTS.md                orientation for coding agents - routes here
CHANGELOG.md             what shipped
docs/
  spec/README.md         the behaviour contract - an index over spec/
  spec/
    language.md          the language reference (BazLang programmers)
    architecture.md      grammar, Java structure, execution model (interpreter implementers)
    mcp.md               MCP debugger protocol and tool reference (MCP client developers)
  plan/README.md         single ranked backlog, entries tagged bug/debt/feature/docs
  plan/*.md              optional: per-entry plan notes
  plan/0000-template.md  optional: plan-note template
  decisions/README.md    optional: index of decision records, generated
  decisions/*.md         decisions, numbered, accepted only by the owner
  quirks.md              deliberate deviations and accepted-wrong behaviour
  research/*.md          sourced findings with confidence levels
  testing.md             test strategy, and what is deliberately not covered
app-bazlang/README.md    module orientation, links outward
lib-cell/README.md       this library's whole documentation
lib-repl/README.md       this library's whole documentation
```

This repository has three Gradle modules, but only one product: `app-bazlang` is the interpreter,
`lib-cell` and `lib-repl` are small internal libraries with no consumers outside it. Documentation
stays repository-wide under `docs/`, rather than moving under a module, because it describes one
thing, not several independent ones. The module READMEs are aliases of the root `README.md`; the two
library READMEs are also each library's whole documentation.

A directory's index, if it has one, is its `README.md`. A `docs/name.md` that outgrows one file
moves to `docs/name/README.md`, with its parts beside it and every link to it fixed in the same
commit; `docs/name.md` never sits beside `docs/name/`. The specification is the usual case: its
members can be machine-readable - schemas, interface definitions - and each gets its own row below.
Here `docs/spec/README.md` indexes `language.md`, `architecture.md` and `mcp.md`, and the ANTLR
grammar `app-bazlang/src/main/antlr/BazLang.g4` is the executable source of truth for syntax, not a
description of one.

## Artefacts

| Artefact                     | Purpose                                                                                                                                                                                                  | Content     | Mutability         | Audience                     |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ------------------ | ---------------------------- |
| `DOC-MAP.md`                 | This map: what each document is for, and where a fact belongs                                                                                                                                            | routing     | rewritten in place | contributor                  |
| `README.md`                  | Orients a newcomer in one screen, and links outward                                                                                                                                                      | orientation | rewritten in place | owner, contributor, consumer |
| `app-bazlang/README.md`      | **Alias** of `README.md`, scoped to the interpreter module                                                                                                                                               | orientation | rewritten in place | owner, contributor, consumer |
| `lib-cell/README.md`         | **Alias** of `README.md`, scoped to the library; also its whole documentation                                                                                                                            | orientation | rewritten in place | owner, contributor, consumer |
| `lib-repl/README.md`         | **Alias** of `README.md`, scoped to the library; also its whole documentation                                                                                                                            | orientation | rewritten in place | owner, contributor, consumer |
| `AGENTS.md`                  | **Loaded every session**. Routes a coding agent to this map, and names the hazards specific to working here                                                                                              | routing     | rewritten in place | contributor (agents)         |
| `docs/spec/README.md`        | The BazLang behaviour contract; an index over `docs/spec/`, naming the grammar as its machine-readable member. Uses [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) keywords for requirement strength | behaviour   | rewritten in place | consumer, contributor        |
| `docs/spec/language.md`      | The language reference: lines, variables, operators, commands, functions, slicing and errors                                                                                                             | behaviour   | rewritten in place | consumer                     |
| `docs/spec/architecture.md`  | Grammar, Java package and class structure, execution model, and performance-load-bearing patterns; the grammar itself is the machine-readable member                                                     | behaviour   | rewritten in place | contributor                  |
| `docs/spec/mcp.md`           | The MCP debugger's JSON-RPC protocol and tool reference                                                                                                                                                  | behaviour   | rewritten in place | consumer                     |
| `docs/decisions/README.md`   | Index of decision records, generated by `tools/doc-kit-index-decisions.sh`. Optional                                                                                                                     | index       | generated          | owner, contributor           |
| `docs/decisions/*.md`        | Why a choice was made. Follows the [MADR](https://adr.github.io/madr/) minimal template; rules in `0000-template.md`                                                                                     | rationale   | amendable          | owner, contributor           |
| `CHANGELOG.md`               | What shipped that users can see. Follows [Keep a Changelog](https://keepachangelog.com) and [SemVer](https://semver.org)                                                                                 | history     | append-only        | consumer                     |
| `docs/plan/README.md`        | Single ranked backlog, entries tagged bug/debt/feature/docs                                                                                                                                              | intent      | volatile           | owner, contributor           |
| `docs/plan/*.md`             | Plan notes for one entry. Optional                                                                                                                                                                       | intent      | disposable         | contributor                  |
| `docs/plan/0000-template.md` | **Template.** Plan-note template. Optional                                                                                                                                                               | template    | rewritten in place | contributor                  |
| `docs/quirks.md`             | Deliberate deviations, and bugs knowingly left unfixed - the one artefact that says _do not change this_                                                                                                 | deviation   | rewritten in place | consumer, contributor        |
| `docs/research/*.md`         | Sourced findings with explicit confidence levels, named `NNNN-title.md`; shape in `0000-template.md`                                                                                                     | finding     | rewritten in place | contributor                  |
| `docs/testing.md`            | Test strategy, and what is deliberately _not_ covered                                                                                                                                                    | coverage    | rewritten in place | contributor                  |

## Property values

The closed sets used in the artefacts table:

| Property   | Values                                                                                                                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Content    | `routing`, `orientation`, `behaviour`, `deviation`, `rationale`, `intent`, `history`, `finding`, `vocabulary`, `procedure`, `coverage`, `index`, `source`, `template`, `instruction` |
| Mutability | `rewritten in place`, `amendable`, `append-only`, `volatile`, `disposable`, `generated`                                                                                              |
| Audience   | one or more of `owner`, `contributor`, `consumer`, `end-user`, `operator`                                                                                                            |

## Lifecycle

| Artefact                     | Created when                             | Removed / closed when                                            |
| ---------------------------- | ---------------------------------------- | ---------------------------------------------------------------- |
| `DOC-MAP.md`                 | the structure is first agreed            | never - revised when an artefact is added, removed or repurposed |
| `README.md`                  | project starts                           | never                                                            |
| `app-bazlang/README.md`      | the module is created                    | never                                                            |
| `lib-cell/README.md`         | the module is created                    | never                                                            |
| `lib-repl/README.md`         | the module is created                    | never                                                            |
| `AGENTS.md`                  | agents began working in the repository   | never                                                            |
| `docs/spec/README.md`        | behaviour is decided                     | never - edited forever                                           |
| `docs/spec/language.md`      | behaviour is decided                     | never - edited forever                                           |
| `docs/spec/architecture.md`  | behaviour is decided                     | never - edited forever                                           |
| `docs/spec/mcp.md`           | behaviour is decided                     | never - edited forever                                           |
| `docs/decisions/README.md`   | first decision is recorded               | never                                                            |
| `docs/decisions/*.md`        | a choice a newcomer would question       | deprecated or deleted, with the owner's permission               |
| `CHANGELOG.md` entry         | with each user-visible change            | never                                                            |
| `docs/plan/README.md` entry  | idea occurs - one paragraph, no design   | **deleted** when done, not struck through                        |
| `docs/plan/*.md`             | work begins on an entry                  | work completes                                                   |
| `docs/plan/0000-template.md` | plan notes are first kept                | when plan notes are no longer kept                               |
| `docs/quirks.md` entry       | a deviation is chosen, or a bug accepted | when the deviation ends                                          |
| `docs/research/*.md`         | a question is investigated               | never - confidence gets revised                                  |
| `docs/testing.md`            | the second test approach appears         | never                                                            |

## Flow

A change moves through the documents in this order:

`docs/plan/README.md` entry -> (optional `docs/plan/` note) -> **ADR** if a real choice was made ->
regenerate **`docs/decisions/README.md`** if kept -> **`docs/spec/README.md`** updated in present
tense (or the `docs/spec/` member it indexes) -> **`CHANGELOG.md`** line if user-visible ->
`docs/plan/README.md` entry **deleted**.

Most changes skip the ADR and the plan note. Nothing skips the deletion.

## Rules

1. **Facts have one home.** A table, a list of more than three values, or a process of three or more
   steps should appear once; short instructional copies and template/instance pairs may repeat.
2. **Prose links to a machine-readable contract and never restates it.** It covers only what the
   contract cannot express: rationale, invariants, units, ownership, policy.
3. **A generated view is never hand-edited.** It carries a header naming what generates it, and
   regenerating it produces no diff. An ordered, immutable-once-applied sequence - migrations - is
   changelog-shaped; the specification is the current shape.
4. **Write the least that is true.** No history or account of how you got there, in documents or
   code comments.
5. **Code names the record, not the reverse.** A comment beside constrained code names the ADR or
   quirk that governs it. A document names code only where it must, as a quirk does; the reference
   goes stale.
6. **Cite a decision record as `ADR-NNNN`**, and another repository's record by a link. A citation
   says as little about the record as it can, and is fixed in the same commit as a change to the
   record that makes it untrue.

## Deliberately not here

Absent on purpose, so that adding any of them later is a decision rather than a drift. Each entry
says where its facts go meanwhile, so that an agent holding one does not invent a home for it:

- **A separate technical-debt file** - debt is a `debt` tag in the plan.
- **An issue tracker**, until the backlog outgrows a file - roughly 20-30 open items.
- **Community health files** - `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` - until people
  other than the owner contribute regularly.
- **`RELEASING.md`** and a **runbook file** - a release procedure or runbook is a how-to.
- **Tutorials and an FAQ** - both go stale fast. Write a how-to instead, and file each answer where
  the table above says.
- **`docs/glossary.md`.** The domain has real jargon (report codes, the flat skip-scan, flattened
  statement addressing, the `DATA` pointer), but it is defined once at the point each term is
  introduced. Revisit if cross-references start getting confusing.
- **`docs/archive/`.** Nothing has yet had its currency called into question strongly enough to
  archive rather than fix or delete.
- **A specification or decision tree for `lib-cell` or `lib-repl`.** Both are small, internal-only
  libraries with a single consumer (`app-bazlang`); their `README.md` already states their whole
  contract.
- **`docs/howto/`.** There are no recurring operational procedures; the READMEs cover the few
  commands.
- **`docs/sources/`.** The research notes carry their own citations; a checksummed manifest is not
  maintained.
- **Local `.agents/` tooling.** It is agent tooling, not project documentation, and is not mapped.

## Adding a new kind of document

Write a fact down only if it will be read more than once and cannot be found by looking at the code,
configuration or layout. A new document needs a **distinct content, mutability and audience** from
everything in the artefacts table; sharing all three makes it a section or tag in the other. The
checker warns about a shared triple. Two files holding different facts of one kind, such as two
directories' `README.md` files, leave the warning.

Two exceptions, each marked in its purpose cell. An `**Alias**` only points at another artefact,
exists because a tool or reader looks for that path, and takes that artefact's properties. A file a
tool loads into every session, such as `AGENTS.md`, is `**Loaded every session**`. If it passes, add
it to the layout, artefacts and lifecycle tables in the same commit. A map that omits an artefact is
worse than no map, because it is believed.
