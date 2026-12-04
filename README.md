# DefCode Rust plugins (.RUST)

This repository is the sample catalog and format guide for native Rust plugins used by **DefCode Full**.

A `.RUST` plugin is a single Rust source file. DefCode Full compiles it locally with the installed stable `rustc` into the user's plugin directory. The plugin is run only when the user explicitly enters `:plugins run NAME`, and the CLI asks for a `RUN` confirmation first.

## Minimal plugin

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().skip(1).collect();
    println!("Hello from DefCode Rust plugin!");
    if !args.is_empty() {
        println!("Arguments: {}", args.join(" "));
    }
}
```

Save as `hello-world.RUST` (the file contains ordinary Rust source code).

## Commands in DefCode Full

```text
:plugins
:plugins install ./hello-world.RUST
:plugins enable hello-world
:plugins run hello-world hello
:plugins disable hello-world
```

Compiled plugins execute with the current user's permissions. They are not sandboxed. Only install source you have reviewed. The manager does not auto-run plugins when DefCode starts.

## Portable DEF plugins

For cross-client, data-only plugins that work in DefCode Full and DefCode Lite, use the separate catalog: https://github.com/larpewryipewr/def

## Notes

- Requires Rust stable / rustc.
- The current plugin ABI is a simple process interface: arguments are passed as CLI args, output is written to stdout/stderr.
- A future ABI may add structured JSON messages and declared permissions; no such permission sandbox exists in this version.
