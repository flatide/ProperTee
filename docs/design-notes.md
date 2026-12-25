# Language Design Notes

Open design questions for the ProperTee language. This file is the **index**; the analysis and discussion live in the [GitHub issues](https://github.com/flatide/ProperTee/issues). Each issue follows the same format: current behavior (spec citation) → problem → proposal → impact/compatibility → alternatives.

Snapshot: **2026-07-05**, spec v0.12.0. Update this file when issues close or new ones are filed.

## Landed — spec v0.48.0: a loop goes over a copy of its collection (2026-12-25)

| Item | Resolution |
|---|---|
| The spec did not say what a loop gives when its body changes the collection. Java copied the outer array or object only, so `a.3 = 9` did not reach the loop and `a.2.x = 9` did; JavaScript went over the live collection, so both did (no issue — found while making the JavaScript runtime follow Java, and raised by the user: for a loop to work under concurrency, its array must not change while it runs) | The loop goes over a deep copy taken when it starts; the variable is changed at once and stays changed. **Why a copy and not an error for changing the collection** (chosen by the user): assignment, arguments and thread snapshots all copy, so a loop now follows the same rule; changing the elements one by one (`prices.$i = price * 2`) is what people write and stays possible; and an error would come only when the assignment runs, maybe in a function the body calls, with part of the array already changed. Other threads were never the problem: a worker has its own copy of the globals and of its arguments. **The price** is that a change made in the body is not in the loop variable and nothing says so; the current element is read with the key. The copy takes the time and memory of an assignment, and a `FILE_LINES` array is still streamed. |

## Landed — spec v0.47.0: a module can import other modules (2026-12-24)

| Item | Resolution |
|---|---|
| An imported source could not contain imports (depth exactly one since v0.23.0), so a module could not build on another one (no issue — requested by the user) | A module imports as the entry does, to any depth. The limit had no reason on record; v0.23.0 was the first version. **One instance per module/version in a run, whoever imports it** (chosen by the user over one instance per importer): `config::init(...)` in the entry is seen by every module that imports `config`, and it is what "each resolved module/version has isolated globals" already said. **Circular imports are refused before the run, with the way round in the message** (chosen by the user over allowing them): that keeps "a module's imports are loaded before it" true, and the reader is told which files to look at. What follows from the existing rules: an alias is the source's own (a module sees neither the entry's aliases nor its importer's, and passes none on), a duplicate is one within a source, different versions are different modules, and everything is validated before the first statement. An import without a version is resolved once per run, so that a version published while a run loads cannot split it. |

## Landed — spec v0.46.0: `LIST_DIR` options for types and hidden entries (2026-12-22)

| Item | Resolution |
|---|---|
| `LIST_DIR` / `LIST_DIR_NAMES` listed everything, so a script that wanted only folders, only files, or no hidden entries filtered in a loop (no issue — requested by the user, who proposed a third argument) | Both take an object as their last argument: `LIST_DIR(".", "*.png", {"type": "file", "hidden": true})`. **Why an object** (chosen by the user over a string of words and over two plain arguments): each value says what it is, as in `HTTP_GET`'s options, and another option can be added. **Why the types are `"file"`, `"dir"` and `"link"`:** they are the words the listing itself gives in `type`, so what is asked for is what comes back; several are separated by commas, as patterns are. It follows that `LIST_DIR_NAMES`, to which every link is a `"link"`, leaves out links to files when asked for `"file"`. **Breaking: hidden entries are left out by default** (chosen by the user over keeping them): most scripts do not want `.git` or `.DS_Store`, and `ls` does the same. **Why a pattern that begins with a dot does not bring them back:** one rule, whatever the pattern — a shell's exception would need rules for `[.]x`, `{.a,b}` and several patterns in one. Hidden means a leading dot everywhere, so a listing does not depend on the platform. An unknown type or option is an error Result, not ignored, because a misspelt `hidden` would silently list the wrong entries |

## Landed — spec v0.45.0: a thread's progress, `PROGRESS` (2026-12-18)

| Item | Resolution |
|---|---|
| A monitor could see that a worker was running and the newest line of its `SHELL` command, but not how far the worker's own code had come: a worker cannot write a global, and its value arrives when it ends. A script went outside the language for it — it printed, or wrote a file the monitor read (no issue — asked by the user: is external I/O the only way to learn a thread's progress?) | `PROGRESS(value)` keeps any value as the calling thread's progress, in place of the one before, and returns `{}`. The monitor's thread information has a `progress` field after `state` (`{}` until the worker gives one; still there after the worker has ended). **Why a one-way value and not a shared variable:** purity stays whole — a worker still sees nothing of another worker, and only the monitor's capture and the host read it, so nothing a worker computes can depend on it. **Why the monitor's `PROGRESS` is the progress of the thread that runs the block:** the watchdog watches for that thread, which waits at the block, so a monitor that counts ended workers can pass the count on — to the outer block's monitor when the thread is a worker, to the host when it is the main thread. **Why it is allowed outside `multi`:** a function that reports progress would otherwise fail when called directly; there it is the main thread's progress, which a host may show. **Why any value:** the runtime does not interpret it, so the script says progress the way its readers want it (`37`, `"2/3"`, `{"done": 2, "of": 3}`). Mildly breaking only for a monitor that prints, compares or loops over a whole thread-information object |

