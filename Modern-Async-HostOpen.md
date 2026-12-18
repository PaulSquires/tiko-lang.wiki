[Home](Home) › [Async and Await](Category-Async-Await) › **HostOpen**

# HostOpen

Makes a loop on this thread that a UI's own event pump drives, and returns it.

## Syntax

```freebasic
dim as async.EventLoop ptr lp = async.HostOpen( @Wake, arg )
sub Wake( byval arg as any ptr )
```

## Notes

- A UI thread waits in its own message loop, not in [Run](Modern-Async-Run). A **hosted** loop lets it drive tasks: after `HostOpen`, a handler calls [Start](Modern-Async-Start) or [StartSub](Modern-Async-StartSub), and the code after each `await` runs on this thread again.
- `Wake( arg )` is called when the loop has work: it must queue a call to [HostDrain](Modern-Async-HostDrain) on the UI thread (a posted message, `tkApp_RunOnUI`) and return. It may be called from **any thread**, and at most once until the drain it asked for begins.
- Timers do not call `Wake`: `HostDrain` returns the milliseconds to the next one, for a timer of the UI's own.
- End the loop with [HostClose](Modern-Async-HostClose), on this thread.
- A thread with a current loop already is runtime error 1. One hosted loop per process.
- Sockets work: a small thread of the loop's own waits on the operating system and calls `Wake`. It needs no `-mt`.
- On Win32, `async.Win32Open( )` does all of this for a `GetMessage` loop; tkControls has `tkAsync_Init( )`.

## Examples

```freebasic
#import "std/async"

dim shared as boolean drainAsked

sub Wake( byval arg as any ptr )         '' only notes it: a real UI posts a message
    drainAsked = true
end sub

async sub Countdown( )
    for i as int32 = 3 to 1 step -1
        print i
        await async.Delay( 50 )
    next
    print "liftoff"
end sub

'' A stand-in for a UI's event pump.
dim as async.EventLoop ptr lp = async.HostOpen( @Wake, 0 )
dim as async.Task t = async.StartSub( Countdown( ) )
print "wake asked: "; drainAsked
dim as int32 nextMs = 0
while t.IsDone( ) = false
    if ( drainAsked = false ) andalso ( nextMs > 0 ) then sleep nextMs, 1   '' the UI's own timer
    drainAsked = false
    nextMs = async.HostDrain( lp )
wend
async.HostClose( lp )
```

Output:

```
wake asked: true
 3
 2
 1
liftoff
```

## See Also

- [HostDrain](Modern-Async-HostDrain)
- [HostClose](Modern-Async-HostClose)
- [Async and Await](Category-Async-Await#ui-loops)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
