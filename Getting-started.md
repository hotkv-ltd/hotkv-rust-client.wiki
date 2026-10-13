This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-rust-client#readme). The README is the full guide and is always the most current.

## Install

```toml
[dependencies]
hotkv-client = "1"

# For TLS (hotkvs:// / rediss://):
hotkv-client = { version = "1", features = ["tls"] }
```

The crate is named `hotkv-client` on crates.io and imported in code as `hotkv`.

MSRV: Rust 1.75 for the default features. The `tls` feature needs Rust 1.85 or
newer with current dependency versions (its dependency tree, `zeroize` among
others, uses edition 2024). Both were checked by building with those toolchains.

## Quick start

```rust
use hotkv::Client;

#[tokio::main]
async fn main() -> hotkv::Result<()> {
    let client = Client::connect("hotkv://127.0.0.1:6379").await?;

    client.set("greeting", "hello").await?;
    let value: Option<String> = client.get("greeting").await?;
    assert_eq!(value.as_deref(), Some("hello"));

    client.hset("user:1", [("name", "Ada"), ("role", "admin")]).await?;
    let name: Option<String> = client.hget("user:1", "name").await?;
    println!("{name:?}");

    Ok(())
}
```

`Client` is a cheap, cloneable handle over a pooled set of connections; clone it
freely and share it across tasks.
