[Home](Home) › [Async and Await](Category-Async-Await) › **TaskGroup.Item**

# TaskGroup.Item

Returns a handle to the child at an index, counting from 0 in the order started.

## Syntax

```freebasic
dim as async.Task( of T ) t = g.Item( i )
```

## Notes

- The handle shares the child: read its [Result](Modern-Async-Task-Result), test [IsDone](Modern-Async-Task-IsDone), or [Cancel](Modern-Async-Task-Cancel) it.
- An index outside 0 to [Count](Modern-Async-TaskGroup-Count)` - 1` is a runtime error, as for an `Array`.
- On a plain `TaskGroup` it gives a plain `async.Task`.

## Examples

```freebasic
#import "std/async"
#import "std/outcome"
using outcome

async function Slow( byval n as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return n
end function

async sub Main( )
    dim as async.TaskGroup( of int32 ) g
    g.Start( Slow( 1, 10 ) )
    g.Start( Slow( 2, 5000 ) )
    await async.Delay( 50 )
    print g.Item( 0 ).IsDone( ), g.Item( 0 ).Result( )
    g.Item( 1 ).Cancel( )                '' too slow
    dim as Optional( of int32 ) o = await async.Outcome( g.Item( 1 ) )
    print o.HasValue( )
end sub

async.RunSub( Main( ) )
```

Output:

```
true            1
false
```

## See Also

- [TaskGroup.Count](Modern-Async-TaskGroup-Count)
- [Task](Modern-Async-Task)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
