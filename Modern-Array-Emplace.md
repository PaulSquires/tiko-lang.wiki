[Home](Home) › [Array](Category-Array) › [Array Container](Category-Array) › **Emplace**

# Emplace

Adds a default element at the end and returns a reference to fill it in place.

## Syntax

```freebasic
Emplace( ) byref as T
```

## Notes

- amortised O(1)
- The new element is built where it sits, so nothing is made elsewhere and copied or moved in. Fill it through the reference: `with a.Emplace( )`, `a.Emplace( ).name = x`, or `a.Emplace( ) = v`.
- It takes no constructor arguments: the element starts as `T`'s default, and you set its fields afterwards.
- The reference is valid only until the next call that changes the capacity: [Push](Modern-Array-Push), [Insert](Modern-Array-Insert), [Reserve](Modern-Array-Reserve), [Shrink](Modern-Array-Shrink), or another `Emplace` that grows the array. Do not keep it.
- Unlike [SetCount](Modern-Array-SetCount), it grows the array when it is full.

## Examples

```freebasic
#import "std/containers"
using containers

type Rec
    name as ustring
    n as int32
end type

dim recs as Array( of Rec )

'' Fill each new element where it sits: nothing is built elsewhere and copied in
for i as int32 = 1 to 3
    with recs.Emplace( )
        .name = "rec" & i
        .n = i * 10
    end with
next
recs.Emplace( ).name = "last"           '' one field, the rest left at their defaults
print recs.Count; " "; recs[ 2 ].name; recs[ 2 ].n; " "; recs[ 3 ].name; recs[ 3 ].n     '' 4 rec3 30 last 0

dim nums as Array( of int32 )
nums.Emplace( ) = 7                     '' any T: the reference can be assigned through
print nums[ 0 ]                         '' 7
```

---

**Library:** [Array Container](Category-Array)  
**Category:** [Array](Category-Array)  
**Documented under:** Members