## Landed — spec v0.44.0: the file encodings are a closed list (2026-12-18)

| Item | Resolution |
|---|---|
| v0.43.0 let a runtime know more encodings than the six every runtime knows, so the runtimes differed: Java took about a hundred JDK charsets and the JDK's aliases, Rust the six under those aliases, the JavaScript playground the six under the spec's names (no issue — raised by the user while porting v0.43.0 to Rust: the encodings the spec supports officially need to be limited) | The six encodings — `UTF-8`, `US-ASCII`, `ISO-8859-1`, `windows-1252`, `EUC-KR`, `CP949` — are the only ones, and their names are the eleven of the table (`UTF8`, `ASCII`, `LATIN1`, `CP1252`, `MS949` being the second names), in any letter case. No runtime takes another encoding or another name; any other name is `READ_FILE() unsupported encoding 'Shift_JIS'`. **Why closed rather than "at least these":** an encoding is a table, and a runtime that borrows its platform's tables borrows that platform's variants and aliases too (the JDK's `Cp949` is IBM's code page; WHATWG's `euc-kr` is `CP949`; its `latin1` is `windows-1252`), so "may know more" made a script's meaning depend on where it ran. A closed list can be checked byte for byte in every runtime. **Why the names are closed as well:** the playground took only the spec's names, so a JDK alias that worked in Java and Rust failed there. A file in another encoding is still read and written back byte for byte as `ISO-8859-1`. Breaking only against runtimes that took more (Java 0.57.0–0.58.0, Rust 0.8.0) |

## Landed — spec v0.43.0: file encodings (2026-12-17)

| Item | Resolution |
|---|---|
| Every text file was UTF-8, so a legacy file in another encoding could not be read and written back (no issue — requested by the user, who asked for built-in support) | `READ_FILE`, `READ_LINES`, `FILE_LINES`, `WRITE_FILE`, `WRITE_LINES` and `APPEND_FILE` take the file's encoding as their last argument: `READ_FILE(path, "EUC-KR")`. An argument on the existing functions rather than new ones or an options object, because the encoding is a property of the file each of them touches; in `READ_LINES` it is the last argument wherever that is, so `start` and `count` need not be written to reach it. Every runtime knows `UTF-8`, `US-ASCII`, `ISO-8859-1`, `windows-1252`, `EUC-KR` and `CP949`; a runtime may know more, but only encodings that write ASCII as ASCII, which lets a file be split into lines before it is decoded — `UTF-16`, `UTF-32` and EBCDIC are refused. `EUC-KR` is strict KS X 1001, as Java, Python and iconv read it, and `CP949` is the Windows superset (not IBM's code page 949, which Java gives that name). Nothing is replaced: bytes that are not valid are an error naming the line, a character the encoding lacks is an error naming it and nothing is written. The same rule now covers UTF-8, where `READ_FILE` / `READ_LINES` had been left to the runtime. JSON files stay UTF-8. Non-breaking apart from a last argument that used to be ignored. |

