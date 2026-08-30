# Pudu

Pudu is a statically typed, expression-oriented programming language with explicit control,
recoverable failure as values, exhaustive matching, traits, deterministic evaluation, and a
standard library written in Pudu.

Status: pre-release. The current compiler checks and interprets programs. Native code generation,
package management, and a stable compatibility promise are not implemented.

This wiki documents behavior present on the `dev` branch. The versioned engineering specification
remains in the repository [`wiki/`](https://github.com/chrismichaelps/pudu-lang/tree/dev/wiki).

## Start here

| Page | Contents |
| --- | --- |
| [Getting Started](Getting-Started) | Build, install, check, run, and open the REPL. |
| [Reference Index](Reference-Index) | Implemented syntax and support status at a glance. |
| [Language Surface](Language-Surface) | Declarations, expressions, modules, and entry points. |
| [Types And Inference](Types-And-Inference) | Built-ins, records, sums, functions, references, and inference boundaries. |
| [Control Flow And Patterns](Control-Flow-And-Patterns) | `if let`, `let … else`, `while let`, loops, and exhaustive `match`. |
| [Failure And Propagation](Failure-And-Propagation) | `Result`, `Option`, postfix `?`, panic, and effects. |
| [Functions Generics And Traits](Functions-Generics-And-Traits) | Functions, defaults, constraints, implementations, and dynamic values. |
| [Numbers And Collections](Numbers-And-Collections) | Numeric widths, `Decimal`, arrays, maps, sets, and iteration. |
| [Concurrency Compile Time And Unsafe](Concurrency-Compile-Time-And-Unsafe) | Tasks, scopes, restricted evaluation, macros, and unsafe capabilities. |
| [Standard Library](Standard-Library) | The 32 shipped `Std` source modules. |
| [CLI REPL And Documentation](CLI-REPL-And-Documentation) | Compiler commands, interactive work, search, and generated docs. |
| [Language Server And VS Code](Language-Server-And-VS-Code) | Editor capabilities and installation contract. |
| [Diagnostics And Formatting](Diagnostics-And-Formatting) | Stable diagnostic families and the canonical formatter. |
| [Implementation Status](Implementation-Status) | What runs today and what does not. |

## Design boundary

Pudu uses one compiler pipeline for checking, execution, the REPL, documentation, and editor
answers. The interpreter is currently the only execution backend. The language is designed toward
safe ownership and native compilation, but this wiki does not describe planned backend work as
implemented behavior.

## Repository

- [Source](https://github.com/chrismichaelps/pudu-lang)
- [Grammar](https://github.com/chrismichaelps/pudu-lang/blob/dev/wiki/grammar/pudu.md)
- [Semantic system](https://github.com/chrismichaelps/pudu-lang/blob/dev/wiki/architecture/SEMANTICS.md)
- [Standard-library source](https://github.com/chrismichaelps/pudu-lang/tree/dev/lib/Std)
- [Contributing](https://github.com/chrismichaelps/pudu-lang/blob/dev/CONTRIBUTING.md)
