[Home](Home) › [Async and Await](Category-Async-Await) › **RunLoops**

# RunLoops

Runs n loops, one per thread, each with its own first task; returns when all have ended.

## Syntax

```freebasic
dim as int32 r = async.RunLoops( n, @Entry )
async function Entry( byval index as int32 ) as int32
```

## Notes

- Loop 0 runs on the calling thread; loops 1 to `n - 1` on new threads with 1 MiB stacks. Each runs `Entry( index )` as its first task, and ends when that task does.
- Returns once every loop has ended: the first non-zero result in index order, else 0.
- `n` of 0 or less is one loop per hardware thread, [LoopCount](Modern-Async-LoopCount).
- **Nothing is shared between loops by default.** A task stays on the loop that first ran it, so tasks on one loop never race; tasks on two loops do, and data they share needs a mutex, an [atomic](Category-Atomics) or a channel. [Post](Modern-Async-Post) runs code on another loop.
- A socket belongs to the loop that first uses it. `http.Server`'s `Loops` field does all of this for HTTP.
- Needs `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"

dim shared as int32 served( 0 to 3 )

async function Entry( byval index as int32 ) as int32
    for i as int32 = 1 to index + 1
        await async.Delay( 5 )
        served( index ) += 1                 '' this loop's own slot: no race
    next
    return iif( index = 2, 7, 0 )
end function

print async.RunLoops( 4, @Entry )
for i as int32 = 0 to 3
    print served( i );
next
print
```

Output:

```
 7
 1 2 3 4
```

## See Also

- [LoopCount](Modern-Async-LoopCount)
- [Post](Modern-Async-Post)
- [CurrentLoop](Modern-Async-CurrentLoop)
- [Async and Await](Category-Async-Await#many-loops)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
