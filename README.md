# opendal-service-mini-moka

[![CI](https://github.com/opendal-contrib/opendal-service-mini-moka/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-service-mini-moka/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/opendal-service-mini-moka.svg)](https://crates.io/crates/opendal-service-mini-moka)
[![docs.rs](https://docs.rs/opendal-service-mini-moka/badge.svg)](https://docs.rs/opendal-service-mini-moka)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-service-mini-moka/blob/main/LICENSE)

> **Note:** `opendal-service-mini-moka` is an independent community-maintained
> project developed and released outside the Apache Software Foundation (ASF).
> It is derived from the Mini Moka service implementation in Apache OpenDAL.
> The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project.
> Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

`opendal-service-mini-moka` provides an in-process cache backend backed by `mini-moka`
for applications built with Apache OpenDAL™.

## Compatibility

| `opendal-service-mini-moka` | `opendal-core` |
| --- | --- |
| 0.60 | 0.60 |

## Configuration-free usage

Mini Moka runs in-process and needs no environment variables, credentials, files,
or external service setup. `MiniMoka::default()` builds an empty cache with no
configuration; optional `max_capacity`, `time_to_live`, `time_to_idle`, and `root`
settings can be set on the builder or through URI options after registration.

```rust
use opendal_core::{ErrorKind, Operator, Result};
use opendal_service_mini_moka::MiniMoka;

#[tokio::main]
async fn main() -> Result<()> {
    let op = Operator::new(MiniMoka::default())?;
    assert_eq!(op.info().scheme(), "mini-moka");

    op.write("hello.txt", "hello, mini-moka").await?;
    assert_eq!(
        op.read("hello.txt").await?.to_vec(),
        b"hello, mini-moka"
    );

    let entries = op.list("/").await?;
    assert_eq!(entries.len(), 1);
    assert_eq!(entries[0].path(), "hello.txt");

    op.delete("hello.txt").await?;
    assert_eq!(
        op.stat("hello.txt").await.unwrap_err().kind(),
        ErrorKind::NotFound
    );
    Ok(())
}
```

## Use with `opendal-core`

Add the split crates directly:

```shell
cargo add opendal-core opendal-service-mini-moka
```

Pass a configured service builder to `Operator::new`:

```rust
use opendal_core::{Operator, Result};
use opendal_service_mini_moka::MiniMoka;

fn build_operator(builder: MiniMoka) -> Result<Operator> {
    Operator::new(builder)
}
```

For scheme-driven construction through `Operator::from_uri` or `Operator::via_iter`,
register the `mini-moka` scheme with the global `OperatorRegistry` first:

```rust
use opendal_core::{Operator, OperatorRegistry, Result};
use opendal_service_mini_moka::register_mini_moka_service;

fn open_from_uri() -> Result<Operator> {
    register_mini_moka_service(OperatorRegistry::get());
    Operator::from_uri("mini-moka:///cache?time_to_live=300s")
}
```

Direct `Operator::new` construction does not require registration.

## Testing

The behavior tests exercise the real `mini-moka` cache through `MiniMoka` and `Operator`,
covering write, read, stat, list, delete, root handling, TTL/TTI validation, and
prefix filtering. The README example also runs as a documentation test. No
environment variables, `.env` file, or external service is required.

Run the same test entry point locally and in CI:

```shell
cargo test
```

The `CI` workflow runs `cargo test` on Rust 1.95 and stable, along with
formatting, Clippy, and rustdoc checks. On stable, it also runs
`cargo package --locked` and verifies that the packaged crate contains regular
`LICENSE` and `NOTICE` files.

## Documentation

- [Rust API documentation](https://docs.rs/opendal-service-mini-moka)
- [Crate on crates.io](https://crates.io/crates/opendal-service-mini-moka)
- [Apache OpenDAL core documentation](https://docs.rs/opendal-core/0.60.0)

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-service-mini-moka/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-service-mini-moka/blob/main/NOTICE).
