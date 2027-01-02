# Awesome Rattle [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Rattle: a diamondback rattlesnake whose rattle ends in an end-of-proof square" width="100%">
</p>

> A curated list of resources, guides, and tools for Rattle, Anthropic's verified systems programming language.

Rattle is a Rust-like, dependently typed language from Anthropic for writing programs that are verified end to end, down to the bytes of the x86 executable. Functions carry `requires` and `ensures` contracts written in AnTT, Anthropic's dependent type theory and proof assistant, and verified compiler backends must prove they preserve the program's meaning. The release also includes a formal model of x86 processors and Linux processes in Lean and AnTT. It was published on December 17, 2026 as an Apache 2.0 research preview.

> [!WARNING]
> Rattle is a research preview: it is not security audited, not maintained, and not accepting contributions, and both Rattle and AnTT have known holes. Do not use it for production or to verify untrusted code. The compiler is part of what you trust, so build it from the official repository rather than downloading prebuilt compilers or proof caches from third parties.

This list is community-maintained and not affiliated with Anthropic.

## Contents

- [Official Resources](#official-resources)
  - [Documentation](#documentation)
  - [Official Demos](#official-demos)
- [Articles and Analysis](#articles-and-analysis)
- [Discussion](#discussion)
- [Tools](#tools)
  - [Editor Support](#editor-support)
  - [Proof Auditing](#proof-auditing)
  - [Getting Started](#getting-started)
- [Projects](#projects)
  - [Libraries and Applications](#libraries-and-applications)
  - [Proofs in AnTT](#proofs-in-antt)
  - [Ports and Backends](#ports-and-backends)

## Official Resources

- [Rattle](https://github.com/anthropics/rattle) - The official repository with the Rattle compiler, the AnTT proof assistant, and the x86 model.
- [Agent skills](https://github.com/anthropics/rattle/tree/main/skills) - The official Rattle and AnTT skills for AI coding agents, in the Agent Skills format.
- [Launch post by Sujay Jayakar](https://x.com/sujayakar314/status/2133978343532011879) - One of Rattle's creators on why it was released early.
- [LLMs are making formal software verification feasible at a much larger scale](https://www.anthropic.com/research/formal-verification) - Anthropic research from October 2026 on the motivation behind work like Rattle.

### Documentation

- [Building Rattle](https://github.com/anthropics/rattle/blob/main/rattle/README.md) - Building the compiler from source, bootstrapping it from AnTT, and what is trusted versus verified.
- [A guide to Rattle](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) - The language guide, from first programs to contracts and proofs.
- [Rattle reference](https://github.com/anthropics/rattle/blob/main/rattle/docs/REFERENCE.md) - The language reference.
- [A proof by hand](https://github.com/anthropics/rattle/blob/main/rattle/docs/BY_HAND.md) - A worked proof written without automation.
- [Contracts in macros](https://github.com/anthropics/rattle/blob/main/rattle/docs/MACROS.md) - How contracts work inside macros.
- [Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) - The trusted base, the assumptions about the machine, and the known holes.
- [Related work](https://github.com/anthropics/rattle/blob/main/rattle/RELATED_WORK.md) - The research Rattle builds on.
- [AnTT](https://github.com/anthropics/rattle/blob/main/antt/README.md) - The proof assistant, its build, and its trusted base.
- [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md) - An introduction to writing AnTT contracts and proofs, written for an agent that writes proofs.
- [x86 model](https://github.com/anthropics/rattle/blob/main/x86-model/README.md) - The formal model of x86 processors and Linux processes, and how to build it.
- [Threat model details](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL_DETAILS.md) - What a proved build guarantees, what the compiler's own proofs say, and each trusted component in depth.

### Official Demos

- [A verified compiler](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md) - Compiles a small expression language to x86, with a one-line theorem that the emitted bytes print what the interpreter returns.
- [A verified zlib](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md) - Three decompressors that meet one specification, including inline AVX-512 assembly, with the benchmark method.
- [A verified ray tracer](https://github.com/anthropics/rattle/blob/main/rattle/examples/ray_tracer/README.md) - Proved from physics over real numbers down to floating point, SIMD, and threads.
- [Mathlib and the Generalized Riemann Hypothesis in AnTT](https://github.com/anthropics/rattle/blob/main/antt/mathlib/README.md) - Nearly all of Lean's Mathlib translated and checked, plus a translated proof of GRH that has not been peer reviewed.
- [x86 model examples](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md) - Linux booting on the model, and user-space programs such as GCC, Python, and Doom running on it.
- [A verified compiler in Lean](https://github.com/anthropics/rattle/blob/main/x86-model/x86-demo/README.md) - The Lean counterpart of the Rattle compiler demo, proved against the x86 model.

## Articles and Analysis

- [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) - Valid-looking programs that the proved parser rejects because the grammar specification itself is wrong.
- [Rattle vs. Rust](https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes) - Compares Rattle with Rust, Verus, and F*, and explains why verifying the binary differs from verifying the source.
- [Anthropic releases Rattle, a formally verified language](https://xenospectrum.com/en/anthropic-rattle-verified-zlib/) - A close reading of the verified zlib demo, its specification, and its benchmark setup, also in Japanese.
- [Anthropic mathematician claims to prove the Riemann hypothesis](https://www.scientificamerican.com/article/anthropic-mathematician-claims-to-prove-riemann-hypothesis-most-famous-problem-in-all-of-math/) - Background on the proof that AnTT later translated.
- [The Riemann hypothesis, AI, and a proof no human can read](https://theconversation.com/the-sacred-object-in-mathematics-the-riemann-hypothesis-ai-and-a-proof-no-human-can-read-297276) - Why a machine-checked formalization alone does not settle the proof for mathematicians.
- [I benchmarked Anthropic's new verified language against C, Rust and Java, for $0](https://dhananjayan.com/blog/rattle-benchmarks) - Matrix multiplication and Levenshtein distance timed on GitHub's free runners, with the machine code showing why the Rust dialect's overflow checks keep one loop scalar.
- [Anthropic Rattle explained: vs Rust, Verus, Lean](https://www.alekseialeinikov.com/en/blog/topics/ai/anthropic-rattle-explained-verified-language-vs-rust) - Counts the repository's code and proofs, runs AnTT on its standard library and Mathlib translation, and compares where each tool's proof stops.
- [Building Anthropic's Rattle from source](https://geekcoding101.com/posts/build-anthropic-rattle-from-source) - The full bootstrap on an 8-vCPU cloud machine, with wall time, peak memory, disk use, and cost.
- [rattle-bench](https://github.com/weklund/rattle-bench) - Thirteen benchmark experiments against pinned Rust and zlib builds, including measured compile times, with raw logs and disassembly.
- [RATTLEd](https://github.com/SuarezPM/RATTLEd) - Two papers with code and data on what the contracts of public Rattle projects leave out, and on differential testing of the compiler's front end.
- [rattle-llm-eval](https://github.com/EricFinland/rattle-llm-eval) - Twenty tasks that ask an LLM for Rattle code and its proof, counting answers that pass every test but are not proved, with every model reply saved.
- [Where the joules go in verified code](https://chakibbelgaid.com/writing/rattle-zlib-energy/) - Measures the CPU energy of the verified zlib against Rust and C codecs, and the energy that checking its proofs adds to a build, with raw logs.
- [Building Rattle and trying it from a web server to proofs](https://qiita.com/Wanyaldee/items/d1aaeee37a92e9e37b22) - Bootstraps the compiler, writes three small programs, has an agent prove two contracts, and plants bugs to test the proofs, in Japanese.
- [Don't read the code, prove it](https://vanja.io/anthropic-rattle/) - Three Claude models write AnTT proofs for seven challenges in a loop judged by the proof checker, with an example of a weak specification that accepts useless code.
- [rattle-lab](https://github.com/csa7mdm/rattle-lab) - Logs of two source builds on Intel and AMD with the same SHA-256, and a rerun of the upstream zlib benchmark on a Cascade Lake VM (1.24x libdeflate on whole files); proofs not audited.

## Discussion

- [Anthropic's Rattle language](https://news.ycombinator.com/item?id=50953345) - The main Hacker News thread.
- [Questions answered by the creators](https://news.ycombinator.com/item?id=50954454) - The Hacker News subthread where the authors answer questions.
- [Three bugs in a verified parser](https://news.ycombinator.com/item?id=50958822) - Hacker News discussion of the parser bugs.

## Tools

### Editor Support

- [rattlekit](https://github.com/ohernandezdev/rattlekit) - A language server that shows open proof goals as diagnostics, with setups for VS Code, Neovim, Helix, Zed, Emacs, and JetBrains, plus a linter.
- [rattle-editors](https://github.com/christopherkarani/rattle-editors) - A tree-sitter grammar, a VS Code extension using the AnTT language server, and Neovim and Helix support, with AnTT highlighted inside contracts.
- [tree-sitter-rattle](https://github.com/dabeeruhlaq12-cell/tree-sitter-rattle) - A tree-sitter grammar with a VS Code extension and a browser playground.
- [antt-vscode](https://github.com/zwade/antt-vscode) - A VS Code client for the AnTT language server with diagnostics, hover, go-to-definition, and formatting.
- [RattleAddons](https://github.com/AxelKrantz/RattleAddons) - A tree-sitter grammar, a VS Code extension, a syntax-only language server, a doc generator, a linter, and Neovim, Helix and Zed configs.

### Proof Auditing

- [rattle-assure](https://github.com/EuanSmith2/rattle-assure) - Reports what a project's proofs rest on, such as unproved functions, axioms, and FFI, and catches weakened contracts between commits.
- [rattle-audit](https://github.com/dhruvildarji/rattle-audit) - Lists what a person still has to review in a proved program and flags contracts that say less than they seem to.
- [rattle-guard](https://github.com/ProofGap/rattle-guard) - A static checker and GitHub Action that flags misleading contracts, unproved targets, axioms, and foreign code, without running AnTT.
- [codeql-rattle](https://github.com/flisk-sh/codeql-rattle) - Lexer-based checks of Rattle sources and build files that report to GitHub code scanning.
- [rattle-contract-review](https://github.com/TheTradoor/rattle-contract-review) - Extracts contracts with Rattle's own parser and diffs them between commits.
- [Maracas](https://github.com/mysticriverx/maracas) - A merge gate that accepts an agent's change only if it proves against a locked spec and still matches the original C under differential fuzzing.
- [Definitely Proved](https://github.com/ndokutovich/definitely-proved) - A CLI and version-pinned contracts for existing Rust crates that report which properties are proved with Rattle, model-checked, or unchecked.
- [rattle-lens](https://github.com/Aschere1/rattle-lens) - A browser and command-line checker that explains contracts in plain English and flags ones weakened between versions, using text rules rather than AnTT.
- [Couplet](https://github.com/notrabbits/rattle-couplet) - Checks whether two different results can both satisfy a function's contract for the same input, and shows a pair confirmed by AnTT when it finds one.
- [rattle-anything](https://github.com/fatihuzuntas/rattle-anything) - A CLI for porting small integer functions to Rattle, which replays recorded inputs against the port, has Rattle prove the contracts you accept, and rejects cheats such as hard-coded answers.

### Getting Started

- [rattle-workshop](https://github.com/pete-builds/rattle-workshop) - A tested container recipe for bootstrapping the compiler, with notes on every trap.
- [rattle-skill](https://github.com/gizmax/rattle-skill) - A Rattle and AnTT skill for Claude Code, Claude.ai, and Codex, with reference guides and a project generator.
- [rattlings](https://github.com/fkodom/rattlings) - Small rustlings-style exercises for reading and writing Rattle, not yet checked by the compiler.
- [Rattle by Example](https://rattlebyexample.com/) - Illustrated lessons pair annotated programs with small edits and recorded compiler or test output.
- [RattleMac](https://github.com/Etan330/rattle-mac) - Runs upstream AnTT and Rattle checks from macOS in a local x86-64 container or over SSH, with AnTT built from official source.
- [rattle-lang.org](https://rattle-lang.org/) - An unofficial guide with a host readiness checker, annotated code walkthroughs, and a threat-model explainer.
- [rattle-lemmas](https://github.com/BackendCat/rattle-lemmas) - A command-line and MCP search for lemmas already proved in Rattle's libraries, by goal, name, or phrase, plus a small library of extra lemmas.
- [Rattlify](https://hirademami.github.io/rattlify/) - A browser course with 65 short lessons, eight contract puzzles, a game and a printable cheat sheet, in 11 languages.
- [Rattlery](https://rattlery.dev) - Package manager and registry for Rattle, with signed uploads in a public log and proof re-checks.

## Projects

### Libraries and Applications

- [fang](https://github.com/grandimam/fang) - A Flask-style web framework built on a request parser proved safe.
- [ratio](https://github.com/xuckless/ratio) - An io_uring async runtime with work-stealing workers and proved task lifecycles.
- [abacus-and-slate](https://github.com/IndyWH/abacus-and-slate) - A calculator and a plain-text word processor whose engines are proved in AnTT.
- [rattledex](https://github.com/Decryptu/rattledex) - A terminal Pokémon sprite viewer in the Rust dialect, compared with the same program in Zig and Go.
- [RattleSnake](https://github.com/SamG-Coder/RattleSnake) - A Windows rendering and game engine on an experimental, unverified Win64 backend.
- [otp-rattle](https://github.com/jaher/otp-rattle) - An Erlang/OTP virtual machine in Rattle with AnTT models of its behaviours, built without proofs.
- [rattle-roaringbitmap](https://github.com/OnlyMyRailgun/rattle-roaringbitmap) - A 32-bit Roaring bitmap library with AnTT proofs for conversions between arrays and bitmaps.
- [coilson](https://github.com/iluebbe/coilson) - JSON with proved contracts, one of nine small libraries that also cover [Hex and Base64](https://github.com/iluebbe/coilback), [CSV](https://github.com/iluebbe/coilcsv), [QR codes](https://github.com/iluebbe/coiltile), [Reed-Solomon codes](https://github.com/iluebbe/coilmend), [dates](https://github.com/iluebbe/coildate), [diffs](https://github.com/iluebbe/coildiff), [shortest paths](https://github.com/iluebbe/coilroute), and [regular expressions](https://github.com/iluebbe/coilregex).
- [rattle-mark](https://github.com/benelog/rattle-mark) - A Markdown library proved to write only escaped text and listed tags, never to panic and always to end.
- [Keratine](https://github.com/benelog/keratine) - A web framework with HTTP/2, TLS 1.3, OpenTelemetry tracing and database drivers, proved memory safe, with a proved HTTP parser.
- [Bob](https://github.com/Bndrwe/bob) - A 3D modeling and path-tracing engine for AI agents, proved memory safe, with proved contracts for its closed-solid check and GLB writer.
- [evm-rattle](https://github.com/alt-research/evm-rattle) - An Ethereum Virtual Machine whose opcodes are proved against a specification that follows Ethereum's execution-specs, tested on the official test suite.
- [Rattletoads](https://github.com/sadovsky/rattletoads) - An NES emulator proved against its own hardware specification, with a proved replay checker for tool-assisted speedruns.
- [curdle](https://github.com/oddurs/curdle) - A curl-like HTTP/1.1 and TLS 1.3 client with no C or Rust dependencies, proved panic free, with proofs checked in CI.
- [rattle-async](https://github.com/danieljohnmorris/rattle-async) - Async networking runtime with AnTT contracts on its core scheduler, queue, timer, and DNS state machines; OS reactor drivers are built unproved.
- [rattle-tls](https://github.com/danieljohnmorris/rattle-tls) - TLS 1.3 client and server library with AnTT contracts on its handshake state machine, record bounds, and X.509 policy; cryptography and transport I/O are built unproved.
- [RiftGrep](https://github.com/canblmz1/riftgrep) - A Linux command-line search for fixed text in gzip-compressed logs, proved memory safe, with proved search kernels.
- [LemmaDB](https://github.com/reachjalil/lemmadb) - A small PostgreSQL-compatible database in research preview, whose engine code is proved against its contracts; the SQL, file, and network layers are tested, not proved.
- [RattlDOOM](https://github.com/SuarezPM/RattlDOOM) - The single-player game of Doom, proved free of panics and undefined behaviour, with twelve proved rules of the game and tests against Chocolate Doom.
- [ratshade](https://github.com/ay27/ratshade) - A headless 3D renderer for checking mesh files such as OBJ, glTF, and Blender scenes, with a proved shader compiler; image quality and format support are tested, not proved.
- [rattle-parallel](https://github.com/alexvresearch/rattle-parallel) - Rayon-style parallel collections with proved contracts for maps, reductions, searches, and stable sorting.
- [rattle-dataframe](https://github.com/alexvresearch/rattle-dataframe) - DataFrames with joins, grouping, CSV, Arrow, and Parquet; every public function has a proved contract, from joins and lazy queries to the file readers and writers.
- [rattle-machine-learning](https://github.com/alexvresearch/rattle-machine-learning) - Classical machine learning with linear models, trees, clustering, and pipelines; fits, predictions, metrics, and saved models have proved contracts, while model quality is only tested.
- [RattleSQL](https://github.com/RattleSQL/RattleSQL) - A SQLite file reader in Rattle with a proved integer decoder; queries are tested against SQLite, and proofs for writes and crash recovery are planned.
- [Proven](https://github.com/proven-api/Proven) - An experimental API framework in which a coding agent writes the handlers and proofs. You can prove an API with your own build of the compiler and plain Bazel; the installed SDK proves only its starter app, and more takes a second reviewer and an operator.
- [rattle-tensor](https://github.com/alexvresearch/rattle-tensor) - N-dimensional arrays with gradients, layers, and optimizers, proved as exact floating-point operations; that the slopes are true derivatives is tested, not proved.
- [rattle-linear-algebra](https://github.com/alexvresearch/rattle-linear-algebra) - Dense linear algebra with linear systems, least squares, singular values, and symmetric eigenvalues; contracts prove the exact rounded steps, while accuracy is only tested.
- [tetris-forever](https://github.com/monism123/tetris-forever) - A proof that modern Tetris can be played forever without hold or previews, using a proved checker for a table of 262 million positions; the browser game is tested, not proved.
- [ratnes](https://github.com/mikolalysenko/ratnes) - An NES emulator that doubles as a formal model of the console, proved total in CI and built to prove lower bounds on speedruns; its accuracy against real hardware is tested, not proved.
- [rattlesnake](https://github.com/BastianMIllan/rattlesnake) - A Solana sBPF interpreter proved equal to a formal specification that is tested against Agave; its faster Fang engine is a prototype and mostly unproved.
- [diamondback](https://github.com/haileyok/diamondback) - An AT Protocol personal data server proved memory safe down to its machine code in CI, with functional proofs for parts of its storage, parsing, and encoding.
- [rat-sdk](https://github.com/fwmu/rat-sdk) - A library for Solana programs, with a starter and examples; account parsing and the examples' money rules are proved, while the unsafe glue and the on-chain bytecode are tested, not proved.
- [Rattlebuild](https://github.com/renaesop/rattlebuild) - A JavaScript, TypeScript, and CSS bundler for Node.js and the browser, written partly in Rattle; nothing is proved, and its WebAssembly backend is unverified.
- [RattleKit](https://github.com/KunPang1/RattleKit) - Native macOS windows and drawing for Open Rattle on Apple Silicon. Integer window geometry and some event rules are proved, while the full GUI is built unproved.
- [cpf-gemeo](https://github.com/Takeshi-mi/cpf-gemeo) - A terminal program in Portuguese that finds the valid Brazilian taxpayer numbers one digit away from a given one, with proofs that it finds them all and that almost 1 in 6 valid numbers has at least one.
- [Rattle Queue (Diamondback)](https://github.com/MacHatter1/rattle-queue) - An in-memory job queue with expiring leases and bounded retries; the rules for a single job, such as rejecting stale receipts, are proved, while the queue itself is tested.
- [RattleView](https://github.com/lhassa8/rattleview) - A kit for native Mac apps written in Rattle; an app's source can be proved, while the Mac program is built with the Rust compiler and only tested.

### Proofs in AnTT

- [percolator-antt](https://github.com/aeyakovenko/percolator-antt) - Ports part of a perpetuals protocol's Lean proofs to AnTT and grades each theorem against the original.
- [svm-antt](https://github.com/aeyakovenko/svm-antt) - A model of the Solana runtime and a certificate checker in AnTT, ported from Lean.
- [proofscope](https://github.com/dabeeruhlaq12-cell/proofscope) - Compares dependency graphs and axioms between Lean's Mathlib and its AnTT translation.
- [rattle-constant-time](https://github.com/jlov7/rattle-constant-time) - Proofs, checked in CI, that 18 compiled cryptographic functions run the same instructions and touch the same addresses whatever the secrets are, under stated conditions.

### Ports and Backends

- [rattle-alu](https://github.com/innovisora-ai/rattle-alu) - Compiles an 8-bit Rattle ALU to Verilog with Google XLS, with exhaustive tests.
- [Rattle on QEMU Q35](https://github.com/9elements/rattle-qemu-boot/tree/main/firmware/q35) - Firmware in Rattle that boots Linux on QEMU's Q35 machine, with partial proofs and a feasibility study of verifying firmware.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.
