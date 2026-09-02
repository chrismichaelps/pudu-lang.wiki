<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Pudu

Pudu is a statically typed, expression-oriented programming language with explicit control,
recoverable failure as values, exhaustive matching, traits, deterministic evaluation, and a
standard library written in Pudu.

Status: pre-release. The current compiler checks and interprets programs. Native code generation,
package management, and a stable compatibility promise are not implemented.

This wiki documents behavior present on the `dev` branch. The versioned engineering specification
remains in the repository [`wiki/`](https://github.com/chrismichaelps/pudu-lang/tree/dev/wiki).

## Reading the book

The chapters follow the order in which the language rules depend on one another. New readers
should begin with [Getting Started](Getting-Started), then continue through Parts I–IV. Experienced
readers can use the [Reference Index](Reference-Index) as the compact entry point.

### Part I — Programs and values

1. [Getting Started](Getting-Started)
2. [Modules And Imports](Modules-And-Imports)
3. [Values, Bindings, And Blocks](Values-Bindings-And-Blocks)
4. [Types And Inference](Types-And-Inference)
5. [Records, Sums, And Tuples](Records-Sums-And-Tuples)

### Part II — Computation

6. [Functions, Generics, And Traits](Functions-Generics-And-Traits)
7. [Pattern Language](Pattern-Language)
8. [Control Flow And Patterns](Control-Flow-And-Patterns)
9. [Iteration And Loops](Iteration-And-Loops)
10. [Failure And Propagation](Failure-And-Propagation)

### Part III — Data

11. [Numbers And Collections](Numbers-And-Collections)
12. [Sets, Maps, And Sequences](Sets-Maps-And-Sequences)
13. [Keyed Structures](Keyed-Structures)
14. [Trees And Hierarchies](Trees-And-Hierarchies)
15. [Standard Library](Standard-Library)
16. [Output, Formatting, And Testing](Output-Formatting-And-Testing)

### Part IV — Execution boundaries

17. [Tasks And Scopes](Tasks-And-Scopes)
18. [Compile-Time Evaluation](Compile-Time-Evaluation)
19. [Typed Macros](Typed-Macros)
20. [References And Unsafe](References-And-Unsafe)

### Part V — Tools and implementation

21. [CLI, REPL, And Documentation](CLI-REPL-And-Documentation)
22. [Language Server And VS Code](Language-Server-And-VS-Code)
23. [Diagnostics And Formatting](Diagnostics-And-Formatting)
24. [Implementation Status](Implementation-Status)

The [Worked Programs](Worked-Programs) appendix collects complete modules checked against the
current compiler.

## Design boundary

Pudu uses one compiler pipeline for checking, execution, the REPL, documentation, and editor
answers. The interpreter is currently the only execution backend. Each chapter distinguishes a
language rule from the present implementation boundary; planned native compilation and ownership
work is not written as completed behavior.

## Repository

- [Source](https://github.com/chrismichaelps/pudu-lang)
- [Grammar](https://github.com/chrismichaelps/pudu-lang/blob/dev/wiki/grammar/pudu.md)
- [Semantic system](https://github.com/chrismichaelps/pudu-lang/blob/dev/wiki/architecture/SEMANTICS.md)
- [Standard-library source](https://github.com/chrismichaelps/pudu-lang/tree/dev/lib/Std)
- [Contributing](https://github.com/chrismichaelps/pudu-lang/blob/dev/CONTRIBUTING.md)
