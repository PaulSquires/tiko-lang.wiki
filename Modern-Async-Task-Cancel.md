[Home](Home) › [Async and Await](Category-Async-Await) › **Task.Cancel**

# Task.Cancel

Cancels a task: it is destroyed where it waits, running its destructors and defers.

## Syntax

```freebasic
t.Cancel( )
```

## Notes

- Cancelling is destruction. A task stopped at an `await` is destroyed there, and its destructors and `defer`s run, in the order an early `return` from that point would run them.
- A cold task is destroyed without running.
- A task that is running (it cancels itself, or something it calls does) is only marked: [IsCancelled](Modern-Async-IsCancelled) turns true, and it is destroyed at its next `await`.
- A task awaiting `t` is cancelled too. To carry on instead, await [Outcome](Modern-Async-Outcome)`( t )`.
- On a task already done or cancelled it does nothing. The plain `Task` of an `async sub` has the same `Cancel`.

## Examples

```freebasic
#import "std/async"

async function Download( byval file as ustring ) as int32
    defer print "cleanup "; file
    await async.Delay( 1000 )
    print "finished"                     '' never reached
    return 1
end function

async sub Main( )
    dim as async.Task( of int32 ) t = async.Start( Download( "a.zip" ) )
    await async.Delay( 20 )
    t.Cancel( )
    print t.IsCancelled( )
end sub

async.RunSub( Main( ) )
```

Output:

```
cleanup a.zip
true
```

## See Also

- [Task.IsCancelled](Modern-Async-Task-IsCancelled)
- [IsCancelled](Modern-Async-IsCancelled)
- [Outcome](Modern-Async-Outcome)
- [Async and Await](Category-Async-Await#cancellation-is-destruction)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
