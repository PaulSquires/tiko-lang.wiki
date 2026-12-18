[Home](Home) › [Async and Await](Category-Async-Await) › **Run**

# Run

Runs a loop on this thread until a task is done, then returns the task's value.

## Syntax

```freebasic
dim as T v = async.Run( t )
```

## Notes

- `t` is an `async.Task( of T )`: usually the call itself, `async.Run( Main( ) )`. The call makes the task; `Run` runs it.
- The loop runs on the calling thread and waits in the operating system (IOCP on Windows, epoll on Linux and Android, kqueue on macOS) when no task is ready.
- When `t` is done, any task it started that is still pending is **cancelled**: its destructors and `defer`s run.
- A cancelled `t` is runtime error 1, because there is no value to give. So is a `t` left waiting on nothing that could ever wake it: no timer, no I/O, no held [Resumer](Modern-Async-Resumer).
- Inside a task, `Run` runs a second loop and blocks the first one until it ends; `await` the task instead. For loops on several threads, see [RunLoops](Modern-Async-RunLoops).
- For an `async sub`, use [RunSub](Modern-Async-RunSub).

## Examples

```freebasic
#import "std/async"

async function Add( byval a as int32, byval b as int32 ) as int32
    await async.Delay( 10 )
    return a + b
end function

dim as int32 n = async.Run( Add( 2, 3 ) )
print n
```

Output:

```
 5
```

## See Also

- [RunSub](Modern-Async-RunSub)
- [Start](Modern-Async-Start)
- [Task](Modern-Async-Task)
- [Async and Await](Category-Async-Await#starting-and-running)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
