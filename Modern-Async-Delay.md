[Home](Home) › [Async and Await](Category-Async-Await) › **Delay**

# Delay

Returns a timer to await: the task waits ms milliseconds while the loop runs others.

## Syntax

```freebasic
await async.Delay( ms )
```

## Notes

- A timer on the awaiting task's loop. The thread is not blocked: other tasks run while it waits. `sleep` would stop all of them.
- `ms` of 0 or less does not suspend.
- A task cancelled while it waits is destroyed at the `await`, and the timer is dropped.
- The wait is at least `ms`; the loop's next turn may come later if other tasks keep it busy.

## Examples

```freebasic
#import "std/async"

async sub Main( )
    dim as float64 t0 = timer( )
    await async.Delay( 100 )
    print "waited 100 ms: "; cbool( timer( ) - t0 >= 0.099 )
    await async.Delay( 0 )               '' no suspension at all
    print "done"
end sub

async.RunSub( Main( ) )
```

Output:

```
waited 100 ms: true
done
```

## See Also

- [Yield](Modern-Async-Yield)
- [WithTimeout](Modern-Async-WithTimeout)
- [Async and Await](Category-Async-Await#starting-and-running)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
