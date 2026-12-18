[Home](Home) › [Async and Await](Category-Async-Await) › **WhenAll**

# WhenAll

Starts two or three tasks together and gives all their values as a tuple.

## Syntax

```freebasic
var ( a, b ) = await async.WhenAll( ta, tb )
var ( a, b, c ) = await async.WhenAll( ta, tb, tc )
```

## Notes

- Every task is started first, so they run at the same time; the whole wait takes as long as the slowest.
- The tasks may have different result types: `WhenAll( of A, B )` gives `( A, B )`.
- One task cancelled cancels the WhenAll, and so the task awaiting it. Cancelling the WhenAll cancels the tasks not yet done.
- For an `async sub`, or more than three tasks, use a [TaskGroup](Modern-Async-TaskGroup).

## Examples

```freebasic
#import "std/async"

async function Fetch( byval id as int32, byval ms as int32 ) as ustring
    await async.Delay( ms )
    return "item " & id
end function

async function Square( byval n as int32 ) as int32
    await async.Yield( )
    return n * n
end function

async sub Main( )
    dim as float64 t0 = timer( )
    var ( a, b ) = await async.WhenAll( Fetch( 1, 100 ), Fetch( 2, 100 ) )
    print a; ", "; b
    print "together: "; cbool( timer( ) - t0 < 0.19 )     '' not 200 ms, one after the other

    var ( x, y, z ) = await async.WhenAll( Square( 2 ), Square( 3 ), Fetch( 3, 5 ) )
    print x; y; " "; z
end sub

async.RunSub( Main( ) )
```

Output:

```
item 1, item 2
together: true
 4 9 item 3
```

## See Also

- [WhenAny](Modern-Async-WhenAny)
- [WithTimeout](Modern-Async-WithTimeout)
- [TaskGroup](Modern-Async-TaskGroup)
- [Async and Await](Category-Async-Await#combining-tasks)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
