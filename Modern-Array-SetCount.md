[Home](Home) › [Array](Category-Array) › [Array Container](Category-Array) › **SetCount**

# SetCount

Sets the count to n, taking in reserved slots or releasing elements past n.

## Syntax

```freebasic
SetCount( byval n as int32 )
```

## Notes

- O(n) for the elements it releases, O(1) otherwise
- `n` must be 0 to `Capacity( )`; anything else is runtime error 6.
- The slots it takes in hold whatever [Reserve](Modern-Array-Reserve) put there (a default value), or what was written through [Data](Modern-Array-Data).
- The elements it gives up are released, as [Clear](Modern-Array-Clear) releases them. A blank value is swapped in, so `T` needs no `let`.
- With `Reserve` and `[ ]`, it builds an element where it sits instead of building one elsewhere and pushing it.

## Examples

```freebasic
#import "std/containers"
using containers

type Rec
    name as ustring
    n as int32
end type

dim recs as Array( of Rec )

'' Build each element where it sits: make room, take the next slot in,
'' then fill it through [ ] -- no Rec is made elsewhere and copied in
recs.Reserve( 3 )
for i as int32 = 1 to 3
    recs.SetCount( recs.Count + 1 )
    with recs[ recs.Count - 1 ]
        .name = "rec" & i
        .n = i * 10
    end with
next
print recs.Count; " "; recs[ 2 ].name; recs[ 2 ].n     '' 3 rec3 30

'' A smaller count releases the elements it gives up, as Clear does
recs.SetCount( 1 )
print recs.Count; recs.Capacity                        '' 1 8

'' Past the capacity is runtime error 6: Reserve first
```

---

**Library:** [Array Container](Category-Array)  
**Category:** [Array](Category-Array)  
**Documented under:** Members
