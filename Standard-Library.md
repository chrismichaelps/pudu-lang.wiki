# Standard Library

```pudu
import Std.Text as Text
import Std.Option {map, unwrapOr}
```

Status: 32 source modules and 945 exported declarations on the current `dev` branch. They ship with
the compiler, resolve without a network, and are written in Pudu.

The count is a source declaration count, not a compatibility promise. Pudu is pre-release.

## Modules

| Module | Export declarations | Focus |
| --- | ---: | --- |
| `Std.Bits` | 29 | Width-aware bit operations and `Bits`. |
| `Std.Bool` | 10 | Boolean combinators and folds. |
| `Std.Char` | 29 | Character classification, case, and scalar conversion. |
| `Std.Crypto` | 8 | SHA-256, UTF-8, and constant-time comparison. |
| `Std.Decimal` | 30 | Exact decimal arithmetic, scale, conversion, and rounding. |
| `Std.Deque` | 21 | Double-ended persistent queue operations. |
| `Std.Env` | 17 | Arguments, environment, platform paths, and exit. |
| `Std.Function` | 14 | Identity, composition, flipping, and bounded repetition. |
| `Std.Graph` | 22 | Directed graphs, cycles, components, ordering, and paths. |
| `Std.Heap` | 18 | Heap construction and least-element operations. |
| `Std.Http` | 99 | HTTP data, headers, cookies, auth, negotiation, forms, and ranges. |
| `Std.Http.Message` | 11 | HTTP request/response wire parsing and rendering. |
| `Std.Io` | 28 | Files, directories, standard streams, and paths. |
| `Std.Iter` | 25 | `Sequence`, ranges, adapters, and consumers. |
| `Std.Json` | 19 | JSON values, positional decoding errors, and encoding. |
| `Std.List` | 97 | Array folds, searches, transforms, ordering, products, and windows. |
| `Std.Map` | 47 | Lookup, transforms, merges, groups, sets of keys, and inversion. |
| `Std.Math` | 27 | Generic arithmetic, powers, roots, primality, and ordering helpers. |
| `Std.NonEmpty` | 29 | Sequences that carry non-emptiness in their shape. |
| `Std.Num` | 15 | Numeric traits and generic operations. |
| `Std.Option` | 24 | Option transforms, collection, defaults, and Result bridges. |
| `Std.Order` | 27 | Ordering values, `Eq`, `Ord`, and derived comparisons. |
| `Std.Process` | 11 | Process execution, availability, status, and captured streams. |
| `Std.Random` | 14 | Reproducible generators, ranges, shuffle, sample, and identifiers. |
| `Std.Result` | 24 | Success/error transforms, collection, recovery, and defaults. |
| `Std.Set` | 39 | Membership, algebra, relations, filters, partitions, and products. |
| `Std.Show` | 12 | Value rendering, containers, padding, and tables. |
| `Std.Text` | 64 | Unicode text transforms, splits, searches, folds, and case. |
| `Std.Text.Parse` | 69 | Parser combinators, controlled backtracking, positions, and common tokens. |
| `Std.Time` | 40 | Instants, durations, dates, times, formatting, and parsing. |
| `Std.Tuple` | 10 | Projection, swapping, mapping, currying, and uncurrying. |
| `Std.Url` | 16 | URL parse/render, queries, percent encoding, and default ports. |

## Methods versus module functions

Built-in methods come from compiler-owned closed sets on `Array`, `Str`, `Map`, `Set`, and `Char`,
plus methods supplied by program `impl` blocks. Other standard-library operations are module
functions whose first argument is the value.

```pudu
text.length()
Option.unwrapOr(value, fallback)
```

This rule is mechanical. `E3033` explains a common wrong-side lookup.

## Effect boundary

Effects use prelude operations and standard wrappers for files, environment, clock, processes, and
console IO. They return recoverable carriers where the operation can fail. Compile-time evaluation
denies these effects.

## Source

The complete signatures and implementations are under
[`lib/Std`](https://github.com/chrismichaelps/pudu-lang/tree/dev/lib/Std). Use `pudu doc`,
`pudu doc --json`, or `pudu doc --html` to generate an index for the exact program graph you are
working with.

## Related

- [Numbers And Collections](Numbers-And-Collections)
- [Failure And Propagation](Failure-And-Propagation)
- [CLI REPL And Documentation](CLI-REPL-And-Documentation)

