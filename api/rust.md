# Rust

The native crate. Build the market vectors with `build`, or drive a `Genome`
handle with the JSON command protocol every other binding uses.

```bash
cargo add wickra-genome-core
```

```rust
use std::collections::BTreeMap;
use wickra_genome_core::{build, GenomeSpec, SymbolInput};

let spec = GenomeSpec::from_json(SPEC).expect("valid spec");

let mut data: BTreeMap<String, SymbolInput> = BTreeMap::new();
// ... fill `data`: a symbol's `Vec<Candle>` becomes its input with `.into()` ...

let genome = build(&data, &spec).expect("build");
let neighbours = genome.similar("AAA", 2).expect("AAA has a vector");
println!("{neighbours:?}");
```

## More

- [crates.io/crates/wickra-genome](https://crates.io/crates/wickra-genome) - [docs.rs](https://docs.rs/wickra-genome)
- [Source & examples](https://github.com/wickra-lib/wickra-genome/tree/main/examples/rust)
- [GenomeSpec & metrics](https://github.com/wickra-lib/wickra-genome/blob/main/docs/FEATURES.md)