## Landed — spec v0.42.0: several `LIST_DIR` name patterns in one (2026-12-17)

| Item | Resolution |
|---|---|
| `LIST_DIR` / `LIST_DIR_NAMES` took one glob, so listing the `.txt` and the `.png` files meant the brace form or two calls (no issue — requested by the user, who proposed `,` or `;` as the separator) | `pattern` can hold several patterns separated by `,` or `;` — `LIST_DIR("/some", "*.txt, *.png")` — and an entry is kept when its name matches any one of them. Both separators are taken. Spaces next to a separator belong to neither pattern, so the form people write, with a space after the comma, does not silently look for names that begin with a space. Nothing separates inside `{...}` and `[...]`, so `{a,b}` alternatives are unchanged; `\,` and `\;` match the characters. One of them left empty is an error Result. Breaking only for a pattern that matched a literal `,` or `;` outside braces and sets. |

## Landed — spec v0.41.0: `null` is the empty object (2026-12-04)

| Item | Resolution |
|---|---|
| A function could return `null`, and a script had to check for it before every use — a second "no value" beside `{}` (no issue — raised and decided by the user) | **Breaking**: `null` is no longer a seventh type but the empty object `{}`, written the way JSON writes it. Whatever works on `{}` works on `null` (`null == {}`, `TYPE_OF` → `"object"`, `LEN` is 0, a loop runs zero times, a member can be written into it); only display and JSON write the two differently, and the writing stays with the value, so JSON round-trips as before, member by member too. Supersedes the "seventh value type" of v0.8.0 below; "no implicit null" stays — the language never writes `null` on its own. Rejected on the way: a runtime error when a function returns `null` (the script still has to check), and `null` living only inside arrays and objects, read out as `{}` (a member-by-member copy lost it). Nothing fails at load, so the migration note lists what to look for. |

## Landed — spec v0.12.0: reserved all-uppercase function namespace (2026-07-05)

| Item | Resolution |
|---|---|
| ALL-CAPS builtins replaceable by script functions — signal/guarantee mismatch (no issue — grew out of a rejected `sleep`-keyword proposal; analyzed in [design-draft-reserved-uppercase-namespace.md](design-draft-reserved-uppercase-namespace.md), adopted by user decision) | **Breaking**: `function NAME` where NAME matches `^[A-Z][A-Z0-9_]*$` is a definition-time runtime error. The ALL-CAPS convention becomes a guarantee (always built-in/host); future built-in additions become structurally non-breaking; supersedes v0.11.0's shadowing rule for built-ins (the order rule survives for non-reserved host externals). Fixtures: 104 removed, 75 renamed its helper, 105/106 added. The `sleep`-keyword proposal is rejected and recorded in the draft §2; the suspension model is now spec'd in LANGUAGE.md §Blocking and Suspension. |

## Landed — spec v0.11.0: function-name resolution pinned (2026-07-05)

