[Home](Home) › [Async and Await](Category-Async-Await) › **Task.Result**

# Task.Result

Returns the value of a task that is done; runtime error 1 if it is not.

## Syntax

```freebasic
dim as T v = t.Result( )
```

## Notes

- For a task already finished: after `await`, a [JoinAll](Modern-Async-TaskGroup-JoinAll), or once [IsDone](Modern-Async-Task-IsDone) is true. It does not wait.
- Gives a copy, and may be called any number of times.
- A task not done, or cancelled, is runtime error 1. Inside a task, `await t` is the way to wait for the value.

## Examples

```freebasic
#import "std/async"

async function Slow( byval n as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return n
end function

async sub Main( )
    dim as async.Task( of int32 ) a = async.Start( Slow( 1, 10 ) )
    dim as async.Task( of int32 ) b = async.Start( Slow( 2, 30 ) )
    await b
    print a.Result( ) + b.Result( )      '' a finished first
end sub

async.RunSub( Main( ) )
```

Output:

```
 3
```

## See Also

- [Task.IsDone](Modern-Async-Task-IsDone)
- [TaskGroup.Item](Modern-Async-TaskGroup-Item)
- [Task](Modern-Async-Task)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
