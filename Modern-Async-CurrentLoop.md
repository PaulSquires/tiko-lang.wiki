[Home](Home) › [Async and Await](Category-Async-Await) › **CurrentLoop**

# CurrentLoop

Returns the loop running on this thread, or 0 when there is none.

## Syntax

```freebasic
dim as async.EventLoop ptr lp = async.CurrentLoop( )
```

## Notes

- The loop [Run](Modern-Async-Run), [RunLoops](Modern-Async-RunLoops) or [HostOpen](Modern-Async-HostOpen) made current on the calling thread. Every task on it gets the same pointer.
- What [Post](Modern-Async-Post) needs to reach this loop from another thread.
- The pointer is valid while the loop runs. `async.EventLoop` is opaque: pass the pointer, never read its fields.

## Examples

```freebasic
#import "std/async"

dim shared as async.EventLoop ptr seen

async sub Other( )
    print "same loop: "; cbool( async.CurrentLoop( ) = seen )
end sub

async sub Main( )
    seen = async.CurrentLoop( )
    print "inside: "; cbool( seen <> 0 )
    await Other( )
end sub

print "outside: "; cbool( async.CurrentLoop( ) <> 0 )
async.RunSub( Main( ) )
print "after: "; cbool( async.CurrentLoop( ) <> 0 )
```

Output:

```
outside: false
inside: true
same loop: true
after: false
```

## See Also

- [Post](Modern-Async-Post)
- [RunLoops](Modern-Async-RunLoops)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
