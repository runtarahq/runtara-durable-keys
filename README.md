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

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE).
