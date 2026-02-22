# Aura VS Code Extension

Syntax highlighting and snippets for the [Aura](https://github.com/nahharris/aura) programming language in Visual Studio Code.

## Features

- Syntax highlighting for Aura files (`.aura`)
- Code snippets for common constructs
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

## Snippets

| Prefix | Description |
|--------|-------------|
| `defn` | Function declaration |
| `defmacro` | Macro declaration |
| `let` | Mutable binding |
| `const` | Immutable binding |
| `block` | Block expression |
| `enum` | Enum type definition |
| `union` | Union type definition |
| `struct` | Struct type definition |
| `use` | Import statement |
| `pub` | Public declaration |
| `list` | List literal |
| `tuple` | Tuple literal |
| `atom` | Atom literal |
| `variant` | Variant constructor |
| `region` | Folding region |

## Supported Syntax

- Keywords: `let`, `const`, `def`, `defn`, `defmacro`, `pub`, `use`, `enum`, `union`, `interface`, `Func`
- Literals: integers, floats, booleans, `null`, strings with interpolation
- Operators: arithmetic, comparison, logical, range (`..`), safe navigation (`?.`), elvis (`?:`), force unwrap (`!!`)
- Comments: line (`//`) and block (`/* */`)
- Special: atoms (`'name`), variant constructors (`.Name`)

## License

MIT
