# Csound Syntax Highlighting for Sublime Text

A comprehensive syntax definition for **Csound** in Sublime Text 4, with full support for Csound 7 (and backward compatibility with Csound 6).

## Features

This extension provides complete syntax highlighting for Csound, including:

- **Orchestra Code** — Complete highlighting for instrument definitions, opcodes, user-defined opcodes, and signal processing code
- **Score Syntax** — Full support for score statements (i, f, a, b, c, d, e, m, n, q, r, s, t, v, x, y) with proper context awareness
- **CSD Format** — Support for CSD XML-like tags (`<CsoundSynthesizer>`, `<CsInstruments>`, `<CsScore>`, `<CsOptions>`, etc.)
- **Comprehensive Opcode List** — All Csound 7 built-in opcodes with type annotation support (e.g., `oscil:a`)
- **Type System** — Proper highlighting for Csound's type prefixes (i, k, a, S, f, g, p, t, w, z)
- **Global Variables** — Recognition of Csound configuration variables (sr, kr, ksmps, nchnls, etc.)
- **Comments** — Support for both `//` and `;` style comments, plus score-specific `c` comments
- **Preprocessor Directives** — `#define`, `#include`, `#ifdef`, `#ifndef`, `#else`, `#endif`, and macro invocation (`$MACRO`)
- **Numbers & Strings** — Proper highlighting for hex, float, and integer literals; double-quoted strings; and verbatim strings (`{{ }}`)
- **Operators** — Complete operator support (arithmetic, comparison, logical, bitwise, assignment)
- **Command-line Options** — Full syntax highlighting for `<CsOptions>` section with support for short flags, long flags, and extended options

## Supported File Extensions

The extension automatically recognizes and highlights these Csound file types:

- `.csd` — Csound document (complete CSD format)
- `.orc` — Orchestra file
- `.sco` — Score file
- `.udo` — User-defined opcode file

## Installation

1. Clone this repository to your Sublime Text `Packages` directory:
   - **Windows:** `%AppData%\Sublime Text\Packages\`
   - **macOS:** `~/Library/Application Support/Sublime Text/Packages/`
   - **Linux:** `~/.config/sublime-text/Packages/`

```bash
git clone https://github.com/nandos/sublime-text-csound.git Csound
```

2. Restart Sublime Text

## Usage

Once installed, Csound syntax highlighting will automatically activate for `.csd`, `.orc`, `.sco`, and `.udo` files.

### Setting Syntax Manually

If you want to manually set the syntax for a file:

1. Click the syntax selector in the bottom-right corner of Sublime Text
2. Search for "Csound" and select it
3. Alternatively, use the Command Palette and select **Set Syntax: Csound**

### Example: Hello World in Csound

```csound
<CsoundSynthesizer>
<CsOptions>
-odac     
</CsOptions>
<CsInstruments>

maxamp@global:i = 0dbfs / 5

instr 1
  freq:i = 444
  ramp:k = linseg(maxamp,p3,0)
  sound:a = poscil(ramp,freq)
  outall(sound)
endin
</CsInstruments>
<CsScore>
i 1  0 2 
e
</CsScore>
</CsoundSynthesizer>

```

Example taken from https://csound.com/manual/intro/whats-new-in-csound-7/

## What to Expect

### Syntax Highlighting

- **Keywords** are highlighted in distinct colors (flow control, instrument/opcode definitions)
- **Opcodes** are recognized and highlighted as built-in functions
- **Variables** are colored based on their type prefix (i-rate, k-rate, a-rate, etc.)
- **Numbers** distinguish between integers, floats, and hexadecimal values
- **Strings** support escape sequences and format specifiers
- **Comments** are properly styled
- **XML tags** in CSD files are recognized with appropriate scoping

### IntelliSense & Navigation

While this syntax definition provides comprehensive syntax highlighting, for additional features like:
- Opcode autocompletion
- Opcode documentation lookup
- Debugging support

See the Csound documentation or consider using an IDE with built-in Csound support (e.g., CsoundQt).

## Scope Naming Convention

This grammar follows TextMate/Sublime scope naming conventions for compatibility with color schemes:

- `source.csound` — Main language scope
- `keyword.control.csound` — Control flow keywords
- `keyword.declaration.csound` — Declaration keywords (instr, opcode)
- `support.function.opcode.csound` — Built-in opcodes
- `variable.language.pfield.csound` — P-fields (p1, p2, etc.)
- `storage.type.csound` — Type indicators
- `comment.*` — Comments
- `string.quoted.*` — Strings

## Compatibility

- **Sublime Text 4** (recommended)
- **Sublime Text 3** (should work, but not actively tested)
- **Csound 7** (primary target)
- **Csound 6** (backward compatible)

## Troubleshooting

### Syntax not recognized

- Make sure the file extension is `.csd`, `.orc`, `.sco`, or `.udo`
- You can manually set the syntax via the Command Palette

### Colors look wrong

- This depends on your color scheme. Ensure you're using a color scheme that properly defines scopes for code highlighting
- Popular color schemes like "Monokai", "Dracula", and "One Dark" should work well

### Missing opcodes

- This grammar includes all Csound 7 opcodes. If you find one missing, please report an issue

## Contributing

Found an issue or want to improve the syntax definition? Contributions are welcome!

- Report issues on [GitHub Issues](https://github.com/Nandos0804/sublime-text-csound/issues)
- Submit pull requests with improvements

## License

This syntax definition is provided as-is. Please check the LICENSE file for details.

## Resources

- [Official Csound Website](https://csound.com/)
- [CsoundQt IDE](https://csoundqt.github.io/)

---

**Happy composing with Csound!** 🎵
