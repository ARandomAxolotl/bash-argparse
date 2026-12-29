# bash-argparse

> An argument parser written entirely in Bash. Because why not?

A lightweight, configurable CLI argument parser for Bash scripts.

Supports commands, subcommands, global flags, short aliases, and automatic help generation.

## Features

- Command and subcommand parsing
- Global, command-level, and subcommand-level flags
- Short flags and aliases
- Short flag clusters
- Inline values (`--flag=value`, `-f=value`)
- Automatically generated help
- Parsed results exported as shell variables

## Installation

```bash
source ./bash-argparse "$@"
```

Configure your parser before sourcing it.

## Documentation

See **[docs.md](docs.md)** for installation, configuration, usage, examples, and the complete variable reference.

---

Made with Bash. Against perhaps better judgment.
<sup><sub> Please dont be genderism Mizuki is very tuff </sub></sup>
<sup><sub> The docs are mostly AI generated, the code is not </sub></sup>
