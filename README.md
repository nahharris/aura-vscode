# Aura VS Code Extension

Syntax highlighting and snippets for [Aura](https://github.com/nahharris/aura) source files and AUON data files in Visual Studio Code.

## Features

- Syntax highlighting for Aura files (`.aura`)
- Syntax highlighting for AUON files (`.auon`)
- Code snippets for common Aura and AUON constructs
- Bracket matching and auto-closing
- Comment toggling (`//` and `/* */`)
- Auto-indentation
- Folding region markers

## Installation

### From VS Code Marketplace

1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X or Cmd+Shift+X)
3. Search for "Aura"
4. Click Install

### From Source

1. Clone this repository
2. Run `vsce package` to create a `.vsix` file
3. In VS Code, run "Extensions: Install from VSIX..." from the Command Palette
4. Select the generated `.vsix` file

## Aura Snippets

| Prefix | Description |
|--------|-------------|
| `def` | Function declaration |
| `defmacro` | Macro declaration |
| `def=` | Value declaration |
| `docdef` | Documented function declaration |
| `block` | Block expression |
| `use` | Import statement |
| `calllabels` | Call with labeled trailing closures |
| `macrocall` | Macro application |
| `label` | Label expression |
| `static` | Static type marker |
| `list` | List literal |
| `tuple` | Tuple literal |
| `struct` | Struct literal |
| `dict` | Dict literal |
| `char` | Char literal |
| `variant` | Variant constructor |
| `variantstruct` | Variant constructor with struct-payload sugar |
| `region` | Folding region |

## AUON Snippets

| Prefix | Description |
|--------|-------------|
| `manifest` | `project.auon` manifest skeleton |
| `struct` | Root-omitted struct |
| `parstruct` | Wrapped struct |
| `dict` | Root-omitted dict |
| `list` | List |
| `tuple` | Tuple |
| `variant` | Variant without payload |
| `variant1` | Variant with one payload value |
| `char` | Char |

## Supported Aura Syntax

- Top-level declarations: `def`, `defmacro`, `use`
- Attributes and static syntax: `doc[...]`, `static`, `_`
- Calls and macro application: static args, labeled trailing closures, `macro_name node`, `macro_name[args] node`
- Literals: integers, floats, chars, strings, dot variants, tuples, structs, lists, dicts
- Struct-payload variants: `.err(message = "oops", code = 500)`
- Aliases: `true`, `false`, `null`
- Comments: line (`//`) and block (`/* */`)
- Special: label expressions (`label[.name] { ... }`)

## Supported AUON Syntax

- One value per `.auon` file
- Primitive values: ints, floats, strings, chars
- Compound values: tuples, structs, lists, dicts
- Variants: `.ok`, `.err("bad")`
- Aliases: `true`, `false`, `null`
- Root wrapper omission for list, struct, and dict documents
- Comments: line (`//`) and block (`/* */`)

## License

MIT
