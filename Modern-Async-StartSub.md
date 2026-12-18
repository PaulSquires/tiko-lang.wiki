[Home](Home) › [Async and Await](Category-Async-Await) › **StartSub**

# StartSub

Schedules an async sub's task on the current loop and returns it.

## Syntax

```freebasic
dim as async.Task t = async.StartSub( task )
```

## Notes

- [Start](Modern-Async-Start) for an `async sub`: the task runs from the loop's next turn, alongside the caller.
- `discard async.StartSub( F( ) )` is fire and forget: the task runs to its end with no handle left. Pending tasks are cancelled when [Run](Modern-Async-Run)'s task ends.

## Examples

```freebasic
#import "std/async"

async sub Tick( byval n as int32, byval ms as int32 )
    for i as int32 = 1 to n
        await async.Delay( ms )
        print "tick"; i
    next
end sub

async sub Main( )
    dim as async.Task t = async.StartSub( Tick( 3, 60 ) )
    await async.Delay( 90 )              '' Tick runs meanwhile
    print "main"
    await t
    print "done"
end sub

async.RunSub( Main( ) )
```

Output:

```
tick 1
main
tick 2
tick 3
done
```

## See Also

- [Start](Modern-Async-Start)
- [Task](Modern-Async-Task)
- [TaskGroup](Modern-Async-TaskGroup)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
