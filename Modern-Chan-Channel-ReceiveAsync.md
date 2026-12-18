[Home](Home) › [Goroutines and Channels](Category-Goroutines-and-Channels) › [Goroutines and Channels](Category-Goroutines-and-Channels) › **ReceiveAsync**

# ReceiveAsync

Receives a value in an async procedure, the task waiting; false once closed and drained.

## Syntax

```freebasic
dim as boolean ok = await ch.ReceiveAsync( byref out as T )
```

## Notes

- `Receive` for a task: awaited, the task waits for a value and the loop's thread runs other tasks meanwhile. The sender may be a goroutine or another task.
- Gives **FALSE when the channel is closed AND drained**, as `Receive` does, so `while await ch.ReceiveAsync( v )` is the whole consumer loop.
- A value already buffered, or a sender already waiting, is taken at once, with no suspension.
- A task cancelled while it waits leaves the channel's queue; the next value goes to the next receiver.
- On a **nil** channel it waits until the task is cancelled.
- Needs `-mt`, as everything in `std/tasks` does. See [Async and Await](Category-Async-Await#goroutines-and-channels).

## Examples

```freebasic
#import "std/async"
#import "std/tasks"
using tasks

sub Producer( byval ch as Channel( of int32 ) )
    for i as int32 = 1 to 3
        ch.Send( i )
    next
    ch.Close( )
end sub

async function Main( ) as int32
    dim as Channel( of int32 ) ch = Channel( of int32 )( 0 )
    spawn Producer( ch )
    dim as int32 v
    while await ch.ReceiveAsync( v )
        print v                  '' 1 / 2 / 3
    wend
    return 0
end function

discard async.Run( Main( ) )
```

---

**Library:** [Goroutines and Channels](Category-Goroutines-and-Channels)  
**Category:** [Goroutines and Channels](Category-Goroutines-and-Channels)  
**Documented under:** Members
