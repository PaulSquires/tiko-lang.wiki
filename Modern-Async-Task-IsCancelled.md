[Home](Home) › [Async and Await](Category-Async-Await) › **Task.IsCancelled**

# Task.IsCancelled

Returns true once a task has been cancelled and destroyed.

## Syntax

```freebasic
dim as boolean gone = t.IsCancelled( )
```

## Notes

- True after [Cancel](Modern-Async-Task-Cancel) took effect, or when the task was cancelled because something it awaited was. A running task that is only marked is not cancelled yet.
- A task is done, cancelled, or still pending: [IsDone](Modern-Async-Task-IsDone) and `IsCancelled` are never both true.
- Inside the task itself, use [async.IsCancelled](Modern-Async-IsCancelled).

## Examples

```freebasic
#import "std/async"

async function Slow( byval n as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return n
end function

async sub Main( )
    dim as async.Task( of int32 ) a = async.Start( Slow( 1, 1000 ) )
    dim as async.Task( of int32 ) b = async.Start( Slow( 2, 10 ) )
    await async.Delay( 50 )
    a.Cancel( )
    print a.IsCancelled( ), a.IsDone( )
    print b.IsCancelled( ), b.IsDone( )
end sub

async.RunSub( Main( ) )
```

Output:

```
true           false
false         true
```

## See Also

- [Task.Cancel](Modern-Async-Task-Cancel)
- [Outcome](Modern-Async-Outcome)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
