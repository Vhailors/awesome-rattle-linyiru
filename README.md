# Awesome Rattle [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated resources for Rattle, Anthropic's Rust-like, dependently typed language for programs verified down to their x86 bytes, and for AnTT, the proof assistant its contracts and proofs are written in.

Rattle was published on 17 December 2026 as an Apache-2.0 research preview. Functions carry `requires` and `ensures` contracts written in AnTT, the contracts become proof obligations over the compiler's MIR, and verified backends prove that the x86-64 Linux executable keeps the program's meaning.

This list is unofficial and not affiliated with Anthropic. Upstream describes Rattle as not maintained, not accepting contributions and not security audited, with known holes in both Rattle and AnTT, so nothing here is fit for production.

Every link was opened before it was listed, last on 2026-12-19. A project's status ("proved", "builds without proofs", "not yet built by Rattle") is what its own README says. None of those claims were reproduced for this list.

## Contents

- [Official](#official)
  - [Start here](#start-here)
  - [Language and compiler](#language-and-compiler)
  - [AnTT](#antt)
  - [The x86 model](#the-x86-model)
  - [Demos](#demos)
- [Learning](#learning)
- [Articles and discussion](#articles-and-discussion)
- [Tooling](#tooling)
  - [Editors](#editors)
  - [Build and install](#build-and-install)
  - [Review and auditing](#review-and-auditing)
  - [AI agents](#ai-agents)
- [Ports and backends](#ports-and-backends)
- [Libraries](#libraries)
  - [Async and web](#async-and-web)
  - [Serialization and formats](#serialization-and-formats)
  - [Text, cryptography and randomness](#text-cryptography-and-randomness)
  - [Algorithms and data](#algorithms-and-data)
- [Programs](#programs)
  - [Servers and databases](#servers-and-databases)
  - [Virtual machines and compilers](#virtual-machines-and-compilers)
  - [Graphics and games](#graphics-and-games)
  - [Applications and experiments](#applications-and-experiments)
  - [Rust-dialect ports awaiting a Rattle build](#rust-dialect-ports-awaiting-a-rattle-build)
- [AnTT projects](#antt-projects)
- [Benchmarks](#benchmarks)
- [Background](#background)
- [Related lists](#related-lists)

## Official

Everything official lives in one repository. There is no website, package registry or binary release.

### Start here

- [anthropics/rattle](https://github.com/anthropics/rattle) - The repository: the language, the AnTT proof assistant, the x86 model and two agent skills.
- [A guide to Rattle](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) - Setting up a crate, starting without proofs, contracts, proofs, how the language differs from Rust, and what is missing.
- [Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) - What a verified build lets you trust without reading its proofs, and what stays trusted.
- [Threat model details](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL_DETAILS.md) - The long form: Rattle defends against a wrong proof, not a wrong specification, a bug in its trusted parts, or an attacker on the build machine.
- [Building from source](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source) - The bootstrap commands, next to sections on limitations and building without proofs.
- [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md) - How to write AnTT proofs by leaving holes and reading goals. Written for an agent, usable by a person.
- [Security considerations](https://github.com/anthropics/rattle#security-considerations) - Upstream's own list of reasons not to rely on Rattle yet.
- [Open questions](https://github.com/anthropics/rattle#open-questions) - Effects, contract legibility, FFI, kernel development, more targets and package management, as the authors see them.

### Language and compiler

- [Rattle reference](https://github.com/anthropics/rattle/blob/main/rattle/docs/REFERENCE.md) - The language's rules in full.
- [A proof by hand](https://github.com/anthropics/rattle/blob/main/rattle/docs/BY_HAND.md) - Proving code that follows raw pointers, in separation logic, by stepping through a function's MIR.
- [Contracts in macros](https://github.com/anthropics/rattle/blob/main/rattle/docs/MACROS.md) - How macro rules may write clauses, ghost members and marks such as `#[total]`. Marked provisional.
- [The Rust dialect](https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md) - What `#![dialect(Rust)]` changes, such as panicking overflow and truncating casts, so that ordinary Rust sources are accepted.
- [The programs](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/README.md) - Upstream's small verified test programs, most with variants that must fail to prove.
- [Rattle's logic](https://github.com/anthropics/rattle/blob/main/rattle/logic/README.md) - The program logic, with each library's modules listed in reading order.
- [What the compiler proves](https://github.com/anthropics/rattle/blob/main/rattle/compiler/backend/refinement/README.md) - `IsCompiledFrom`, the theorem that carries contracts from MIR down to a process on the x86-64 and Linux model.
- [The backend](https://github.com/anthropics/rattle/blob/main/rattle/compiler/backend/README.md) - How MIR becomes an executable, and how a preset chooses passes and a code generator.
- [The borrow checker](https://github.com/anthropics/rattle/blob/main/rattle/compiler/borrowck/README.md) - Checks moves, mutability, loans and lifetimes. Not trusted: a mistake costs a good program or a missing proof, never a false theorem.
- [An interpreter for MIR](https://github.com/anthropics/rattle/blob/main/rattle/compiler/interpreter/README.md) - Runs a MIR program once under a seed, to test lowering and to find undefined behavior in programs that are not proved yet.
- [Bootstrapping](https://github.com/anthropics/rattle/blob/main/rattle/bootstrap/README.md) - How AnTT compiles the Rattle compiler first, so no prebuilt Rattle binary is needed.
- [Rechecking a verdict](https://github.com/anthropics/rattle/blob/main/rattle/bootstrap/recheck/README.md) - Checking a proof again with AnTT alone, for when you do not trust the compiler that made it.
- [The front end's reference](https://github.com/anthropics/rattle/blob/main/rattle/reference/README.md) - A second front end from source to MIR, written in AnTT to be read. It does not define the language.
- [core](https://github.com/anthropics/rattle/blob/main/rattle/library/core/README.md) - The library every crate gets: what the language needs and whatever needs no heap.
- [std](https://github.com/anthropics/rattle/blob/main/rattle/library/std/README.md) - The library for programs with an operating system: `Arc`, `String`, formatting, `fs`, `io`, `thread` and `sync`.
- [Format](https://github.com/anthropics/rattle/blob/main/rattle/tools/format/README.md) - The source formatter.
- [The tracer](https://github.com/anthropics/rattle/blob/main/rattle/tools/tracer/README.md) - Shows what each thread of a program did and waited for, by adding probes to a copy of the executable. No theorem covers the copy.

### AnTT

- [AnTT](https://github.com/anthropics/rattle/blob/main/antt/README.md) - The proof assistant: predicative Cartesian cubical type theory, tactics as terms with no mutable goal state, a small kernel, and its trusted base.
- [AnTT: the overview](https://github.com/anthropics/rattle/blob/main/antt/docs/overview.md) - The long form of the README, including what a verdict rests on.
- [Documentation index](https://github.com/anthropics/rattle/blob/main/antt/docs/README.md) - One topic per file, with a pointer to each.
- [Primer: the language](https://github.com/anthropics/rattle/blob/main/antt/docs/primer-language.md) - The fine print of the primer's language section, with snippets that AnTT's tests check.
- [Primer: the tactics](https://github.com/anthropics/rattle/blob/main/antt/docs/primer-tactics.md) - `rw`, `simp`, `omega`, `grind` and the rest, each of which is a term rather than a step in a proof script.
- [Primer: goals and errors](https://github.com/anthropics/rattle/blob/main/antt/docs/primer-goals.md) - The edit-check loop, reading goals and printed terms, and finding things.
- [Primer: cubes](https://github.com/anthropics/rattle/blob/main/antt/docs/primer-cubes.md) - Cubical notation for squares, dependent paths and higher inductive types.
- [Primer: pitfalls](https://github.com/anthropics/rattle/blob/main/antt/docs/primer-pitfalls.md) - Common mistakes, with measurements.
- [Surface syntax](https://github.com/anthropics/rattle/blob/main/antt/docs/surface-syntax.md) - The reference for the language the elaborator reads.
- [The theory of AnTT](https://github.com/anthropics/rattle/blob/main/antt/docs/kernel/theory.md) - What the type theory is and where it departs from Jonathan Sterling's thesis.
- [What "accepted" says](https://github.com/anthropics/rattle/blob/main/antt/docs/what-accepted-says.md) - What a successful check takes on trust, and what the cache adds to that.
- [The record of attack](https://github.com/anthropics/rattle/blob/main/antt/docs/soundness-record.md) - Soundness faults found in AnTT, mostly by AI agents attacking the code, beside the public record of other proof assistants.
- [antt-core](https://github.com/anthropics/rattle/blob/main/antt/docs/core-checker.md) - A checker with no elaborator: a second kernel rechecks finished items and prints what a theorem states and rests on.
- [When a check is slow](https://github.com/anthropics/rattle/blob/main/antt/docs/slow-checks.md) - What to do when a check comes back slow or stops at a limit.
- [The codes of AnTT's findings](https://github.com/anthropics/rattle/blob/main/antt/docs/elaborator/codes/README.md) - The generated index of error codes, one page per code.
- [Export format](https://github.com/anthropics/rattle/blob/main/antt/docs/export-format.md) - Stored items as bytes, for checkers written outside AnTT.
- [Mathlib and the Generalized Riemann Hypothesis in AnTT](https://github.com/anthropics/rattle/blob/main/antt/mathlib/README.md) - Two large translations from Lean. Upstream notes that the GRH proof has not been peer reviewed.
- [What the Mathlib translation rests on](https://github.com/anthropics/rattle/blob/main/antt/mathlib/TRUST.md) - The trusted base of the translated library and where it differs from Lean.
- [agda2antt](https://github.com/anthropics/rattle/blob/main/antt/tools/agda2antt/README.md) - Translates an Agda library to AnTT from Agda's elaborated internal syntax. Built for the cubical Agda library.

### The x86 model

- [x86-model](https://github.com/anthropics/rattle/blob/main/x86-model/README.md) - A formal model of x86 processors in Lean and AnTT, with a user-process model, a runner, examples and a small verified compiler.
- [An x86 machine model](https://github.com/anthropics/rattle/blob/main/x86-model/x86/README.md) - The small-step semantics for machines with any number of processors. Lean is the source of truth.
- [What the model claims](https://github.com/anthropics/rattle/blob/main/x86-model/x86/docs/CLAIM.md) - The claim relating the model to real chips, and its numbered assumptions.
- [What the model covers](https://github.com/anthropics/rattle/blob/main/x86-model/x86/docs/COVERAGE.md) - What is modelled, what is stuck, and where the model allows more or less than a manual.
- [Limits of the theorems](https://github.com/anthropics/rattle/blob/main/x86-model/x86/docs/THEOREMS.md) - What the theorems about the model do not say.
- [Errata that are left out](https://github.com/anthropics/rattle/blob/main/x86-model/x86/docs/ERRATA.md) - Published processor bugs the model does not include.
- [User programs on the x86 model](https://github.com/anthropics/rattle/blob/main/x86-model/x86-user/README.md) - The semantics of a process under Linux 6.18, which Rattle's proofs end at.
- [What a system must match](https://github.com/anthropics/rattle/blob/main/x86-model/x86-user/docs/CLAIM.md) - The Linux-side claim. It is tested, not proved, and one-sided.
- [Running binaries on the model](https://github.com/anthropics/rattle/blob/main/x86-model/x86-run/README.md) - `x86-run` runs a Linux executable as a process of the model, with the host as the outside world.

### Demos

- [A verified compiler in Rattle](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md) - Compiles a small expression language to x86 Linux executables, proved against the x86 model.
- [A verified zlib](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md) - A compressor and decompressor for RFC 1950 and 1951, proved against a small specification down to the executable.
- [A verified ray tracer](https://github.com/anthropics/rattle/blob/main/rattle/examples/ray_tracer/README.md) - Proved against a specification of the rendering equation over the real numbers, down to floating point.
- [Correctly rounded f32 functions](https://github.com/anthropics/rattle/blob/main/rattle/examples/rounding/README.md) - Seventeen functions proved to return the nearest `f32` for every argument.
- [Parallel work on chunks](https://github.com/anthropics/rattle/blob/main/rattle/examples/chunks/README.md) - Runs a closure on each chunk of a slice on its own thread and ensures its postcondition for every chunk.
- [Software running on the x86 model](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md) - Linux booting, and GCC, Python, Java, nginx, Lean and Doom running, each with one `run.sh`.
- [A verified compiler in Lean](https://github.com/anthropics/rattle/blob/main/x86-model/x86-demo/README.md) - The Lean counterpart of the Rattle compiler demo, with its theorem `CompilerCorrect`.

## Learning

- [Rattlings](https://github.com/fkodom/rattlings) - Small exercises for reading, writing and proving Rattle, meant to be worked alongside the official guide. Every solution is proved by Rattle.
- [Rattle by Example](https://rattlebyexample.com/) - Each of 78 illustrated lessons pairs a small code change with its recorded outcome, from a failed proof to a successful run ([source](https://github.com/drpaneas/rattlebyexample)).
- [rattle-by-example](https://mikamika06.github.io/rattle-by-example/) - A map of the release, Rattle for Rust programmers, and nineteen of upstream's test programs explained one per page ([source](https://github.com/mikamika06/rattle-by-example)).
- [Proofs All the Way Down](https://jsl.github.io/rattle-book/) - A fifteen-chapter book on the ideas inside the compiler, with a box per chapter saying what is proved, tested, trusted or only argued ([source](https://github.com/jsl/rattle-book)).
- [Rattle: A Beginner's Book of Proofs](https://github.com/lordxmen2k/Rattle-Book) - Thirty chapters with exercises, from a first program to a verified build. Its listings are slices of upstream at a pinned commit.
- [How to build a cubical proof checker](https://agent-wrap.github.io/anttts/) - An eighteen-chapter interactive book for TypeScript programmers who have never used a proof assistant. The checker it builds is listed under AnTT projects.
- [rattle-lang.org](https://rattle-lang.org/) - A community field guide with a repository tour and walkthroughs of upstream `.rt` and `.antt` files ([source](https://github.com/rattle-community/rattle-lang.org)).
- [rattle-cheatsheet](https://github.com/Ezra-Zhao/rattle-cheatsheet) - A one-page cheat sheet in Simplified Chinese covering contracts, AnTT, the x86 model and the project's stated limits.
- [Rattle guide, A to Z](https://beig-rules.github.io/awesome-rattle/) - Twelve chapters in English on the language, contracts and proofs, AnTT, trust gaps, use cases and project ideas, with a Persian summary and glossary ([source](https://github.com/Beig-Rules/awesome-rattle)).
- [rattle-examples-fa](https://github.com/Beig-Rules/rattle-examples-fa) - Seven small contract-first examples with Persian and English explanations, such as binary search and Jalali calendar rules. Compiled and proved with an unofficial prebuilt toolchain, with a log of how its checksums were checked.
- [Understanding Rattle](https://devanshupardeshi.github.io/understanding-rattle/) - The build-rattle skill and 11 chapters guide AI agents through building complete Rattle applications, from requirements to implementation, AnTT contracts and tests ([source](https://github.com/Devanshupardeshi/understanding-rattle)).

## Articles and discussion

- [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) - The parser is proved against its grammar, and the grammar rejects three kinds of programs it was probably meant to accept ([Hacker News](https://news.ycombinator.com/item?id=50958822)).
- [Anthropic Rattle: Don't Read the Code, Prove It](https://vanja.io/anthropic-rattle/) - What Rattle proves and what it leaves trusted, with an experiment in which three Claude models write proofs against seven specs.
- [Anthropic's Rattle Language](https://news.ycombinator.com/item?id=50953345) - The main Hacker News thread.
- [Questions answered by the authors](https://news.ycombinator.com/item?id=50954454) - The subthread in which the three people who created Rattle introduce themselves and take questions.
- [Problems around reviewing specs](https://github.com/anthropics/rattle/issues/24) - An upstream issue on what a person should read when reviewing a Rattle change. Several auditing tools below grew out of it.

## Tooling

### Editors

- [AnTT for tree-sitter](https://github.com/anthropics/rattle/blob/main/antt/editors/tree-sitter/README.md) - Official grammar for `.antt` files, which also reads a single term as found in a Rattle clause.
- [AnTT TextMate grammar](https://github.com/anthropics/rattle/blob/main/antt/editors/antt.tmLanguage.json) - Official highlighting for `.antt` files.
- [Editor tooling and formatter](https://github.com/anthropics/rattle/blob/main/antt/docs/tooling.md) - Design notes for `antt lsp`, the official language server for AnTT, and for the formatter.
- [rattlekit](https://github.com/ohernandezdev/rattlekit) - A language server for `.rt` files that shows open proof goals as diagnostics, a tree-sitter grammar, a TextMate grammar and a linter, with setups for six editors.
- [rattle-editors](https://github.com/christopherkarani/rattle-editors) - A tree-sitter grammar for `.rt`, a VS Code extension that also drives `antt lsp`, and Neovim and Helix setups.
- [tree-sitter-rattle](https://github.com/dabeeruhlaq12-cell/tree-sitter-rattle) - A tree-sitter grammar with a VS Code extension and a browser playground, with a script that reproduces its parse results against upstream.
- [antt-vscode](https://github.com/zwade/antt-vscode) - A thin VS Code client for `antt lsp`: diagnostics, hover types, go to definition and formatting.
- [tree-sitter-antt](https://github.com/edom-editor/tree-sitter-antt) - Upstream's AnTT grammar repackaged with its generated parser and a Rust binding.
- [rattle-validator-vscode](https://github.com/nmdavi/rattle-validator-vscode) - Runs the Rattle CLI on open, save or while typing, and shows its errors in the Problems panel.

### Build and install

Upstream ships no binaries, and estimates four to six hours for a bootstrap on 12 cores with 32 GiB of memory. The compiler is part of what you trust, and upstream warns that a check does not defend against hostile build files or forged caches. For that reason this list links build recipes and leaves out repositories that only distribute prebuilt toolchains.

- [rattle-workshop](https://github.com/pete-builds/rattle-workshop) - A container recipe for building the compiler once and then writing programs, with the memory and disk it actually used.
- [rattle-toolchain](https://github.com/ngomes82/rattle-toolchain) - A Docker build recipe for Rattle and AnTT on Ubuntu 24.04. The recipe is published and the image release is still pending.
- [rattle-doctor](https://github.com/Zdgsd/rattle-doctor) - One bash script that checks whether a machine can run the bootstrap, aimed at the traps of WSL2. It only inspects.
- [rules_rattle](https://github.com/TraceMachina/rules_rattle) - Bazel 9 rules that expose upstream's crate, proof, test and FFI rules and add rules for interface builds, MIR collection and output tests.
- [hiss](https://github.com/mikamika06/hiss) - A cargo-like build tool with `build`, `run`, `prove` and `test` that runs the compiler's own steps without Bazel.
- [rattle-pm](https://github.com/Zdgsd/rattle-pm) - A prototype package manager in which a package is a tagged Git repository and the lockfile pins revision and content hash.
- [maraca](https://maraca.dev/) - Unofficial package manager, build driver, and source registry for Rattle crates, programs, and AnTT libraries, with `Seed.toml` manifests, `Seed.lock` pinning, and a native build, prove, and test runner that works against any local Rattle checkout without Bazel ([source](https://github.com/apenugon/maraca)).

### Review and auditing

A proof shows that code meets its contract, not that the contract asks for the right thing. These tools help with what is left to read.

- [rattle-audit](https://github.com/dhruvildarji/rattle-audit) - Lists the contracts and definitions a person still has to review, flags contracts that may say less than they seem to, and includes a mutation tester.
- [rattle-contract-review](https://github.com/TheTradoor/rattle-contract-review) - Shows which contract clauses changed between commits, following Git symlinks. The scanner is itself written in Rattle.
- [codeql-rattle](https://github.com/flisk-sh/codeql-rattle) - Lexer-based checks of `.rt` and Bazel files that report to GitHub code scanning through SARIF. It does not use CodeQL.
- [rattle-specgap](https://github.com/Mukkandi-Sridhar/rattle-specgap) - Differential fuzzing of AnTT's fast kernel against its proved kernel, and fuzzing of the grammar specification for gaps between text and intent.
- [Guarantee Lab](https://github.com/trapperl/guarantee-lab) - A research prototype that checks a small Rattle function and its contract against an independent policy over every input, using its own interpreter for a limited fragment.
- [rattle-anything](https://github.com/fatihuzuntas/rattle-anything) - A Rust CLI for porting one pure function: it records the original, replays recorded and held-out inputs against the port, mines candidate contracts and hands the accepted ones to Rattle to prove. Its gate is tested against fifteen deliberately cheating ports on a fake toolchain, and it has not yet been run against a real Rattle build. Limited to functions over unsigned integers and booleans.

### AI agents

- [Official agent skills](https://github.com/anthropics/rattle/tree/main/skills) - Two skills in the Agent Skills format, one for writing and proving Rattle and one for AnTT.
- [AGENTS.md](https://github.com/anthropics/rattle/blob/main/AGENTS.md) - Upstream's note to agents: Rattle and AnTT are not Rust, Lean or Agda, so read the matching skill first.
- [rattle-skill](https://github.com/gizmax/rattle-skill) - A Rattle and AnTT skill packaged for Codex, Claude Code and Claude.ai, with reference guides and a project generator.
- [proofloop](https://github.com/vpetreski/proofloop) - A harness in which a person reviews a short spec, Claude writes the implementation and proof, and AnTT decides. Publishes per-model results.
- [Sistrum](https://github.com/relationalproof/sistrum) - A referee for agents that port libraries to Rattle. It lists the original's public functions, rebuilds each step clean with the proofs, and never lowers a rung that was reached. A first version, tried on one Rust crate and one C library, with no finished evaluation.
- [StellarFirm Rattle Lab](https://github.com/astrocodelp/stellarfirm-rattle-lab) - An MCP server for `antt check`, `info`, `type`, `nf` and `fmt`, and a GitHub Action that checks AnTT projects in CI.

## Ports and backends

- [punnerud/rattle](https://github.com/punnerud/rattle) - A fork that ports Rattle to Apple Silicon with a new arm64 backend. Small programs run natively, proofs are skipped for now, and the whole compiler does not build yet.
- [xymoxy/rattle](https://github.com/xymoxy/rattle) - A fork with an ARM64 Mach-O backend that reports a self-hosting build on Apple Silicon, in which two successive compiler stages come out bit-for-bit identical. Its README notes that this backend is not verified against any ARM64 or Darwin model.
- [rattle-wasm](https://github.com/mikamika06/rattle-wasm) - A WebAssembly backend built by Rattle's own compiler, tested by comparing program output with upstream's interpreter.
- [rattle-lean](https://github.com/duckki/rattle-lean) - A Lean port of Rattle's MIR syntax and semantics from AnTT, with a file reader and an interpreter.
- [Rattle ALU](https://github.com/innovisora-ai/rattle-alu) - Translates scalar MIR from the reference front end into Google XLS IR and emits Verilog, with equivalence checks and LUT counts for an 8-bit ALU.
- [elf-in-browser](https://github.com/mikamika06/elf-in-browser) - Runs an unmodified static x86-64 Linux executable in a browser tab inside an emulator compiled to WebAssembly, so the bytes Rattle's theorems are about stay the same.
- [OpenRattle](https://github.com/Tom-R-Main/OpenRattle) - A community fork of the whole release, started because upstream is not accepting contributions.

## Libraries

### Async and web

Reusable runtimes and frameworks. Complete servers are listed under Programs, in Servers and databases.

- [Rokio](https://github.com/KiwiPopLLC/rokio) - A single-threaded async runtime with scoped task groups. Experimental, and built without proofs.
- [coil](https://github.com/chalfel/coil) - A thread-per-core async runtime with timers, channels and TCP. Builds with every proof checked, so it is proved memory safe, and has no functional contracts yet.
- [ratio](https://github.com/xuckless/ratio) - An async I/O runtime with stackless tasks on work-stealing workers, over a C driver for io_uring, kqueue and IOCP, with TCP, UDP and Unix sockets. Every module builds with proofs checked: the task and op lifecycles are proved, while parts of the scheduler are not yet proved free of panics. The Rattle side runs on x86-64 Linux only.
- [rattle-async](https://github.com/danieljohnmorris/rattle-async) - An async runtime for Linux and macOS with six modes, from current-thread to thread-per-core and io_uring, and a simulator with a virtual clock. The small functions behind its state machines, timers and queues carry contracts, and the drivers for the operating system are built without proofs.
- [Raxum](https://github.com/KiwiPopLLC/raxum) - An experimental HTTP router that runs on Rokio.
- [Fang](https://github.com/grandimam/fang) - A Flask-like web framework built on a request parser that is proved safe.
- [RattleWire](https://github.com/relationalproof/RattleWire) - An HTTP/1.1 and WebSocket library in three crates: a protocol core for applications that own their event loop, an epoll runtime and a handler API. Contracts cover WebSocket decoding, encoding and fragment assembly. HTTP verification is partial, and builds joined with the experimental io_uring host have no end-to-end verdict.
- [Akashi](https://github.com/relationalproof/akashi) - An experimental HTTP framework with a Hono-inspired API, middleware and an epoll runtime. Proofs cover the radix router against a linear-scan specification and the HTTP parser against a byte-level one. The rest relies on tests.

### Serialization and formats

- [Ravel](https://github.com/KiwiPopLLC/ravel) - Format-independent serialization with derive macros, after Serde's data model. [Ravel JSON](https://github.com/KiwiPopLLC/ravel-json) is its JSON adapter.
- [Rason](https://github.com/relationalproof/rason) - An experimental JSON parser and serializer with borrowed strings and typed derives. AnTT proofs cover selected operations such as number recognition and SIMD string scanning, and it is tested against JSONTestSuite.
- [rattle-json](https://github.com/Zdgsd/rattle-json) - JSON parsing and emitting as a dialect port: proved safe, not proved correct.
- [parquet-rt](https://github.com/relationalproof/parquet-rt) - An experimental in-memory Parquet reader and writer for flat tables of required `INT64` columns, uncompressed. Contracts cover page sizes and bounds checks, the rest is tested against arrow-rs with no end-to-end proof. README mostly in Traditional Chinese.
- [rattle-png](https://github.com/image-rt/rattle-png) - An experimental standalone PNG codec in Rattle and AnTT.
- [coilson](https://github.com/iluebbe/coilson) - JSON per RFC 8259, with proved contracts that say which texts are read and as what tree, and that writing reads back. `get` and the number conversions have no contract yet.
- [coilcsv](https://github.com/iluebbe/coilcsv) - CSV per RFC 4180, proved to read exactly the texts its specification calls CSV and to read back what it writes.
- [coilback](https://github.com/iluebbe/coilback) - Hex and Base64 per RFC 4648, with a proved round trip and a strict Base64 decoder that takes only what the encoder writes.
- [coiltile](https://github.com/iluebbe/coiltile) - A QR code encoder proved to draw the standard's picture in the smallest version that fits, from which a specified reader gets the text back. It promises nothing about what a camera sees.

### Text, cryptography and randomness

- [rattle-hangul](https://github.com/kmsk99/rattle-hangul) - A port of the es-hangul Korean text library in which every function is proved to match its specification and to terminate without panics.
- [sidewinder](https://github.com/oddurs/sidewinder) - ChaCha20 in scalar, SIMD and AVX2 tiers, each proved equivalent to one RFC 8439 specification.
- [rattle-rng](https://github.com/ngomes82/rattle-rng) - Seeded SplitMix32 and SplitMix64 generators with constant-time random access, for deterministic simulation across workers.
- [coilregex](https://github.com/iluebbe/coilregex) - Regular expressions with a search that never backtracks, proved to find the first match and its longest end.
- [rattle-tls](https://github.com/danieljohnmorris/rattle-tls) - TLS 1.3 on rattle-async, with its own SHA-256, HKDF, X25519, Ed25519, AES-GCM and ChaCha20-Poly1305, tested against known answers and against OpenSSL. The handshake's state machine and the record limits carry contracts, and the cryptography and I/O are built without proofs.

### Algorithms and data

- [coildiff](https://github.com/iluebbe/coildiff) - Myers' diff of two lists, proved to turn one into the other and that no edit script is shorter.
- [coilroute](https://github.com/iluebbe/coilroute) - Dijkstra's shortest paths, proved to return a route that exists and that none is cheaper. The running time is not proved.
- [coilmend](https://github.com/iluebbe/coilmend) - Reed-Solomon codes over bytes, as QR codes use them, with proved contracts for parity and for mending errors and gaps up to the code's limit.
- [coildate](https://github.com/iluebbe/coildate) - Gregorian calendar dates with proved day numbering, weekdays and ISO 8601 reading and writing.
- [Diamondback](https://machatter1.github.io/rattle-queue/) ([source](https://github.com/MacHatter1/rattle-queue)) - In-memory job queue with proved per-job contracts for leases and completion. The browser replays a JavaScript model against recorded native results.

## Programs

According to their READMEs, the projects in the first four groups build with Rattle's compiler. How much of each is proved varies, and each description says what is known.

### Servers and databases

- [ratdis](https://github.com/mikolalysenko/ratdis) - A minimal Redis-compatible string cache over RESP2 and RESP3, with a proof ledger and release criteria. Work in progress.
- [ratgnix](https://github.com/mikolalysenko/ratgnix) - A research experiment toward an nginx-like reverse proxy whose `main` is proved never to panic, with a written proof plan.
- [RattleKV](https://github.com/relationalproof/RattleKV) - An experimental in-memory key-value server that speaks a subset of Redis's RESP2, with AnTT proofs of its storage operations and byte-for-byte comparisons against Redis 7.2.4.
- [QEDB](https://github.com/relationalproof/qedb) - An alpha SQL database with a B+ tree, snapshot isolation and a write-ahead log, with machine-checked contracts for selected parts of the engine. Supports one table with two integer columns so far.
- [RattleSQL](https://rattlesql.dev/) - A SQLite-compatible database being built from scratch in Rattle. The current engine is read-only, with a machine-checked proof of its variable-length integer decoder ([source](https://github.com/RattleSQL/RattleSQL)).

### Virtual machines and compilers

- [rattlesnake](https://github.com/BastianMIllan/rattlesnake) - A Solana sBPF virtual machine whose interpreter carries a theorem that it stops where a formal sBPF specification says, in the same state. The specification is tested against Agave.
- [otp-rattle](https://github.com/jaher/otp-rattle) - A BEAM virtual machine that loads `erlc`-compiled bytecode, with invariants proved in AnTT. Its scope note separates what is proved from what is only compiled and run.
- [rattle-automata](https://github.com/aarondcarr/rattle-automata) - A cellular automaton proved to follow its rule, and a toy language with a compiler to a stack machine proved to preserve meaning.

### Graphics and games

- [andrewframes](https://github.com/Bndrwe/andrewframes) - Motion graphics from a text file: a rasterizer, TrueType parser and sound synthesizer in one Rattle program.
- [RattleSnake](https://github.com/SamG-Coder/RattleSnake) - A modular desktop game engine targeting Windows x64 and, experimentally, Linux, with [two playable demos](https://github.com/SamG-Coder/RattleSnake-Demos).
- [FangEngine](https://github.com/Amir-BK/FangEngine) - A minimal software 3D engine with an asteroids game, compiled by Rattle without proofs.
- [Lanternwold](https://github.com/mikamika06/lanternwold) - A 3D voxel sandbox in the Rust dialect whose proved build passes. The verdict covers freedom from undefined behaviour, not game logic.
- [rattledex](https://github.com/Decryptu/rattledex) - A terminal Pokémon sprite viewer ported from Zig and Go versions to compare the languages, built as a proved program.
- [Rattle to WebAssembly](https://github.com/justbecauselabs/rattle-wasm) - Eight modules of upstream's ray tracer translated through Rust to WebAssembly, with browser demos and a benchmark.

### Applications and experiments

- [Abacus and Slate](https://github.com/IndyWH/abacus-and-slate) - A calculator and a plain-text word processor whose engine and document core are proved in Rattle. The windows are Rust, tested and not proved.
- [rattle-tckn-iban](https://github.com/berkayvuran/rattle-tckn-iban) - Validators for Turkish national ID numbers and IBANs, proved to return what the published rules say. Includes a log of building the compiler on free GitHub runners.
- [gjc-rattle](https://github.com/yazzang-homelab/gjc-rattle) - Eight `#[total]` AVX2 byte-scanning functions from a coding agent's hot path, benchmarked against its TypeScript and Rust versions.
- [Certus](https://github.com/relationalproof/certus) - A research prototype of a browser runtime for AI agents, with a CLI and an MCP server. Proofs cover the action engine's snapshot, node-identity and click-budget checks and the network policy's decisions, not DNS, TLS, JavaScript or what a click does.

### Rust-dialect ports awaiting a Rattle build

These are written to the rules of Rattle's Rust dialect and build with `rustc`. Their READMEs say they have not yet been compiled or proved by Rattle.

- [rjq](https://github.com/AnshulDesai/rjq) - A jq 1.8 replacement that passes jq's own test suite.
- [Ri](https://github.com/dpraj007/ri-harness) - A rewrite of the Pi coding-agent harness that matches recordings of the original on nine scenarios.
- [Rattly](https://github.com/boracomet/rattly) - A Gin-style web framework with routing, middleware, JSON, templates and sessions on `std` alone.
- [php-parser-in-rattle](https://github.com/TomasVotruba/php-parser-in-rattle) - A port of a small part of php-parser-in-rust that dumps the same AST.

## AnTT projects

Work that uses the proof assistant on its own, with no Rattle code.

- [anttts](https://github.com/agent-wrap/anttts) - An independent AnTT proof checker in under 5,000 lines of dependency-free TypeScript, which reports AnTT's verdict on all of AnTT's fixtures.
- [percolator-antt](https://github.com/aeyakovenko/percolator-antt) - An experimental port of a Lean development for a perpetuals protocol: executable models and proofs, all in AnTT.
- [svm-antt](https://github.com/aeyakovenko/svm-antt) - An experimental model of the Solana runtime pieces that on-chain programs are verified against, with the generic lemmas that program proofs reuse.
- [btc-pq-antt](https://github.com/quantumkets385/btc-pq-antt) - A small educational experiment that models keyed and unkeyed multi-key state stores from BIP-363.

## Benchmarks

- [zlib benchmark](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/benchmark/README.md) - Upstream's script behind its zlib numbers, which downloads the other codecs, times each one and records the machine's state.
- [Rattle vs Rust](https://github.com/iiviie/rattle-vs-rust) - Run time, build time and memory against Rust 1.99 on the same source files. Measures builds that skip the proofs.
- [rattle-bench](https://github.com/CS21B043/rattle-bench) - Classic kernels against C, Rust, Java and Python, with every number from one repeatable GitHub Actions run.

## Background

- [Acknowledgments](https://github.com/anthropics/rattle#acknowledgments) - The work Rattle builds on, by area: Rust, RustBelt and its successors, MIR semantics, termination, verified compilation, type theory and processor modeling.
- [Related work](https://github.com/anthropics/rattle/blob/main/rattle/RELATED_WORK.md) - The full list for Rattle, folder by folder, naming each work and the idea taken from it.
- [AnTT's sources](https://github.com/anthropics/rattle/blob/main/antt/docs/sources.md) - The papers and systems read for AnTT.
- [LLMs are making formal software verification feasible at a much larger scale](https://www.anthropic.com/research/formal-verification) - Anthropic research from October 2026 on proving properties of compiled open-source libraries with Claude. It predates Rattle and does not mention it.

## Related lists

- [lahavi/awesome-rattle](https://github.com/lahavi/awesome-rattle) - Another community list, with press coverage of the release.
- [mikamika06/awesome-rattle](https://github.com/mikamika06/awesome-rattle) - Another community list, with a DOI link for each paper in upstream's acknowledgments.
- [made with rattle](https://madewithrattle.com/) - A catalogue of 20 Rattle programs and proofs, from upstream's examples to community projects. Each page quotes the contract from source and says how far the proof reaches, as the project's README states; the site does not rebuild or re-prove anything.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.
