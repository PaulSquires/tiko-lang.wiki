[Home](Home) › [Async and Await](Category-Async-Await) › **IsCancelled**

# IsCancelled

Returns true inside a running task that has been asked to stop.

## Syntax

```freebasic
dim as boolean stop_ = async.IsCancelled( )
```

## Notes

- A task is cancelled at an `await`. While it runs, between two awaits, nothing interrupts it: a [Cancel](Modern-Async-Task-Cancel) that comes then, from the task itself or something it calls, only marks it, and `IsCancelled( )` turns true.
- The task is destroyed at its next `await` whatever it does. `IsCancelled` is for a long stretch with no `await`, to stop it early.
- False outside a task. This is not [Context.IsCancelled](Modern-Chan-IsCancelled) from `std/tasks`.

## Examples

```freebasic
#import "std/async"

async sub Work( byval self as async.Task ptr )
    for i as int32 = 1 to 1000000
        if i = 3 then self->Cancel( )    '' only marks it: the task is running
        if async.IsCancelled( ) then
            print "asked to stop at"; i
            exit for
        end if
    next
    print "cleaning up"
    await async.Yield( )                 '' destroyed here
    print "never printed"
end sub

async sub Main( )
    dim as async.Task job
    job = async.StartSub( Work( @job ) )
    await async.Delay( 20 )
    print job.IsCancelled( )
end sub

async.RunSub( Main( ) )
```

Output:

```
asked to stop at 3
cleaning up
true
```

## See Also

- [Task.Cancel](Modern-Async-Task-Cancel)
- [Outcome](Modern-Async-Outcome)
- [Async and Await](Category-Async-Await#cancellation-is-destruction)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
