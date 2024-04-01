A Rust tool to generate obfuscated Windows PowerShell payloads that resolve to paths by globbing environment variables.

This tool heavily automates what is described by @JohnHammond in his video [_How Hackers Hide_](https://www.youtube.com/watch?v=WJlqQYyzGi8).

### Installation

#### From Binaries

The easiest way to install `envy-rs` is to download the [latest binary release](https://github.com/lavafroth/envy-rs/releases/latest) for your operating system.

#### From source

First make sure you have [rustup](https://rustup.rs/) installed.

Run the following to install `envy-rs`:

```sh
cargo install envy-rs
```

### Usage

```
envy-rs [OPTIONS] <PATH>
```

Check out all the flags using:

```
envy-rs --help
```

To see how to each flag can be used, check out the [examples](https://github.com/lavafroth/envy-rs/wiki/Examples).