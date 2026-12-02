# Changelog

All notable changes to this project are documented here, following
[Keep a Changelog](https://keepachangelog.com) and [Semantic Versioning](https://semver.org).
Entries describe effects users can see, under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`
or `Security` - never internal refactors.

## [Unreleased]

### Added

- `BEEP duration, pitch` - play a square-wave tone.
- `PLAY string1 [, string2 [, string3]]` - up to 3 simultaneous channels of AY-chip-style music via
  a note-string DSL; blocks until every channel finishes.
- `APLAY string1 [, string2 [, string3]]` - non-blocking counterpart to `PLAY`; `"-"` as a channel
  string updates one channel of an already-running `APLAY` without disturbing the others.
- MCP: `bazlang_stack` tool - GOSUB return frames and active FOR loops.
- MCP: `bazlang_breakpoint(list)` - query which breakpoints are currently armed.
- MCP: `bazlang_eval(action=vars)` - list every currently-defined variable, array, and `DEF FN`; a
  later change extended it to also report numeric/string arrays and `DEF FN` definitions.
- MCP: `bazlang_eval(action=exec)` - run any single immediate-mode statement, not just `LET`.
- MCP: `bazlang_eval(action=array)` - return a whole array's contents in one call.
- MCP: `bazlang_step(action=status)` - report the current pause state without executing anything.
- MCP: `bazlang_step`'s `step_into`/`step_over` actions - single-statement stepping.
- MCP: `bazlang_program(action=save_file)` - write the loaded programme to a file.
- MCP: a per-call wall-clock safety timeout (`timeoutMs`, default 30s) on
  `run`/`goto`/`go`/`step_into`/`step_over`, so a programme with no breakpoint of its own can't
  block a call forever.
- `PLAY`/`APLAY`: triplet duration codes `10`-`12` (triplet semi-quaver/quaver/crotchet) and tied
  notes (`<duration>_<duration><note>`, e.g. `3_5A`), matching the ZX Spectrum 128 manual's own
  duration-code table and tie example exactly. Previously reserved as parse errors.
- `TL$ s$` - string with the first byte removed (ZX80 BASIC's "truncate left"), and `UTL$ s$` -
  BazLang's Unicode-aware counterpart, removing the first whole codepoint instead. Together with
  `CODE`/`UCODE`, iterate a string byte-by-byte or codepoint-by-codepoint.
- `EXIT` - a REPL-only command (alongside `DELETE`/`EDIT`/`RENUM`/`REFORMAT`) that ends the REPL
  session, the same as Ctrl+D.
- Syntax highlighting, both while typing at the REPL prompt and in `LIST` output: keywords in teal,
  a numbered line's leading line number in dark grey, string literals in yellow, a `REM` comment's
  text in italic dark grey (the `REM` keyword itself stays teal), and the REPL-only commands
  (`DELETE`, `EDIT`, `EXIT`, `RENUM`, `REFORMAT`) in green. The REPL's accepted-line echo is
  highlighted the same way, with its `❯` marker in blue, matching the live input prompt's own
  marker.

### Changed

- MCP debugging moved from the hand-rolled `AgentDebugger` text protocol to a native MCP server
  (`McpServer`/`DebugEngine`) targeting the 2026-07-28 MCP specification - see
  [ADR-0004](docs/decisions/0004-which-mcp-protocol-revisions-and-front-ends.md).
- `RENUM` now takes SAM Coupé BASIC-style arguments: `RENUM [lines] [LINE l] [STEP s]`. An optional
  leading line range (the same `TO` syntax as `LIST`/`DELETE`/`REFORMAT`) selects which existing
  lines to renumber; `LINE l` sets the new starting line number; `STEP s` sets the new increment.
- `STOP` typed directly at the REPL prompt no longer exits the session - it now only raises
  `9 STOP statement` and leaves the REPL running, matching real ZX81/ZX Spectrum BASIC. Use the new
  `EXIT` command (or Ctrl+D) to quit instead.
- Numbers used where a whole number is required - array and string subscripts, slice bounds, `DIM`
  sizes, colours, `PLOT`/`PRINT AT`/`TAB` positions, `CHR$`/`UCHR$` codes, `LIST`/`RENUM` ranges -
  are now rounded to the nearest integer, as Sinclair ZX BASIC does, instead of truncated; e.g.
  `a(1.6)` now reads `a(2)`. `GO TO`/`GO SUB`/`RUN`/`RESTORE` already rounded.
- MCP: the server now also answers the legacy `initialize` handshake (and `ping`) for revisions
  2025-11-25 and 2025-06-18, so clients that have not adopted 2026-07-28 yet - including Claude
  Code - can connect and use the same tools. Previously `initialize` failed with `-32601`.

### Removed

- The `AgentDebugger` text protocol, `DebugSession`, and the `runAgentDebugger` Gradle task,
  superseded by the MCP server above.

### Fixed

- A one-dimensional fixed-length string (`DIM a$(5)`) can now be indexed and sliced (`a$(2 TO)`,
  `a$(4)`, `LET a$(2 TO 3)="XY"`); these previously failed with `3 Incorrect dimensions`.
- Assigning a string-array element to an overlapping later slice of itself
  (`LET b$(1, 2 TO) = b$(1)`) no longer repeats the first byte (`AAAAA`); it copies the original
  bytes (`AABCD`), as ZX Spectrum BASIC does.
- The REPL's bottom status line no longer loses its last character (e.g. "BazLang REPL" rendering as
  "BazLang REP" on Windows Terminal) - a `\033[K` immediately after a line that exactly filled the
  terminal width erased the cell it had just written, since auto-wrap is off for this render and the
  cursor sits on the last column rather than past it.
- `bazlang_program(load_file/save_file)` no longer lets a `path` containing an unescaped `"` close
  the synthesised `LOAD`/`SAVE` statement early and have the remainder parsed as further BASIC
  statements; a syntactically invalid path for the host platform now reports as a normal
  file-not-found error instead of crashing with an internal error.
- A breakpoint (particularly an `ELAPSE` one) no longer silently cancels a REPL command
  (`LOAD`/`NEW`/a numbered-line edit/an assignment) dispatched through the immediate-mode execution
  path.
- `AND` chained after a string comparison (e.g. `IF r$ <> "Y" AND r$ <> "n" THEN ...`) now parses as
  `(r$ <> "Y") AND (r$ <> "n")` instead of letting the comparison's right-hand string operand
  swallow the `AND` (`r$ <> ("Y" AND (r$ <> "n"))`); confirmed against real ZX81/ZX Spectrum BASIC.
- `PLAY`/`APLAY`'s `V0`-`V15` volume now follows the AY chip's measured logarithmic curve instead of
  a flat linear divide, so relative loudness between two volume settings matches real hardware (e.g.
  `V8` no longer plays too loud relative to `V15`).
- `PLAY`/`APLAY` tone edges no longer always land on a whole-sample boundary - a transition that
  falls mid-sample is now averaged across that sample instead of point-sampled, reducing the audible
  aliasing a naive square-wave oscillator produces on higher notes.
- Error attribution now consistently reports the statement index within the line, not just the line
  label: expression evaluation (undefined variable, subscript out of range, ...), `FOR` without
  `NEXT`, `NEXT` without `FOR`, `RETURN` without `GOSUB`, `GO TO`/`RUN` with an out-of-range line
  label, a jump to a since-deleted line or statement (`N Statement lost`), `LOAD`/`SAVE`/`VERIFY`
  file errors, and a bad `PLAY`/`APLAY` channel string (an out-of-range `O`/`T`/`V`/`W`/`X`/`M`
  argument, a malformed note, or a note pitched out of range) previously defaulted to statement 1
  regardless of where the triggering statement actually was on its line. `ReportException`'s
  constructor now always requires an explicit statement index, so this class of bug can't recur
  silently.
- A very large line number in `GO TO`/`GO SUB`/`RUN`/`RESTORE` (e.g. `GO TO 4294967326`, which is
  2^32 + 30) now reports `B Integer out of range` instead of wrapping round and jumping to an
  unrelated line (here, line 30).
- A `GO SUB` that fails with `B Integer out of range` no longer leaves a return address on the
  `GO SUB` stack for a later `RETURN` to jump to.

### Security

- Constrain Checkstyle's transitive `com.google.guava:guava` dependency to `33.7.2-jre` via
  `gradle/temporary-dependency-overrides.gradle.kts` to patch CVE-2026-102554 (GHSA-xxph-c9ww-hj94 /
  Dependabot alert #3) until Checkstyle releases an upstream update bundling Guava 33.7.2+.