| Item | Resolution |
|---|---|
| Script-function vs built-in dispatch divergence (no issue — surfaced by a v0.10.0 docs-accuracy review, adopted directly by user decision) | Resolution order specified: host-blocked check → script-defined functions → built-ins/externals. Script functions shadow all built-ins/externals in every runtime (the reference runtime's existing order); v1/js switched from builtins-first to script-first. Externals cannot replace `FAIL`/`UNWRAP`; `PRINT`/`SLEEP`-named externals stay implementation-defined. Fixture 104 pins it. Rationale: new spec built-ins must never change what existing scripts' calls resolve to. |

## Landed — spec v0.10.0: Result escalation `FAIL`/`UNWRAP` + genuine Results (2026-07-04)

| Item | Resolution |
|---|---|
| Script failure escalation (no issue — analyzed in [design-draft-result-handling.md](design-draft-result-handling.md), adopted directly by user decision) | Non-breaking additive batch: `FAIL(message)` escalation, brand-keyed `UNWRAP(res[, msg])`, `OK`/`ERR` constructors, `IS_RESULT`, and the *genuine Result* origin rule (§9 B안 of the draft — full first-class type rejected). No grammar/keyword changes; existing fixtures byte-identical. The TeeBox-side unconditional Result envelope (draft §5) remains a separate, not-yet-scheduled track. |

## Landed — docs/tooling (no spec version): `not` precedence footgun (2026-07-03)

| # | Title | Resolution |
|---|---|---|
| [#8](https://github.com/flatide/ProperTee/issues/8) | `not a == b` parses as `(not a) == b` — silent-false footgun with mixed types | Documentation + tooling per the issue's proposal; no grammar change. LANGUAGE.md §Precedence warning (EN/KO); vscode extension 0.3.0 ships a diagnostics provider flagging the `not <operand> ==/!=` shape (the corrected `not (…)` form is not flagged); vim highlights the shape as `WarningMsg`; the playground prints a parse hint before running. |

## Landed — spec v0.9.0: `elseif` (2026-07-03)

| # | Title | Resolution |
|---|---|---|
| [#3](https://github.com/flatide/ProperTee/issues/3) | Add `elseif` — else-if chains require nested blocks with stacked `end`s | Lua-style `elseif` per the issue's proposal — one chain, one `end`; first true arm wins, later conditions unevaluated; strict-boolean (v0.7.0) applies per evaluated condition; hiding `if` covers the chain. Nearly non-breaking: `elseif` becomes reserved. |

## Landed — spec v0.8.0: first-class `null` (2026-07-02)

| # | Title | Resolution |
|---|---|---|
| [#4](https://github.com/flatide/ProperTee/issues/4) | JSON `null` becomes `{}` — JSON round-trips are lossy | `null` is the seventh value type, under a "**no implicit null**" principle: the language never produces it (missing args / bare `return` stay `{}`); it enters only via the `null` literal or data (`JSON_PARSE`, host values), and misuse (conditions/logic/arithmetic/member access) fails loudly via the v0.7.0 strictness. Breaking: `null` reserved word + `JSON_PARSE` stops normalizing `null`→`{}`. |

## Landed — spec v0.7.0 breaking batch (2026-07-02)

The five breaking items shipped together in **spec v0.7.0** with a single migration note (LANGUAGE.md §Changelog), implemented in propertee2-java 0.3.0 (reference) and propertee-js:

| # | Title | Resolution |
|---|---|---|
| [#1](https://github.com/flatide/ProperTee/issues/1) | Non-boolean conditions were silently falsy | Now a runtime error (`Condition requires a boolean value`) |
| [#2](https://github.com/flatide/ProperTee/issues/2) | `and`/`or` always evaluated both sides | Now short-circuit left to right |
| [#5](https://github.com/flatide/ProperTee/issues/5) | `RANDOM(max)` exclusive vs `RANDOM(min, max)` inclusive | Single-argument form removed (loud failure) |
| [#6](https://github.com/flatide/ProperTee/issues/6) | `SLICE` vs `SUBSTRING` range conventions | `SLICE(arr, start, count)` — count-based, unified with SUBSTRING/READ_LINES. (Implementation finding: the old 3rd arg was in practice a 1-based *inclusive* end; the old spec text "end is exclusive" described the 0-based internal bound.) |
| [#7](https://github.com/flatide/ProperTee/issues/7) | `LEN` silently returned 0 for non-collections | Now a runtime error |

## Landed — host API (no spec version): static validation pass (2026-07-05)

| # | Title | Resolution |
|---|---|---|
| [#9](https://github.com/flatide/ProperTee/issues/9) | Host restrictions are runtime-only — opt-in parse-time validation pass | Opt-in host API in all three runtimes, per the issue's proposal: `Engine.validate(source)` (reference 0.9.0), `interpreter.validate(tree)` (propertee-java 1.5.0, under the maintenance line's security exception), `visitor.validate(tree)` (propertee-js). Scans the whole tree — dead branches included — and returns `line L:C: 'X' is not available in this environment` entries; runtime checks stay as the backstop; default behavior unchanged. No spec version bump (like #8) — LANGUAGE.md §Host Environment Restrictions documents the two enforcement points. Unit-tested per runtime (no conformance fixtures: it's a host API call, not script execution). |

## Open issues

None. If a future breaking item appears, batch it the same way: one spec version, one migration note, loud failures preferred over silent behavior shifts.

## Landed — host side (TeeBox 1.9.0, no spec version): unconditional Result envelope (2026-07-05)

| Item | Resolution |
|---|---|
| Unconditional Result envelope on the run-result API (run = "thread #0") — [design-draft-result-handling.md](design-draft-result-handling.md) §5 | TeeBox 1.9.0: `GET /api/client/runs/{id}/result` gains an additive `result` field per the §5 table (`done`/`error`/`running` + `SERVER_RESTARTED`→error). No shape inspection — script-returned Results nest inside `value` (double-wrapping legitimate); value-less runs yield `{}`. Client `TeeBoxClient.getRunEnvelope(runId)` (Java 7 preserved). Admin `RunInfo` and webhook payload deliberately unenveloped. With this, all tracks of the draft are closed (language: spec v0.10.0; host: TeeBox 1.9.0; the §6.2 escalation block, briefly parked, was **dropped** by user decision on 2026-07-05 — no revisit trigger; UNWRAP remains the answer). |

## Drafts — analysis done, deliberately not filed as issues

- **[design-draft-v1.0-gate.md](design-draft-v1.0-gate.md)** — the v1.0-readiness gate (2026-07-06,
  tracked locally only by user decision — no GitHub issues). Items 1–3 (integer envelope,
  blocked-spawn worker containment, interpreter-dispatched registration names) shipped as
  **spec v0.13.0**; item 4 (double display envelope: reference plain-decimal vs v1 scientific
  ≥1e7 vs js exponential ≥1e21, reachable only via data) is **open — decide before the 1.0
  stamp**; the stamp itself additionally waits for TeeBox production burn-in. v1.0.0 = content
  freeze of the last v0.13.x, no new features.

## What an accepted change touches

Any accepted semantic/grammar change propagates to:

- this repo: `LANGUAGE.md` (canonical) + `grammar/LANGUAGE.md` (byte copy) + `LANGUAGE.ko.md` (manual translation), `grammar/ProperTee.g4` for grammar changes, `editors/vscode` + `editors/vim` for keyword changes
- [propertee2-java](https://github.com/flatide/propertee2-java) (reference implementation) — engine + conformance fixtures (new fixtures numbered 87+; existing `.expected` files change only with a spec version bump)
- [propertee-js](https://github.com/flatide/propertee-js) (playground) — interpreter + its fixture copy + playground examples
- [propertee2-rust](https://github.com/flatide/propertee2-rust) — a port of propertee2-java that follows its releases: engine + the same fixtures + its playground's function reference
- [propertee-java](https://github.com/flatide/propertee-java) (legacy, Java 7/8) — language semantics only (policy revised 2026-07: spec syncs allowed; stepper/host API untouched)

The implementations keep no copy of `LANGUAGE.md` (decided 2026-11-30): their READMEs link to this
repository's, and each states the spec version it implements.
