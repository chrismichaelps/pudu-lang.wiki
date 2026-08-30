# Functions, Generics, And Traits

```pudu
trait Named {
  fn name(self: &Self) -> Str
}

impl Named for User {
  fn name(self: &User) -> Str { self.name }
}
```

Status: functions, recursion, first-class function values, defaults, generic types/functions,
trait bounds, implementations, qualified and method calls, defaults, and dynamic trait values are
checked and interpreted.

## Functions

```pudu
fn add(a: Int, b: Int = 1) -> Int { a + b }
fn apply(value: Int, transform: fn(Int) -> Int) -> Int { transform(value) }
```

Calls evaluate the callee and arguments left-to-right. Default expressions may use module
constants and earlier parameters, not caller locals or later parameters. Recursion is implemented;
tail-call optimization is not promised.

## Generics and bounds

```pudu
import Std.Order {Ord}

fn smaller[T: Ord](left: T, right: T) -> T {
  if left.before(&right) { left } else { right }
}
```

Type parameters are explicit on declarations. Multiple constraints use `+`. Explicit type
arguments use `name[Type](arguments)`; omitted arguments are inferred when constraints determine
them.

## Traits and implementations

Traits declare behavior without stored state. The orphan rule requires the current module to own
the trait or the nominal implementing type. Exact normalized duplicate heads, including
alpha-equivalent generic heads, are rejected. General unification-based overlap detection is not
implemented. Inherent methods take precedence; ambiguity among applicable visible methods requires
qualification.

```pudu
Named.name(&user)
user.name()
```

Trait defaults can call other trait methods through `Self`. Generic trait parameters and
implementation-specific associated result behavior are preserved during selection.

## Dynamic values

```pudu
fn render(value: dynamic Named) -> Str { value.name() }
```

`dynamic Trait` stores a value whose concrete type is not named at the use site and dispatches
through its checked implementation. Ordinary bounded generics remain statically selected.

## Current boundary

There is no native monomorphization or ABI yet because native code generation is not implemented.
The interpreter provides the observable trait and function behavior described here.

## Related

- [Types And Inference](Types-And-Inference)
- [Standard Library](Standard-Library)
- [Implementation Status](Implementation-Status)
