[Home](Home) › [Async and Await](Category-Async-Await) › **TaskGroup.JoinAll**

# TaskGroup.JoinAll

Returns a task that waits for every child, in the order started.

## Syntax

```freebasic
await g.JoinAll( )
```

## Notes

- An async method: `await g.JoinAll( )` waits until every child started so far is done. Then each child's [Result](Modern-Async-Task-Result) can be read.
- A cancelled child cancels the join, and so the task awaiting it. To see each child settle, cancelled or not, walk the group instead: [GetAsyncIterator](Modern-Async-TaskGroup-GetAsyncIterator).
- The join borrows the group, which must outlive it: await it where it is made.

## Examples

```freebasic
#import "std/async"

async function Square( byval n as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return n * n
end function

async sub Main( )
    dim as async.TaskGroup( of int32 ) g
    g.Start( Square( 3, 30 ) )
    g.Start( Square( 4, 10 ) )
    g.Start( Square( 5, 20 ) )
    await g.JoinAll( )
    dim as int32 total = 0
    for i as int32 = 0 to g.Count( ) - 1
        total += g.Item( i ).Result( )
    next
    print total
end sub

async.RunSub( Main( ) )
```

Output:

```
 50
```

## See Also

- [TaskGroup](Modern-Async-TaskGroup)
- [WhenAll](Modern-Async-WhenAll)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
