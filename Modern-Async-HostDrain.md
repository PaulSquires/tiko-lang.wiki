[Home](Home) › [Async and Await](Category-Async-Await) › **HostDrain**

# HostDrain

Runs what a hosted loop has ready and returns the milliseconds to its next timer.

## Syntax

```freebasic
dim as int32 ms = async.HostDrain( lp )
```

## Notes

- Call it on the UI thread when `Wake` asked for it, and when the UI's timer for the last result fires.
- Runs tasks resumed from other threads, I/O completions, due timers, then ready tasks, up to 256 resumes; past that it asks for another drain, so a busy loop leaves the UI room.
- Returns the milliseconds to the next timer: 0 when one is due, **-1 when there is none**.
- A drain inside a drain is allowed: a task that runs a modal loop (a message box) lets the pump call `HostDrain` again, and the other tasks go on there.
- `lp` of 0 returns -1, so a drain message that arrives after [HostClose](Modern-Async-HostClose) can be passed a cleared pointer.

## Examples

```freebasic
#import "std/async"

dim shared as int32 wakes

sub Wake( byval arg as any ptr )
    wakes += 1
end sub

async sub Work( )
    await async.Yield( )
    await async.Delay( 30 )
    print "work done"
end sub

dim as async.EventLoop ptr lp = async.HostOpen( @Wake, 0 )
dim as async.Task t = async.StartSub( Work( ) )
print "wakes:"; wakes
dim as int32 ms = async.HostDrain( lp )             '' runs Work to its Delay
print "a timer is pending: "; cbool( ms > 0 )      '' about 30 ms away
sleep ms + 5, 1                                     '' the UI's own timer
ms = async.HostDrain( lp )                          '' the timer is due: Work ends
print "next timer in ms:"; ms                       '' -1: none
print "done: "; t.IsDone( )
async.HostClose( lp )
```

Output:

```
wakes: 1
a timer is pending: true
work done
next timer in ms:-1
done: true
```

## See Also

- [HostOpen](Modern-Async-HostOpen)
- [HostClose](Modern-Async-HostClose)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
