# runtara-durable-keys

The single implementation of Runtara durability keys: the grammar, record kinds, key construction from runtime places and tables, a check of a program's tables as a whole, parsing, prefix ranges, and the step ID rule (`[a-z0-9-]`, 1 to 64 characters) with normalization.

Zero runtime dependencies, suitable for native hosts, servers, stores, and `wasm32-unknown-unknown` runtime modules.

## Grammar

```text
key     = [path] ["_" record]        ; at least one of the two
path    = frame *("." frame)          ; outermost step first
frame   = step-id *("~" pass)         ; a step, and the pass it is on, per loop level
pass    = 1*DIGIT
record  = kind [1*DIGIT]              ; which record of the frame's step
kind    = 1*2(%x61-7A)                ; one or two lowercase letters
step-id = 1*64 ( %x61-7A / %x30-39 / "-" )
```

## Checks

```sh
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo check --target wasm32-unknown-unknown
cargo test
```

## Verification

A key's text is written and read by `src/codec.rs`, which [Aeneas](https://github.com/AeneasVerif/aeneas) translates to Lean (`proofs/Codec/Types.lean`, `proofs/Codec/Funs.lean`). The proofs in `proofs/Codec/Proofs.lean` are about that translation, so they are about the code that runs. `Key`'s `Display` and `parse` call the codec.

Proved so far: a number reads back as itself. `encode_u32` appends the decimal digits of `n` (`u32_round_trip`, `encode_u32.spec`), and `decode_u32` reads them back to `n` and the position after them, when a byte that is no digit, or the end, follows (`decode_u32.spec`). The proofs use Lean's standard axioms only.

To check them:

```sh
# The Aeneas release proofs/lakefile.lean names, unpacked with Charon beside it, and the
# nightly toolchain its rust-toolchain file names, with rustc-dev.
export AENEAS_DIR=/path/to/aeneas
scripts/check-proofs.sh   # translates again, fails on drift or `sorry`, then `lake build`
```

The first `lake build` in `proofs/` downloads Mathlib's prebuilt files: about 7 GiB in `proofs/.lake`.

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE).
