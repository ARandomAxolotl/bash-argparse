# bash-argparse

> a minimal argparse-like argument parser written entirely in Bash

## Supported environments :

- Linux (Bash)
- Darwin (macOS)
- Windows (Git Bash/MSYS/Cygwin)

## Installation :

Download `bash-argparse`

Source it in your script:

```bash
source ./bash-argparse "$@"
```

## Dependencies :

### All :

- Bash

## Usage :

`./program [command] [flags] [subcommand] [flags]`

Help is automatically available at different levels:

```bash
./program help
./program install help
./program install packages --help
```

## Configuration :

All configurations must be defined **before** sourcing `bash-argparse`.

### Commands list :

`ArgParseCommandList="command1 command2"`

Defines the available commands.

### Command configuration :

`ArgParse_<command>_Help="description"`

Sets the command description.

`ArgParse_<command>_FlagList="flag1 flag2"`

Defines the flags available for the command.

`ArgParse_<command>_SubcommandList="subcommand1 subcommand2"`

Defines the available subcommands.

### Subcommand configuration :

`ArgParse_<command>_Sub_<subcommand>_Help="description"`

Sets the subcommand description.

`ArgParse_<command>_Sub_<subcommand>_FlagList="flag1 flag2"`

Defines the flags available for the subcommand.

### Flag configuration :

`ArgParse_<command>_Flag_<flag>_Help="description"`

Sets the flag description.

`ArgParse_<command>_Flag_<flag>_Usage="usage"`

Defines how the flag handles its input.

The same configuration is available for subcommand flags:

`ArgParse_<command>_Sub_<subcommand>_Flag_<flag>_Help="description"`

`ArgParse_<command>_Sub_<subcommand>_Flag_<flag>_Usage="usage"`

### Available usage types :

- `switch`

  Boolean-style flag. Sets its value to `1`.

- `input-value`

  Accepts a value as the next argument.

- `input-file`

  Accepts a file path as the next argument. Does not check whether the file exists.

- `input-file-exist`

  Accepts a file path as the next argument. Checks whether the path is an existing regular file.

> Note : usage types that accept values consume the next argument.

## Parsed variables :

### Commands :

`ArgParse_<command>_Provided`

Set to `1` if the command was provided.

### Command flags :

`ArgParse_<command>_Flag_<flag>_Provided`

Set to `1` if the flag was provided.

`ArgParse_<command>_Flag_<flag>_Value`

Contains the value provided to the flag.

### Subcommands :

`ArgParse_<command>_Sub_<subcommand>_Provided`

Set to `1` if the subcommand was provided.

### Subcommand flags :

`ArgParse_<command>_Sub_<subcommand>_Flag_<flag>_Provided`

Set to `1` if the flag was provided.

`ArgParse_<command>_Sub_<subcommand>_Flag_<flag>_Value`

Contains the value provided to the flag.

> Note : `_Value` is only set for flags with a usage type that handles values, or `switch`.

## Example :

```bash
#!/bin/bash

ArgParseCommandList="install uninstall"

ArgParse_install_Help="Installs"
ArgParse_install_FlagList="force ignore output"
ArgParse_install_Flag_force_Usage="switch"
ArgParse_install_Flag_ignore_Usage="input-value"
ArgParse_install_Flag_output_Usage="input-file"

ArgParse_install_SubcommandList="packages"
ArgParse_install_Sub_packages_Help="Install a package"
ArgParse_install_Sub_packages_FlagList="name from"
ArgParse_install_Sub_packages_Flag_name_Usage="input-value"
ArgParse_install_Sub_packages_Flag_from_Usage="input-file-exist"

source ./bash-argparse "$@"

if [[ "$ArgParse_install_Provided" == 1 ]]; then
    echo "Install command selected"

    if [[ "$ArgParse_install_Flag_force_Provided" == 1 ]]; then
        echo "Force enabled"
    fi

    if [[ "$ArgParse_install_Sub_packages_Provided" == 1 ]]; then
        echo "Packages subcommand selected"
    fi
fi
```

## Help :

The parser automatically provides:

- `help`
- `--help`
- `-h`

Help is available for commands and subcommands.

## Notes :

- Configuration lists are space-separated.
- Configuration variables must be set before sourcing the parser.
- Currently, only long flags are parsed.
- Flags requiring values consume the next argument.
- Help and parsing errors may terminate the calling script because the parser uses `exit`.

