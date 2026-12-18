[Home](Home) › [Async and Await](Category-Async-Await) › **LoopCount**

# LoopCount

Returns how many loops RunLoops( 0, ... ) runs: one per hardware thread.

## Syntax

```freebasic
dim as int32 n = async.LoopCount( )
```

## Notes

- The number of hardware threads, at least 1.
- Needs `-mt`, as [RunLoops](Modern-Async-RunLoops) does.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#include once "fbatomic.bi"
using FB

dim shared as Atomic( of int32 ) started

async function Entry( byval index as int32 ) as int32
    started.FetchAdd( 1 )
    return 0
end function

dim as int32 n = async.LoopCount( )
print "at least one: "; cbool( n >= 1 )
discard async.RunLoops( 0, @Entry )
print "one loop each: "; cbool( started.Load( ) = n )
```

Output:

```
at least one: true
one loop each: true
```

## See Also

- [RunLoops](Modern-Async-RunLoops)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
