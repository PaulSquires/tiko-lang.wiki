[Home](Home) › [Async and Await](Category-Async-Await) › **HostClose**

# HostClose

Ends a hosted loop, cancelling every task still pending so that its cleanup runs.

## Syntax

```freebasic
async.HostClose( lp )
```

## Notes

- On the loop's own thread, outside any drain; otherwise runtime error 1.
- Stops the I/O watcher thread, cancels what is pending (destructors and `defer`s run) and waits for what the operating system still owns, as the end of [Run](Modern-Async-Run) does.
- A `Wake` already on its way may still reach the UI after the loop closed, so the UI's drain handler should check that its loop is still open.

## Examples

```freebasic
#import "std/async"

sub Wake( byval arg as any ptr )
end sub

async sub Download( )
    defer print "download cleaned up"
    await async.Delay( 60000 )
    print "never printed"
end sub

dim as async.EventLoop ptr lp = async.HostOpen( @Wake, 0 )
discard async.StartSub( Download( ) )
discard async.HostDrain( lp )                    '' it starts, and waits
print "window closing"
async.HostClose( lp )
print "closed"
```

Output:

```
window closing
download cleaned up
closed
```

## See Also

- [HostOpen](Modern-Async-HostOpen)
- [HostDrain](Modern-Async-HostDrain)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
