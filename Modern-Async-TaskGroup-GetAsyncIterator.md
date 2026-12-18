[Home](Home) › [Async and Await](Category-Async-Await) › **TaskGroup.GetAsyncIterator**

# TaskGroup.GetAsyncIterator

Returns the walk that for each await uses to give each child as it settles.

## Syntax

```freebasic
for each await t in g
    ...
next
```

## Notes

- `for each await` calls it: each child is given **as it settles**. Children done already come first, in the order started; then each as it finishes.
- A cancelled child is given too: read it with [Outcome](Modern-Async-Outcome), not `Result`.
- The walk ends once every child started before it got there has been given.
- It borrows the group, which must outlive it. While it waits, no other task may await a child it has not given yet (one awaiter per task, runtime error 1).
- The element type is the child's task type: `async.Task( of T )`, or the plain `async.Task` for a plain `TaskGroup`.

## Examples

```freebasic
#import "std/async"
#import "std/outcome"
using outcome

async function Work( byval id as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return id * 10
end function

async sub Main( )
    dim as async.TaskGroup( of int32 ) g
    g.Start( Work( 1, 60 ) )
    g.Start( Work( 2, 20 ) )
    g.Start( Work( 3, 5000 ) )
    g.Item( 2 ).Cancel( )
    for each await t in g
        dim as Optional( of int32 ) o = await async.Outcome( t )
        if o.HasValue( ) then print "done"; o.Value( ) else print "cancelled"
    next
end sub

async.RunSub( Main( ) )
```

Output:

```
cancelled
done 20
done 10
```

## See Also

- [TaskGroup](Modern-Async-TaskGroup)
- [AsyncStream](Modern-Async-AsyncStream)
- [Async and Await](Category-Async-Await#async-streams)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
