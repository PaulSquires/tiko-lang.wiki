[Home](Home) › [Async and Await](Category-Async-Await) › **Resumer.Hold**

# Resumer.Hold

Marks the task as waiting for a Resume from another thread or from I/O.

## Syntax

```freebasic
k.Hold( )
```

## Notes

- Call it in `Suspend`, on the loop's thread, before handing `k` to another thread. The loop then knows a wake is coming: it waits for it even when it has nothing else to do, instead of ending with runtime error 1.
- After `Hold`, exactly one of [Resume](Modern-Async-Resumer-Resume), from any thread, or [Unhold](Modern-Async-Resumer-Unhold), on the loop's thread, ends the hold. A second is runtime error 1.
- Holding a task twice is runtime error 1.
- Give the other thread a way to learn that the wait was withdrawn: a task cancelled while held must `Unhold`, and a `Resume` after that is an error.
- Threads that touch strings need `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"

'' A result computed on a thread of its own.
type Job
    as async.Resumer k
    as int32 input_
    as int32 result
    as any ptr thread
end type

sub Compute( byval p as any ptr )        '' on the new thread
    dim as Job ptr j = p
    sleep 50, 1
    j->result = j->input_ * j->input_
    j->k.Resume( )                       '' allowed from here: the task is held
end sub

type JobWait
    as Job ptr j
    declare function GetAwaiter( ) as JobWait
    declare function IsReady( ) as boolean
    declare function Suspend( byref k as async.Resumer ) as boolean
    declare function Result( ) as int32
end type

function JobWait.GetAwaiter( ) as JobWait
    return this
end function

function JobWait.IsReady( ) as boolean
    return false
end function

function JobWait.Suspend( byref k as async.Resumer ) as boolean
    this.j->k = k
    this.j->k.Hold( )                    '' before the thread can call Resume
    this.j->thread = threadcreate( @Compute, this.j )
    return true
end function

function JobWait.Result( ) as int32
    threadwait( this.j->thread )
    return this.j->result
end function

async function SquareOnThread( byval n as int32 ) as int32
    dim as Job j
    j.input_ = n
    dim as JobWait w
    w.j = @j
    return await w
end function

print async.Run( SquareOnThread( 12 ) )
```

Output:

```
 144
```

## See Also

- [Resumer.Resume](Modern-Async-Resumer-Resume)
- [Resumer.Unhold](Modern-Async-Resumer-Unhold)
- [Offload](Modern-Async-Offload)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
