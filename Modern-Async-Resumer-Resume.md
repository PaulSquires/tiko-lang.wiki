[Home](Home) › [Async and Await](Category-Async-Await) › **Resumer.Resume**

# Resumer.Resume

Puts the suspended task back on its loop's ready queue; called once per suspension.

## Syntax

```freebasic
k.Resume( )
```

## Notes

- The task carries on at a later turn of its loop, not inside `Resume`: the caller goes on first.
- Exactly once per suspension. A second `Resume`, or resuming a task that is not waiting, is runtime error 1.
- On the loop's own thread, unless the task is held: after [Hold](Modern-Async-Resumer-Hold), `Resume` may come from any thread.

## Examples

```freebasic
#import "std/async"

'' One task waits for the next value another task hands it.
type Mailbox
    as int32 value
    as boolean waiting
    as async.Resumer k
end type

type MailWait
    as Mailbox ptr m
    declare function GetAwaiter( ) as MailWait
    declare function IsReady( ) as boolean
    declare function Suspend( byref k as async.Resumer ) as boolean
    declare function Result( ) as int32
end type

function MailWait.GetAwaiter( ) as MailWait
    return this
end function

function MailWait.IsReady( ) as boolean
    return false
end function

function MailWait.Suspend( byref k as async.Resumer ) as boolean
    this.m->k = k
    this.m->waiting = true
    return true
end function

function MailWait.Result( ) as int32
    return this.m->value
end function

sub Deliver( byval m as Mailbox ptr, byval v as int32 )
    if m->waiting = false then return
    m->value = v
    m->waiting = false
    m->k.Resume( )
    print "delivered"; v                 '' Resume returns first; the reader runs later
end sub

async sub Reader( byval m as Mailbox ptr )
    for i as int32 = 1 to 2
        dim as MailWait w
        w.m = m
        dim as int32 v = await w
        print "read"; v
    next
end sub

async sub Main( )
    dim as Mailbox m
    dim as async.Task t = async.StartSub( Reader( @m ) )
    await async.Yield( )
    Deliver( @m, 10 )
    await async.Yield( )
    Deliver( @m, 20 )
    await t
end sub

async.RunSub( Main( ) )
```

Output:

```
delivered 10
read 10
delivered 20
read 20
```

## See Also

- [Resumer](Modern-Async-Resumer)
- [Resumer.Hold](Modern-Async-Resumer-Hold)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
