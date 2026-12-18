[Home](Home) › [Async and Await](Category-Async-Await) › **Yield**

# Yield

Returns an awaitable that gives up one turn: every task already ready runs first.

## Syntax

```freebasic
await async.Yield( )
```

## Notes

- The task goes to the back of the loop's ready queue and carries on at its next turn.
- For a long stretch of work with no other `await`, so that other tasks on the loop get a turn. Work that needs a whole core belongs on the goroutine pool: [Offload](Modern-Async-Offload).
- A task cancelled while it yields is destroyed at the `await`.

## Examples

```freebasic
#import "std/async"

async sub Worker( byval label as ustring )
    for i as int32 = 1 to 3
        print label; i
        await async.Yield( )
    next
end sub

async sub Main( )
    dim as async.Task a = async.StartSub( Worker( "a" ) )
    dim as async.Task b = async.StartSub( Worker( "b" ) )
    await a
    await b
end sub

async.RunSub( Main( ) )
```

Output:

```
a 1
b 1
a 2
b 2
a 3
b 3
```

## See Also

- [Delay](Modern-Async-Delay)
- [IsCancelled](Modern-Async-IsCancelled)
- [Offload](Modern-Async-Offload)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
