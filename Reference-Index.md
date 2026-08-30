# Pudu Language Reference

Status: current `dev` implementation. “Interpreter” means the checked program executes through the
Pudu evaluator. Native output is not implemented.

| Surface | Shape | Status | Detail |
| --- | --- | --- | --- |
| Module | `module App.Main` | Check and interpreter | [Modules And Imports](Modules-And-Imports) |
| Import | `import Std.Text as Text` | Check and interpreter | [Modules And Imports](Modules-And-Imports) |
| Selective import | `import Std.Option {map, unwrapOr}` | Check and interpreter | [Modules And Imports](Modules-And-Imports) |
| Immutable binding | `let name = value` | Check and interpreter | [Language Surface](Language-Surface) |
| Mutable binding | `var count = 0` | Check and interpreter | [Language Surface](Language-Surface) |
| Refutable binding | `let Some(x) = value else { return 0 }` | Check and interpreter | [Control Flow And Patterns](Control-Flow-And-Patterns) |
| Function | `fn add(a: Int, b: Int) -> Int` | Check and interpreter | [Functions Generics And Traits](Functions-Generics-And-Traits) |
| Async function | `async fn load() -> Result[Str, Str]` | Check and interpreter | [Language Surface](Language-Surface) |
| Function value | `fn(Int) -> Int` | Check and interpreter | [Types And Inference](Types-And-Inference) |
| Record | `type Point = { x: Int, y: Int }` | Check and interpreter | [Types And Inference](Types-And-Inference) |
| Sum type | `type Shape = Circle(Int) | Empty` | Check and interpreter | [Types And Inference](Types-And-Inference) |
| Generic declaration | `type Box[T] = { value: T }` | Check and interpreter | [Functions Generics And Traits](Functions-Generics-And-Traits) |
| Trait and implementation | `impl Show for Item` | Check and interpreter | [Functions Generics And Traits](Functions-Generics-And-Traits) |
| Dynamic trait value | `dynamic Trait` | Check and interpreter | [Functions Generics And Traits](Functions-Generics-And-Traits) |
| Match | `match value { case ... }` | Exhaustiveness check and interpreter | [Control Flow And Patterns](Control-Flow-And-Patterns) |
| Pattern condition | `if let Some(x) = value` | Check and interpreter | [Control Flow And Patterns](Control-Flow-And-Patterns) |
| Pattern loop | `while let Some(x) = next()` | Check and interpreter | [Control Flow And Patterns](Control-Flow-And-Patterns) |
| Failure propagation | `operation()?` | `Result` and `Option` | [Failure And Propagation](Failure-And-Propagation) |
| Iteration | `for item in value` | Built-ins and `Std.Iter.Sequence` | [Numbers And Collections](Numbers-And-Collections) |
| Exact decimal | `1.50d` | Check and interpreter | [Numbers And Collections](Numbers-And-Collections) |
| Compile-time function | `comptime fn` | Restricted evaluator | [Concurrency Compile Time And Unsafe](Concurrency-Compile-Time-And-Unsafe) |
| Typed macro | `macro name(x: expr)` | Hygienic expansion | [Concurrency Compile Time And Unsafe](Concurrency-Compile-Time-And-Unsafe) |
| Unsafe capability region | `unsafe(raw) { ... }` | Capability checking; FFI syntax incomplete | [Concurrency Compile Time And Unsafe](Concurrency-Compile-Time-And-Unsafe) |
| Formatter | `pudu fmt --check` | Implemented | [Diagnostics And Formatting](Diagnostics-And-Formatting) |
| Language server | `pudu lsp` | Implemented narrow LSP | [Language Server And VS Code](Language-Server-And-VS-Code) |
| Native backend | — | Not implemented | [Implementation Status](Implementation-Status) |
| Package manager | — | Not implemented | [Implementation Status](Implementation-Status) |

## Authoritative sources

- [Pudu grammar](https://github.com/chrismichaelps/pudu-lang/blob/dev/wiki/grammar/pudu.md)
- [Semantic system](https://github.com/chrismichaelps/pudu-lang/blob/dev/wiki/architecture/SEMANTICS.md)
- [Compiler tests](https://github.com/chrismichaelps/pudu-lang/tree/dev/test)
- [End-to-end fixtures](https://github.com/chrismichaelps/pudu-lang/tree/dev/test-fixtures)
