[Home](Home) › [Async and Await](Category-Async-Await) › **Resumer.Unhold**

# Resumer.Unhold

Ends a hold with no Resume, when the wake will not come; on the loop's thread.

## Syntax

```freebasic
k.Unhold( )
```

## Notes

- For a held task whose wait is withdrawn: typically the task was cancelled, and the awaiter's destructor takes back what it handed out.
- On the loop's thread only. After it, a `Resume` of that hold is runtime error 1, so the other side must be told first, under the same lock or atomic that guards the hand-over.
- `Unhold` without a [Hold](Modern-Async-Resumer-Hold), or after the hold has ended, is runtime error 1.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"

'' A reply another thread may deliver; a task waits for it.
type Reply
    as any ptr lock
    as boolean waiting
    as async.Resumer k
    as int32 value
end type

dim shared as Reply rep

sub Deliver( byval p as any ptr )        '' on another thread
    sleep 100, 1
    mutexlock( rep.lock )
    rep.value = 5
    if rep.waiting then
        rep.waiting = false
        rep.k.Resume( )
    else
        print "nobody waits: dropped"
    end if
    mutexunlock( rep.lock )
end sub

type ReplyWait
    as boolean held                      '' set on the one copy Suspend runs on
    declare destructor( )
    declare function GetAwaiter( ) as ReplyWait
    declare function IsReady( ) as boolean
    declare function Suspend( byref k as async.Resumer ) as boolean
    declare function Result( ) as int32
end type

function ReplyWait.GetAwaiter( ) as ReplyWait
    return this
end function

function ReplyWait.IsReady( ) as boolean
    return false
end function

function ReplyWait.Suspend( byref k as async.Resumer ) as boolean
    mutexlock( rep.lock )
    rep.k = k
    rep.k.Hold( )
    rep.waiting = true
    this.held = true
    mutexunlock( rep.lock )
    return true
end function

function ReplyWait.Result( ) as int32
    return rep.value
end function

destructor ReplyWait( )
    if this.held = false then return
    mutexlock( rep.lock )
    if rep.waiting then                  '' cancelled before the reply came
        rep.waiting = false
        rep.k.Unhold( )
        print "withdrawn"
    end if
    mutexunlock( rep.lock )
end destructor

async function Ask( ) as int32
    dim as ReplyWait w
    return await w
end function

async sub Main( )
    dim as async.Task( of int32 ) t = async.Start( Ask( ) )
    await async.Delay( 20 )
    t.Cancel( )                          '' too slow: Ask is destroyed, w with it
    print t.IsCancelled( )
end sub

rep.lock = mutexcreate( )
dim as any ptr th = threadcreate( @Deliver, 0 )
async.RunSub( Main( ) )
threadwait( th )
mutexdestroy( rep.lock )
```

Output:

```
withdrawn
true
nobody waits: dropped
```

## See Also

- [Resumer.Hold](Modern-Async-Resumer-Hold)
- [Resumer](Modern-Async-Resumer)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
