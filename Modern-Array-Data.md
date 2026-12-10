[Home](Home) › [Array](Category-Array) › [Array Container](Category-Array) › **Data**

# Data

Returns a pointer to the first storage slot, or a null pointer when nothing is reserved.

## Syntax

```freebasic
Data( ) as T ptr
```

## Notes

- O(1)
- The pointer reaches every reserved slot, including those past `Count`; nothing checks the index.
- It is valid only until the next call that changes the capacity: [Push](Modern-Array-Push), [Insert](Modern-Array-Insert), [Reserve](Modern-Array-Reserve), [Shrink](Modern-Array-Shrink).
- For handing the elements to C, and for loops that index without the `Count` check. Commit slots filled through it with [SetCount](Modern-Array-SetCount).

## Examples

```freebasic
#import "std/containers"
using containers

dim v as Array( of int32 )
print iif( v.Data( ) = 0, "none", "some" )     '' none -- nothing reserved yet

'' Fill the reserved slots through the pointer, then commit them with SetCount
v.Reserve( 4 )
dim p as int32 ptr = v.Data( )
for i as int32 = 0 to 3
    p[ i ] = i * i
next
v.SetCount( 4 )
print v[ 3 ]             '' 9

'' The pointer is valid only until the capacity changes
v.Push( 16 )
p = v.Data( )            '' fetch it again after anything that may grow the array
print p[ 4 ]             '' 16
```

---

**Library:** [Array Container](Category-Array)  
**Category:** [Array](Category-Array)  
**Documented under:** Members
