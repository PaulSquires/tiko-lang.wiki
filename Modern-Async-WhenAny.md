[Home](Home) › [Async and Await](Category-Async-Await) › **WhenAny**

# WhenAny

Starts two or three tasks and gives the index and value of the first to finish.

## Syntax

```freebasic
var ( i, v ) = await async.WhenAny( ta, tb )
var ( i, v ) = await async.WhenAny( ta, tb, tc )
```

## Notes

- Gives a tuple `( index as int32, value as T )`; `index` counts from 0. The tasks all have the same result type `T`.
- **The others keep running.** Keep a handle and [Cancel](Modern-Async-Task-Cancel) them, or start them in a [TaskGroup](Modern-Async-TaskGroup), whose end cancels them.
- If the first to settle was cancelled, the WhenAny is cancelled too: there is no value.

## Examples

```freebasic
#import "std/async"

async function Fetch( byval id as int32, byval ms as int32 ) as ustring
    await async.Delay( ms )
    return "item " & id
end function

async sub Main( )
    dim as async.Task( of ustring ) slow = Fetch( 1, 1000 )
    var ( i, v ) = await async.WhenAny( slow, Fetch( 2, 10 ) )
    print i; " "; v
    print slow.IsDone( )                 '' still running
    slow.Cancel( )
    print slow.IsCancelled( )
end sub

async.RunSub( Main( ) )
```

Output:

```
 1 item 2
false
true
```

## See Also

- [WhenAll](Modern-Async-WhenAll)
- [WithTimeout](Modern-Async-WithTimeout)
- [Task.Cancel](Modern-Async-Task-Cancel)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
