[Home](Home) › [Async and Await](Category-Async-Await) › **Post**

# Post

Runs a sub on a given loop's thread at its next turn, from any thread.

## Syntax

```freebasic
async.Post( lp, @Fn, arg )
sub Fn( byval arg as any ptr )
```

## Notes

- `lp` is an `async.EventLoop ptr`, from [CurrentLoop](Modern-Async-CurrentLoop) on that loop. `Fn( arg )` runs on its thread, between tasks, in the order the Posts arrived.
- The way work crosses between loops: a message, a stop, a socket accepted on one loop and not yet used, handed to another. `arg` is `Fn`'s to free.
- The loop must be one that can be woken: a [RunLoops](Modern-Async-RunLoops) loop, a hosted one, or one that has done I/O or held a [Resumer](Modern-Async-Resumer). Posting to any other loop from another thread is runtime error 1; from the loop's own thread it always works.
- The loop must still be running. A Post to a loop that has ended is undefined.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#include once "fbatomic.bi"
using FB

dim shared as async.EventLoop ptr loop0
dim shared as Atomic( of int32 ) ready
dim shared as int32 got                      '' read and written on loop 0's thread only

sub Hello( byval arg as any ptr )            '' runs on loop 0
    got = cast( integer, arg )
end sub

async function Entry( byval index as int32 ) as int32
    if index = 0 then
        loop0 = async.CurrentLoop( )
        ready.Store( 1, MemoryOrder.Release )
        while got = 0
            await async.Delay( 1 )
        wend
        print "loop 0 got"; got
    else
        while ready.Load( MemoryOrder.Acquire ) = 0
            await async.Delay( 1 )
        wend
        async.Post( loop0, @Hello, cast( any ptr, 42 ) )
    end if
    return 0
end function

print async.RunLoops( 2, @Entry )
```

Output:

```
loop 0 got 42
 0
```

## See Also

- [RunLoops](Modern-Async-RunLoops)
- [CurrentLoop](Modern-Async-CurrentLoop)
- [Async and Await](Category-Async-Await#many-loops)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
