# Smarter Regular Expression Parsing

A derivative-based regular expression engine in Rust. 

It implements matching
and parse-tree construction with **Brzozowski derivatives** and **Antimirov partial
derivatives**, plus a **bit-coded parser optimization** based on
[this paper by Sulzmann and Lu](https://www.researchgate.net/publication/268173400_POSIX_Regular_Expression_Parsing_with_Derivatives),
with a shared diagnostics/tracing layer for inspecting each step.

## Rust install

```bash
rustc --version # 1.98.0
cargo --version # 1.98.0
```

See <https://rust-lang.org/tools/install/> for installation.

---

## Build and run

```bash
cargo clean && cargo build
cargo check
cargo run
```

`cargo run` should show:

```
Usage: regex-engine [OPTIONS] <COMMAND>
```

There are two base commands:

- **`match`**: Boolean match only (returns true/false).
- **`parse`**: Parsing with parse-tree output.

---

## Quickstart

```bash
# Match a string against a regex (default matcher: deriv)
cargo run -- match "a*" "aaa"

# Build a POSIX parse tree (default parser: deriv_std_rec)
cargo run -- parse "(a|ab)(b|ε)" "ab"

# Add diagnostics: derivative steps with --diag=1/2/3
cargo run -- parse "(a|ab)(b|ε)" "ab" --diag=2

# Parse regex with all parseres
cargo run -- parse "(a|ab)(b|ε)" "ab" --parser all
```

---

## Documentation

| File | Contents |
|---|---|
| [docs/CLI.md](docs/CLI.md) | matcher/parser selection, diagnostics levels 1–3, full flag reference |
| [docs/EXAMPLES.md](docs/EXAMPLES.md) | runnable demos under `examples/` |
| [docs/DIAG.md](docs/DIAG.md) | `--diag 1/2/3` output examples for every parser, on both successful and failing inputs |
| [docs/TRANSLATE.md](docs/TRANSLATE.md) | pattern string → `ExtPat` → `Regex`, what the frontend accepts, how anchors are rejected |
| [docs/PARSERS.md](docs/PARSERS.md) | the five `--parser` values, one call each, with pointers into the parser source |
| [docs/DATASET.md](docs/DATASET.md) | the real-world regex corpus: sources, preparation pipeline, output format, and safety guards |
| [docs/BENCHMARKS.md](docs/BENCHMARKS.md) | the six `cargo bench` targets, what each measures, and their CSV output under `reports/benches/` |
| [docs/QUICK.md](docs/QUICK.md) | the commands behind the thesis results: dataset preparation, demos, benchmarks |
| [docs/TESTING.md](docs/TESTING.md) | test layout and `cargo test` invocations |

---

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE). You may use, change and share it; if you distribute a program based on it, that program must also be released under the GPLv3 with its source code.
