# `cat-tool` — AGENTS.md

## Challenge
Build a clone of the Unix `cat` command-line tool in Rust, following the [Coding Challenges `cat` challenge](https://codingchallenges.fyi/challenges/cat).

> Inherits all global mentor/no-code-generation rules from [the root `AGENTS.md`](../AGENTS.md).

---

## Current Status
- **Stage:** Starting out
- **Workspace state:** Currently only contains an empty `index.ts` placeholder; no Cargo project initialized yet.

---

## Milestones
1. **Single file output:** Read a file path from CLI arguments and print its contents to `stdout`.
2. **`stdin` support:** Read from standard input when no file arguments are given, or when `-` is passed.
3. **Multiple files:** Concatenate and print multiple files (and `-` mixed with files) in order.
4. **Line numbering:**
   - `-n`: Number all output lines.
   - `-b`: Number non-blank output lines.
5. **Graceful error handling:** Report file/IO errors to `stderr` and exit with a non-zero status code without panicking (and continue processing remaining files if one fails).

---

## Design Decisions & Notes
*(To be filled in as we brainstorm and build.)*
- Cargo setup: TBD
- CLI argument parsing: `std::env::args` / `std::env::args_os` (vanilla Rust, no external crates unless needed)
- Streaming / buffering strategy: TBD

---

## Relevant Rust Concepts & Modules to Explore
- `std::env::args` / `std::env::args_os`
- `std::fs::File`
- `std::io::{self, BufRead, BufReader, BufWriter, Read, Write}`
- `std::process::ExitCode`
- `Result<T, E>` and the `?` operator
