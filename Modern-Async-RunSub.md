[Home](Home) › [Async and Await](Category-Async-Await) › **RunSub**

# RunSub

Runs a loop on this thread until an async sub's task is done.

## Syntax

```freebasic
async.RunSub( t )
```

## Notes

- `t` is the plain `async.Task`, what a call to an `async sub` gives.
- As [Run](Modern-Async-Run) does, it cancels what `t` started and left pending once `t` is done.
- A cancelled `t` is runtime error 1.

## Examples

```freebasic
#import "std/async"

async sub Greet( byval who as ustring )
    await async.Delay( 10 )
    print "hello, "; who
end sub

async.RunSub( Greet( "tiko" ) )
print "done"
```

Output:

```
hello, tiko
done
```

## See Also

- [Run](Modern-Async-Run)
- [StartSub](Modern-Async-StartSub)
- [Task](Modern-Async-Task)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
