[Home](Home) › [Async and Await](Category-Async-Await) › **Task.IsDone**

# Task.IsDone

Returns true once a task has finished with a value; false while pending or if cancelled.

## Syntax

```freebasic
dim as boolean done = t.IsDone( )
```

## Notes

- A snapshot: it does not wait. A cancelled task is not done; see [IsCancelled](Modern-Async-Task-IsCancelled).
- False for a default-constructed handle with no task.

## Examples

```freebasic
#import "std/async"

async function Slow( byval n as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return n
end function

async sub Main( )
    dim as async.Task( of int32 ) t = async.Start( Slow( 5, 30 ) )
    print t.IsDone( )
    await async.Delay( 100 )
    print t.IsDone( ), t.Result( )
end sub

async.RunSub( Main( ) )
```

Output:

```
false
true           5
```

## See Also

- [Task.Result](Modern-Async-Task-Result)
- [Task.IsCancelled](Modern-Async-Task-IsCancelled)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
