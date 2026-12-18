[Home](Home) › [Async and Await](Category-Async-Await) › **Resumer**

# Resumer

Holds the handle an awaiter keeps to put its suspended task back on the loop.

## Syntax

```freebasic
type MyAwaiter
    declare function GetAwaiter( ) as MyAwaiter
    declare function IsReady( ) as boolean
    declare function Suspend( byref k as async.Resumer ) as boolean
    declare function Result( ) as T          '' or a sub, for no value
end type
```

## Notes

- Anything with that shape can be awaited. `await x` calls `x.GetAwaiter( )`, then `IsReady( )`: true goes straight to `Result( )`. Otherwise `Suspend( k )`: false goes on at once, true suspends the task until something calls `k.Resume( )`.
- `Suspend` keeps a copy of `k`. Copies of a `Resumer` name the same task.
- [Resume](Modern-Async-Resumer-Resume) once, on the loop's thread. From another thread, [Hold](Modern-Async-Resumer-Hold) first; a hold not resumed after all ends with [Unhold](Modern-Async-Resumer-Unhold).
- A task cancelled while suspended is destroyed with the awaiter in its frame: the awaiter's destructor is where its pending wait is withdrawn.

## Examples

```freebasic
#import "std/async"

'' A gate tasks wait at until someone opens it.
type Gate
    as boolean isOpen
    as boolean waiting
    as async.Resumer waiter
    declare sub Open( )
end type

type GateWait
    as Gate ptr g
    declare function GetAwaiter( ) as GateWait
    declare function IsReady( ) as boolean
    declare function Suspend( byref k as async.Resumer ) as boolean
    declare sub Result( )
end type

function GateWait.GetAwaiter( ) as GateWait
    return this
end function

function GateWait.IsReady( ) as boolean
    return this.g->isOpen
end function

function GateWait.Suspend( byref k as async.Resumer ) as boolean
    this.g->waiter = k
    this.g->waiting = true
    return true
end function

sub GateWait.Result( )
end sub

sub Gate.Open( )
    this.isOpen = true
    if this.waiting then
        this.waiting = false
        this.waiter.Resume( )
    end if
end sub

function WaitFor( byval g as Gate ptr ) as GateWait
    dim as GateWait w
    w.g = g
    return w
end function

async sub Visitor( byval g as Gate ptr )
    print "waiting at the gate"
    await WaitFor( g )
    print "through"
end sub

async sub Main( )
    dim as Gate g
    dim as async.Task t = async.StartSub( Visitor( @g ) )
    await async.Delay( 20 )
    print "opening"
    g.Open( )
    await t
    await WaitFor( @g )                  '' open already: IsReady, no suspension
    print "done"
end sub

async.RunSub( Main( ) )
```

Output:

```
waiting at the gate
opening
through
done
```

## See Also

- [Resumer.Resume](Modern-Async-Resumer-Resume)
- [Resumer.Hold](Modern-Async-Resumer-Hold)
- [Resumer.Unhold](Modern-Async-Resumer-Unhold)
- [Async and Await](Category-Async-Await#writing-an-awaitable)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
