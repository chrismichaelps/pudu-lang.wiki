<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Trees And Hierarchies

```pudu
type Tree[T] = { value: T, children: Array[Tree[T]] }
type Forest[T] = Array[Tree[T]]
```

Status: `Std.Tree` ships with the compiler and is checked and interpreted. Children retain the
order supplied by the caller.

A tree is one value with zero or more trees beneath it. A leaf is not a second representation; it
is a node whose `children` array is empty. A forest is a sequence of trees with no distinguished
root.

## Construction

```pudu
import Std.Tree as Tree

let plan = Tree.node("release", &[
  Tree.leaf("compile"),
  Tree.node("verify", &[Tree.leaf("unit"), Tree.leaf("smoke")]),
  Tree.leaf("publish")
])
```

`size` counts the root. `height` counts nodes on the longest root-to-leaf path, so a leaf has size
1 and height 1. `degree` counts only direct children.

## Traversal order

The module names each observation instead of exposing one ambiguous `walk`:

| Function | Order for `plan` |
| --- | --- |
| `preorder` | release, compile, verify, unit, smoke, publish |
| `postorder` | compile, unit, smoke, verify, publish, release |
| `breadthFirst` | release, compile, verify, publish, unit, smoke |
| `levels` | one array per depth |

All traversals preserve sibling order. `leaves` returns only nodes with no children.

## Paths

A path is an array of child indexes from the root. The root path is `[]`; `[1, 0]` means the second
child, then its first child.

```pudu
Tree.pathTo(&plan, fn(value: Str) -> Bool => value == "unit")  // Some([1, 0])
Tree.at(&plan, &[1, 0])                                       // Some(Tree.leaf("unit"))
```

`pathTo` and `at` are inverses for a path returned by the search. `trailTo` returns the values on
the route instead. Missing paths and searches return `None`; there is no sentinel node.

## Transforming shape

`map` changes every value and preserves the tree's shape. `mapWithPath` also receives the current
path. `flatMap` replaces each value with a tree and grafts the original transformed children below
that replacement.

Failure-bearing forms name their carrier explicitly:

- `mapResult` and `sequenceResult` stop at the first `Err`.
- `mapOption` and `sequenceOption` stop at the first `None`.
- `prune` removes a rejected node with its entire subtree; rejecting the root returns `None`.

The standard library also defines `Std.Mappable` for `Tree`, so a function bounded by
`Mappable[F[_]]` can preserve the container constructor without naming `Tree` itself.

## Growing trees

`unfold` repeatedly turns a seed into a value and child seeds. Pudu is strict: an expansion that
never reaches an empty child list does not terminate. `unfoldTo` makes the depth bound explicit;
depth 1 produces a leaf and every tree still has a root.

## Related

- [Functions Generics And Traits](Functions-Generics-And-Traits)
- [Keyed Structures](Keyed-Structures)
- [Standard Library](Standard-Library)
- [Iteration And Loops](Iteration-And-Loops)
