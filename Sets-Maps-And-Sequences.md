# Sets, Maps, And Sequences

Arrays preserve position, maps associate keys with values, and sets represent membership without
duplicates. Choosing among them is a semantic decision: the type should state what observations a
caller is allowed to depend on.

## Constructing values

```pudu
let queue = ["compile", "test", "publish"]
let ports = mapOf([("http", 80), ("https", 443)])
let capabilities = setOf(["read", "write", "read"])
```

`queue` keeps all three positions. `ports` associates each key with a value. `capabilities`
contains two distinct members; repeated input does not create repeated membership.

Empty map and set literals need type context because their element types cannot be recovered from
an empty array alone. The standard modules provide generic constructors when the context belongs
at the call site.

```pudu
import Std.Map as Map
import Std.Set as Set

let names: Set[Str] = Set.empty()
let counts: Map[Str, Int] = Map.empty()
```

## Sets state predicates directly

Set code is clearest when written in the vocabulary of membership and algebra.

```pudu
import Std.Set as Set

fn mayDeploy(granted: Set[Str]) -> Bool {
  let required = setOf(["build", "publish"])
  Set.isSubsetOf(&required, &granted)
}
```

The standard set module includes `isEmpty`, `equals`, `intersects`, subset and superset tests,
bulk insertion and removal, filtering, mapping, union, intersection, difference, and symmetric
difference. `isSupersetOf(left, right)` is defined as `isSubsetOf(right, left)`, preserving one
source of truth for the relation.

Prefer `contains` or a set predicate to a hand-written loop with an early Boolean flag. The direct
operation records intent and lets the implementation select the appropriate representation.

## Maps preserve association

A map iteration yields `(K, V)`, so the relationship between a key and its value remains explicit.

```pudu
fn total(scores: Map[Str, Int]) -> Int {
  var out = 0
  for (_, score) in scores { out = out + score }
  out
}
```

Use `get` when absence is ordinary and pattern-match its `Option` result. Use the module's
transformation and partition operations when producing another map; converting to parallel key
and value arrays creates an index relationship that the type no longer protects.

## Arrays own sequence order

Arrays are the appropriate result when position or sorted order is observable. The `Std.List`
module supplies transformation, folding, searching, slicing, grouping, zipping, and sorting
operations over arrays. Methods cover the small built-in core; module functions carry the broader
algorithm vocabulary.

## Lazy sequences

`Std.Iter` separates a source from its consumption. `map`, `filter`, `take`, `drop`, `zip`, and
related adapters construct sequence descriptions; consumers such as collection or folding request
elements through `Sequence.advance`.

This distinction matters when a pipeline can stop early. An eager intermediate array performs all
upstream work and retains all intermediate values. A lazy sequence asks only for the elements the
consumer reaches.

## Present performance model

The shipped set and map values are interpreter data structures. Recent set operations avoid
avoidable source-level scans—for example, `any` stops at the first match and `isEmpty` does not
count every element. A set does not yet carry its own count, so `size` is not the constant-time
operation expected from a future purpose-built representation. The implementation status is
documented here so programs do not mistake an interface guarantee for a current complexity
guarantee.

## Related

- [Numbers And Collections](Numbers-And-Collections)
- [Iteration And Loops](Iteration-And-Loops)
- [Standard Library](Standard-Library)
