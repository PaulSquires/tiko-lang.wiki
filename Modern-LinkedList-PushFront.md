[Home](Home) › [LinkedList](Category-LinkedList) › [LinkedList](Category-LinkedList) › **PushFront**

# PushFront

Adds a value at the front of the list.

## Syntax

```freebasic
PushFront( byval v as T )
```

## Notes

- O(1)
- `v` is taken by value and moved into the new node, so `PushFront( move( x ) )` and a temporary copy nothing; `PushFront( x )` copies `x`, which stays usable. See [Move Semantics](Category-Move-Semantics).

## Examples

```freebasic
#import "std/containers"
using containers

dim q as LinkedList( of ustring )

q.PushBack( "b" )
q.PushFront( "a" )       '' O(1) at the front -- the reason this type exists,
                         '' since an Array cannot insert at 0 in constant time
print q.Front( )         '' a
print q.Count            '' 2
```

---

**Library:** [LinkedList](Category-LinkedList)  
**Category:** [LinkedList](Category-LinkedList)  
**Documented under:** Members
