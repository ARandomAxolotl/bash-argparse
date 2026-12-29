# bash-argparse Documentation

A lightweight argument parser written entirely in Bash.

## Table of Contents

1. [Installation](#installation)
2. [Basic Usage](#basic-usage)
3. [Configuration](#configuration)
4. [Flags](#flags)
5. [Short Flags and Aliases](#short-flags-and-aliases)
6. [Parsed Variables](#parsed-variables)
7. [Help System](#help-system)
8. [Examples](#examples)

---

## Installation

Get `bash-argparse` and place it somewhere accessible to your script.

Source it with:

```bash
source ./bash-argparse "$@"
```

**Important:** All configuration variables must be defined before sourcing the parser.

The parser processes the arguments passed to the script through `"$@"`.

## Basic Usage

A typical command-line interface looks like this:

```text
program [global flags] <command> [command flags] [subcommand] [subcommand flags]
```

For example:

```bash
./program --verbose install --force packages --name hello
```

Flags can be provided at their respective scopes.

## Configuration

The parser uses shell variables as its configuration system.

Configuration lists are space-separated strings.

### Global Configuration

#### Commands

```bash
ArgParse_CommandList="install uninstall"
```

Defines the commands available at the root level.

#### Global flags

```bash
ArgParse_FlagList="verbose force"
```

Defines flags available globally.

#### Global short flags

```bash
ArgParse_ShortFlagList="v f"
ArgParse_ShortFlag_v_Alias="verbose"
ArgParse_ShortFlag_f_Alias="force"
```

Defines short aliases for global flags.

### Command Configuration

Replace `<command>` with the command's name.

#### Description

```bash
ArgParse_<command>_Help="Command description"
```

Sets the command's description in generated help.

#### Flags

```bash
ArgParse_<command>_FlagList="force output"
```

Defines flags available to the command.

#### Short flags

```bash
ArgParse_<command>_ShortFlagList="f o"
ArgParse_<command>_ShortFlag_f_Alias="force"
ArgParse_<command>_ShortFlag_o_Alias="output"
```

Defines short aliases for command flags.

#### Subcommands

```bash
ArgParse_<command>_SubcommandList="packages files"
```

Defines the subcommands available under the command.

### Subcommand Configuration

Replace `<command>` and `<subcommand>` with their respective names.

#### Description

```bash
ArgParse_<command>_Sub_<subcommand>_Help="Subcommand description"
```

Sets the subcommand's description.

#### Flags

```bash
ArgParse_<command>_Sub_<subcommand>_FlagList="name from"
```

Defines flags available to the subcommand.

#### Short flags

```bash
ArgParse_<command>_Sub_<subcommand>_ShortFlagList="n"
ArgParse_<command>_Sub_<subcommand>_ShortFlag_n_Alias="name"
```

Defines short aliases for subcommand flags.

## Flags

Every flag must be declared in its corresponding `FlagList`.

### Flag descriptions

```bash
ArgParse_<scope>_Flag_<flag>_Help="Description"
```

Sets the description displayed in generated help.

For subcommand flags, the variable follows this structure:

```bash
ArgParse_<command>_Sub_<subcommand>_Flag_<flag>_Help="Description"
```

### Flag usage

```bash
ArgParse_<scope>_Flag_<flag>_Usage="usage"
```

Defines how the parser handles the flag's value.

The same naming convention applies to command and subcommand flags.

### Available usage types

| Usage type | Description |
|---|---|
| `switch` | Boolean-style flag. Sets its value to `1`. |
| `input-value` | Accepts a value. |
| `input-file` | Accepts a file path without checking whether it exists. |
| `input-file-exist` | Accepts a file path and checks whether it is an existing regular file. |

Flags with no usage type do not have a defined value-handling behavior.

### Providing values

Values can be supplied in two ways:

```bash
./program install --output hello.txt
./program install --output=hello.txt
```

Short flags also support inline values:

```bash
./program install -o=hello.txt
```

The parser resolves short aliases to their canonical long flag names.

Flags with value-taking usage types consume the next argument when the value is not provided inline.

## Short Flags and Aliases

Short flags are declared using a `ShortFlagList` and an alias variable.

For example:

```bash
ArgParse_install_FlagList="force output"
ArgParse_install_ShortFlagList="f o"

ArgParse_install_ShortFlag_f_Alias="force"
ArgParse_install_ShortFlag_o_Alias="output"
```

This enables:

```bash
./program install -f
./program install -o output.txt
./program install -o=output.txt
```

### Short flag clusters

Multiple short flags can be combined:

```bash
./program install -fo output.txt
```

Short flags are expanded into their corresponding canonical flags.

**Value behavior:** When a cluster contains multiple value-taking flags, they share the supplied value according to the parser's cluster semantics.

Switch flags still receive the value `1`.

## Parsed Variables

The parser exports variables describing the arguments it parsed.

### Global flags

Provided:

```bash
ArgParse_Flag_<flag>_Provided
```

Value:

```bash
ArgParse_Flag_<flag>_Value
```

### Commands

```bash
ArgParse_<command>_Provided
```

Set to `1` when the command is selected.

### Command flags

Provided:

```bash
ArgParse_<command>_Flag_<flag>_Provided
```

Value:

```bash
ArgParse_<command>_Flag_<flag>_Value
```

### Subcommands

```bash
ArgParse_<command>_Sub_<subcommand>_Provided
```

Set to `1` when the subcommand is selected.

### Subcommand flags

Provided:

```bash
ArgParse_<command>_Sub_<subcommand>_Flag_<flag>_Provided
```

Value:

```bash
ArgParse_<command>_Sub_<subcommand>_Flag_<flag>_Value
```

### Variable behavior

- `_Provided` variables are set to `1` when their corresponding item is provided.
- `_Value` variables contain the parsed value.
- Switch flags receive the value `1`.
- Value-taking flags receive the supplied argument.
- Variables are exported so they can be accessed by the calling script and child processes.

## Help System

The parser automatically provides help functionality.

### Global help

```bash
./program help
./program --help
./program -h
```

### Command help

```bash
./program install help
./program help install
./program install --help
```

### Subcommand help

```bash
./program install packages help
./program install packages --help
```

Help output is generated from the configuration variables, including descriptions, available flags, subcommands, and aliases.

## Complete Example

```bash
#!/bin/bash

# Global configuration
ArgParse_CommandList="install uninstall"

ArgParse_FlagList="nopager force"
ArgParse_ShortFlagList="f"

ArgParse_ShortFlag_f_Alias="force"

ArgParse_Flag_nopager_Help="Don't use a pager"
ArgParse_Flag_force_Help="Force the operation"

# Install command
ArgParse_install_Help="Installs packages"

ArgParse_install_FlagList="output"
ArgParse_install_ShortFlagList="o"

ArgParse_install_ShortFlag_o_Alias="output"
ArgParse_install_Flag_output_Usage="input-file"
ArgParse_install_Flag_output_Help="Output to a file"

# Packages subcommand
ArgParse_install_SubcommandList="packages"

ArgParse_install_Sub_packages_Help="Install packages"
ArgParse_install_Sub_packages_FlagList="name from"
ArgParse_install_Sub_packages_ShortFlagList="n"

ArgParse_install_Sub_packages_ShortFlag_n_Alias="name"

ArgParse_install_Sub_packages_Flag_name_Usage="input-value"
ArgParse_install_Sub_packages_Flag_from_Usage="input-file-exist"

# Parse arguments
source ./bash-argparse "$@"

# Handle results
if [[ "$ArgParse_install_Provided" == 1 ]]; then
    echo "Install command selected"

    if [[ "$ArgParse_install_Sub_packages_Provided" == 1 ]]; then
        echo "Installing package: $ArgParse_install_Sub_packages_Flag_name_Value"
    fi
fi

if [[ "$ArgParse_Flag_force_Provided" == 1 ]]; then
    echo "Force enabled"
fi
```

## Notes and Limitations

- Configuration lists are space-separated.
- Configuration must be defined before sourcing the parser.
- Flag names and aliases are case-sensitive.
- Global, command, and subcommand flags have separate configuration scopes.
- Short aliases resolve to canonical long flag names.
- Value-taking flags consume the next argument unless an inline value is provided.
- `input-file-exist` checks for an existing regular file.
- The parser may terminate the calling script on errors or help requests, depending on its exit configuration.
