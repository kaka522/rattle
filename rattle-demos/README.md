# Rattle demos

Standalone Bazel module of small Rattle crates, written against the upstream
checkout at `../rattle` (`anthropics/rattle`, Apache-2.0).

## Layout

| Crate | Kind | Shows | Upstream reference |
|---|---|---|---|
| `hello` | binary, Rust dialect | stdout write, `ExitCode` | `rattle/tests/programs/hello` |
| `echo_args` | binary, Rust dialect | iterate `env::args`, skip program name | `rattle/tests/programs/inputs/echo` |
| `bank` | binary, Rust dialect | enum errors, `Result`, `Vec`, transfer ledger | `rattle/tests/first_programs/bank` |
| `word_stats` | binary, Rust dialect | iterator chains, `filter`/`map`/`collect`, sort, top-N | `rattle/tests/first_programs/word_frequency` |
| `maxlib` | verified library | `ensures` contract + AnTT spec + proof | `rattle/tests/programs/separate/a` |
| `max_cli` | binary, Rust dialect | call the verified `maxlib::max` | — |

Each binary crate keeps `src/main.rt`; the library keeps `src/lib.rt`,
`specs/Lib.antt` (contract vocabulary) and `proofs/Lib.antt` (proof).

## Prerequisites (from upstream README)

Rattle only targets **x86-64 Linux with AVX2**. To build anything you need:

- Bazel 9.3.1 (`.bazelversion` in this module matches the upstream checkout)
- Rust toolchain `nightly-2026-08-15` (AnTT's `rust-toolchain.toml`), plus the
  `x86_64-unknown-linux-musl` target
- `gcc`, GNU `bash` 4.4+, coreutils 8.31+, `git`, `unzip`
- At least 16 GiB RAM for a compiler build; 32 GiB / 12 cores for the full
  from-source bootstrap; ~10 GB disk

## Build

After the upstream compiler has been bootstrapped (`../rattle/rattle/build/rattle`),
from this folder:

```sh
# one binary
bazel build //hello
bazel run //hello

# every demo
bazel build //...

# verified library + its caller
bazel build //maxlib //max_cli
```

Skip proofs for a faster iteration (no correctness guarantees):

```sh
bazel build --output_groups=code //...
```

## Status

- Source: `../rattle` is the upstream `main` snapshot (commit
  `3237c1496bb7566637d2bacf51c67d8c984d4e56`).
- These demos follow the language rules in `../rattle/rattle/docs/GUIDE.md` and
  the shapes of the upstream samples above.
- The `maxlib` proof assumes its crate name is `maxlib` (proof path
  `Rattle.maxlib.crate.needs`); rename the rule only if you also rename that
  path in `proofs/Lib.antt`.
- Upstream is a research preview: it is not security audited and must not be
  used for deployment or for verifying untrusted code.

### Verified on the bootstrap compiler (unproved, baseline codegen)

All five binary crates were compiled with the Stage-1 bootstrap compiler on an
x86-64 Linux box and run as static-pie ELF executables. The build skips every
proof (`--unproved`, `--baseline`), so the executables carry no correctness
guarantee; this is only a source/API smoke test, not a verified build.

| Crate | Observed output |
|---|---|
| `hello` | `hello from Rattle!` |
| `echo_args alpha beta gamma` | `alpha` / `beta` / `gamma` (program name skipped) |
| `bank` | two rejected transfers, one 0.05 transfer; ledger `#1 Ines 95.30`, `#2 Tomas 55.20`, total `150.50` |
| `word_stats` | 31 words, 4 sentences, avg 3.94 chars, longest `lighthouse`; top words `the / was / and / fell / on` |
| `max_cli` | `max(12, 7) = 12` |

`maxlib` itself compiles as an unproved library under the bootstrap compiler,
but its AnTT `ensures` contract is **not discharged** there: the bootstrap
binary only exposes `interface / codegen-interface / object / imports / link`,
and has no `contracts / theorem / verdict / prover` steps. A proved build
needs the full Stage-2+ compiler and the Bazel pipeline (`bazel build //maxlib`).

The smoke build bypasses Bazel: after the seven std crates (`core, os, access,
global, alloc, heap, std`) are stepped through `interface`,
`codegen-interface`, `object --baseline`, each app crate goes through the same
three steps and `link --unproved` against the std objects, mirroring
`bootstrap/steps.sh` (`source_step` / `link`).

