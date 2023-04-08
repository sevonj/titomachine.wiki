TTK-91 is a 32-bit register machine with an easy to use instruction set.

# Quick links
- [[Instruction set reference|ISA]]
- [CPU](https://github.com/sevonj/titomachine/wiki/CPU)
- [[Memory]]
- [[Devices, ports, addresses|Devices]]
- [Documentation from Titokone project](https://www.cs.helsinki.fi/group/titokone/ttk91_ref_en.html)

# Building
The releases tend to be somewhat stale, so I recommend building from source.
Building the project is easy:

- Clone or download the project
- [Make sure that Rust is installed](https://www.rust-lang.org/)
- Run command `cargo build` or `cargo run` in the project directory.

## Build profile
I recommed using the release profile (`--release`). This should give about ~~4x~~ now 10x performance boost over the default profile.

More: [build flags tested](https://blogs.helsinki.fi/sexjuliu/2023/04/05/titomachine-build-profile/)