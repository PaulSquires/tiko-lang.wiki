[Home](Home) › [Array](Category-Array) › [Array Container](Category-Array) › **Push**

# Push

Adds a value at the end, growing the array as needed.

## Syntax

```freebasic
Push( byval v as T )
```

## Notes

- amortised O(1)
- `v` is taken by value and moved into place, so the only copy is the one that makes the argument. `Push( MakeThing( ) )` and `Push( move( x ) )` copy nothing; `Push( x )` copies `x`, which stays usable. See [Move Semantics](Category-Move-Semantics).

## Examples

```freebasic
#import "std/containers"
using containers

dim v as Array( of int32 )

'' Amortised O(1): the storage doubles rather than reallocating per push,
'' which is what the `redim preserve` append idiom gets wrong
for i as int32 = 1 to 5
    v.Push( i * i )
next

print v.Count            '' 5
print v[ 4 ]             '' 25
```

Moving a value in instead of copying it:

```freebasic
#import "std/containers"
using containers

type Rec
    name as ustring
    n as int32
end type

dim recs as Array( of Rec )
dim r as Rec
r.name = "first" : r.n = 1

recs.Push( r )           '' copies r -- r is unchanged
recs.Push( move( r ) )   '' no copy -- r is left empty
print recs.Count; " "; recs[ 1 ].name; " ["; r.name; "]"     '' 2 first []
```

---

**Library:** [Array Container](Category-Array)  
**Category:** [Array](Category-Array)  
**Documented under:** Members
