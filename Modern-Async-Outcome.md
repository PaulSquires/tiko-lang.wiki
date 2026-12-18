[Home](Home) › [Async and Await](Category-Async-Await) › **Outcome**

# Outcome

Returns an awaitable that gives a task's value as an Optional, None if it was cancelled.

## Syntax

```freebasic
dim as Optional( of T ) o = await async.Outcome( t )
```

## Notes

- `await t` on a cancelled task cancels the awaiting task too, since there is no value to go on with. `await async.Outcome( t )` gives `None` instead, and the awaiting task carries on.
- A cold `t` is run, as `await t` would run it.
- For an `async.Task( of T )` only; the plain [Task](Modern-Async-Task) of an `async sub` has [IsCancelled](Modern-Async-Task-IsCancelled).
- `Optional` is in `std/outcome`.

## Examples

```freebasic
#import "std/async"
#import "std/outcome"
using outcome

async function Slow( byval n as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return n
end function

async sub Main( )
    dim as async.Task( of int32 ) t = async.Start( Slow( 1, 1000 ) )
    t.Cancel( )
    dim as Optional( of int32 ) o = await async.Outcome( t )
    print o.HasValue( )                  '' and Main goes on
    o = await async.Outcome( Slow( 7, 10 ) )
    if o.HasValue( ) then print "value"; o.Value( )
end sub

async.RunSub( Main( ) )
```

Output:

```
false
value 7
```

## See Also

- [WithTimeout](Modern-Async-WithTimeout)
- [Task.Cancel](Modern-Async-Task-Cancel)
- [TaskGroup.GetAsyncIterator](Modern-Async-TaskGroup-GetAsyncIterator)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
