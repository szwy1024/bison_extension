# Bison/Yacc C++ Syntax Support

A modern, highly accurate syntax highlighting extension for Bison/Yacc (`.y`, `.yy`) files in Visual Studio Code.

This extension is specifically engineered for modern compiler construction projects using C++ skeletons (e.g., `%skeleton "lalr1.cc"`). It intelligently handles Bison's complex multi-section structure, seamlessly injecting native C++ highlighting exactly where you need it.

## Features

- **Modern Directive Recognition:** Full support for modern Bison declarations including `%skeleton`, `%define`, `%code requires`, and parameterized types (`<std::string>`, `<int>`).
- **Smart Section Parsing:** Accurately distinguishes between the declarations section, the grammar rules section, and the user C++ epilogue using a robust nested state machine for the `%%` delimiters.
- **Native C++ Injection:** Any code written inside `%code { ... }` blocks, semantic action blocks `{ ... }`, and the final epilogue section is parsed using VS Code's native C++ engine. This ensures your C++ code looks perfectly native, matching your active color theme flawlessly.
- **Bison Magic Variables:** Specially highlights Bison pseudo-variables like `$$`, `$1`, and `$3` within semantic actions to distinguish them from standard C++ variables.
- **Grammar Tree Clarity:** Clearly visually separates Left-Hand Side (LHS) non-terminals from Right-Hand Side (RHS) symbols in your grammar rules.

## Usage

Simply open any `.y` or `.yy` file. The extension will automatically activate and provide syntax highlighting. No additional configuration is required.

## Target Audience

Optimized for developers and students working on compiler design, specifically those targeting C++ parsers with modern Bison features. 

## Known Issues

Currently heavily optimized for C++ generation. Using this extension for Bison files targeting pure C or Java might result in C++ specific keywords being highlighted in user-action blocks.

## Release Notes

### 0.0.1
- Initial release.
- Added foundational TextMate grammar for modern Bison/Yacc.
- Implemented nested state logic for precise `%%` boundary detection.
- Added native C++ scope injection for `%code` blocks and semantic actions.