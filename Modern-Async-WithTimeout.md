[Home](Home) › [Async and Await](Category-Async-Await) › **WithTimeout**

# WithTimeout

Gives a task's value as an Optional, or None and the task cancelled if it takes too long.

## Syntax

```freebasic
dim as Optional( of T ) r = await async.WithTimeout( ms, t )
```

## Notes

- Starts `t` and a timer of `ms` milliseconds, and waits for the first.
- In time: `Some( value )`. Too late: `None`, and `t` has been cancelled, so its destructors and `defer`s have run.
- A `t` that is cancelled for another reason also gives `None`.
- `Optional` is in `std/outcome`: `#import "std/outcome"` and `using outcome`.
- This is not `tasks.WithTimeout`, which makes a cancellation [Context](Modern-Chan-WithTimeout) for goroutines.

## Examples

```freebasic
#import "std/async"
#import "std/outcome"
using outcome

async function Fetch( byval id as int32, byval ms as int32 ) as ustring
    defer print "  fetch"; id; " ends"
    await async.Delay( ms )
    return "item " & id
end function

async sub Main( )
    dim as Optional( of ustring ) r = await async.WithTimeout( 200, Fetch( 1, 10 ) )
    if r.HasValue( ) then print "in time: "; r.Value( )
    r = await async.WithTimeout( 50, Fetch( 2, 2000 ) )
    if r.HasValue( ) = false then print "too late"
end sub

async.RunSub( Main( ) )
```

Output:

```
  fetch 1 ends
in time: item 1
  fetch 2 ends
too late
```

## See Also

- [Outcome](Modern-Async-Outcome)
- [WhenAny](Modern-Async-WhenAny)
- [Delay](Modern-Async-Delay)
- [Async and Await](Category-Async-Await#combining-tasks)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
