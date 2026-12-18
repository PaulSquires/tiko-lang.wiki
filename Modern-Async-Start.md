[Home](Home) › [Async and Await](Category-Async-Await) › **Start**

# Start

Schedules a task on the current loop and returns it; it runs from the loop's next turn.

## Syntax

```freebasic
dim as async.Task( of T ) t = async.Start( task )
```

## Notes

- A call to an async function runs nothing; `Start` is how it runs **alongside** the caller instead of inline at an `await`.
- The task begins at the loop's next turn, so the caller goes on first.
- Keep the returned handle to `await` the task, read its [Result](Modern-Async-Task-Result) or [Cancel](Modern-Async-Task-Cancel) it. A started task keeps running when its last handle goes.
- A task that has already run is given back unchanged.
- It needs a current loop: call it inside a task that [Run](Modern-Async-Run) or a hosted loop runs.
- For an `async sub`, use [StartSub](Modern-Async-StartSub).

## Examples

```freebasic
#import "std/async"

async function Slow( byval id as int32, byval ms as int32 ) as int32
    print "start"; id
    await async.Delay( ms )
    print "end"; id
    return id * 10
end function

async function Main( ) as int32
    dim as async.Task( of int32 ) a = async.Start( Slow( 1, 60 ) )
    dim as async.Task( of int32 ) b = async.Start( Slow( 2, 20 ) )
    print "both started"
    print await a + await b      '' ( await a ) + ( await b )
    return 0
end function

discard async.Run( Main( ) )
```

Output:

```
both started
start 1
start 2
end 2
end 1
 30
```

## See Also

- [StartSub](Modern-Async-StartSub)
- [Task](Modern-Async-Task)
- [WhenAll](Modern-Async-WhenAll)
- [TaskGroup](Modern-Async-TaskGroup)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
