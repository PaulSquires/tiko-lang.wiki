[Home](Home) › [Goroutines and Channels](Category-Goroutines-and-Channels) › [Goroutines and Channels](Category-Goroutines-and-Channels) › **SendAsync**

# SendAsync

Sends a value from an async procedure, the task waiting rather than the thread.

## Syntax

```freebasic
await ch.SendAsync( byval v as T )
```

## Notes

- `Send` for a task: awaited, the task waits for buffer room or a receiver and the loop's thread runs other tasks meanwhile. The receiver may be a goroutine or another task.
- With room in the buffer, or a receiver already waiting, the value goes at once, with no suspension.
- On a closed channel it is an error, as `Send` is -- also when the channel is closed while the task waits.
- A task cancelled while it waits leaves the channel's queue, and its value is not sent.
- Needs `-mt`, as everything in `std/tasks` does. See [Async and Await](Category-Async-Await#goroutines-and-channels).

## Examples

```freebasic
#import "std/async"
#import "std/tasks"
using tasks

sub Printer( byval ch as Channel( of ustring ), byval done as Channel( of boolean ) )
    dim as ustring s
    while ch.Receive( s )
        print s                  '' one / two
    wend
    done.Send( true )
end sub

async function Main( ) as int32
    dim as Channel( of ustring ) ch = Channel( of ustring )( 0 )
    dim as Channel( of boolean ) done = Channel( of boolean )( 1 )
    spawn Printer( ch, done )
    await ch.SendAsync( "one" )
    await ch.SendAsync( "two" )
    ch.Close( )
    dim as boolean ok
    discard await done.ReceiveAsync( ok )
    return 0
end function

discard async.Run( Main( ) )
```

---

**Library:** [Goroutines and Channels](Category-Goroutines-and-Channels)  
**Category:** [Goroutines and Channels](Category-Goroutines-and-Channels)  
**Documented under:** Members
