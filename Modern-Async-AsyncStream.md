[Home](Home) › [Async and Await](Category-Async-Await) › **AsyncStream**

# AsyncStream

Holds an async generator's elements, produced one at a time as for each await asks.

## Syntax

```freebasic
async generator function Name( byval p as T, ... ) as E
dim as async.AsyncStream( of E ) s = Name( args )
for each await v in s
    ...
next
```

## Notes

- An `async generator function` both `await`s and `yield`s. Calling it runs nothing and gives an `async.AsyncStream( of E )`.
- **The body runs only when the walk asks for the next element**, on the walker's loop: up to its next `yield`, its end, or its next real wait. Nothing runs ahead.
- **Leaving the walk early** (`exit for`, `return`, the walker cancelled) destroys the body where it stands: its destructors and `defer`s run. A stream also kept in a variable keeps its body until that last handle goes.
- A stream is **walked once**. Copies share it; a second walk goes on from where the first stopped. Two walks from different loops are runtime error 1.
- `IsDone( )` is true once the body has ended or been cancelled. The walk itself is [GetAsyncIterator](Modern-Async-AsyncStream-GetAsyncIterator).
- `for each await` is allowed only in an async procedure (TKO1410), and takes one name, by value.

## Examples

```freebasic
#import "std/async"

async generator function Countdown( byval n as int32, byval ms as int32 ) as int32
    defer print "countdown cleaned up"
    for i as int32 = n to 1 step -1
        await async.Delay( ms )
        yield i
    next
end function

async sub Main( )
    for each await t in Countdown( 3, 10 )
        print t
    next

    for each await t in Countdown( 10, 10 )
        print t
        if t = 9 then exit for           '' the body is destroyed where it stands
    next
    print "after the walk"
end sub

async.RunSub( Main( ) )
```

Output:

```
 3
 2
 1
countdown cleaned up
 10
 9
countdown cleaned up
after the walk
```

## See Also

- [AsyncStream.GetAsyncIterator](Modern-Async-AsyncStream-GetAsyncIterator)
- [ReadLines](Modern-Aio-ReadLines)
- [AsyncResponse.Body](Modern-Http-AsyncResponse-Body)
- [Async and Await](Category-Async-Await#async-streams)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
