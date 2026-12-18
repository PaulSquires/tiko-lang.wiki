[Home](Home) › [Async and Await](Category-Async-Await) › **Offload**

# Offload

Runs a blocking function on the goroutine pool and gives its result to the awaiting task.

## Syntax

```freebasic
dim as R r = await async.Offload( of R, A )( @fn, arg )
```

## Notes

- `fn` is `function( byval a as A ) as R`. The type arguments are written out: `Offload( of int64, ustring )( @CountLines, path )`.
- For a call that would block the thread, and so every task on the loop: a file read, a database driver, a name lookup, a long computation.
- `arg` is copied into the job and the result copied out; nothing is shared with the loop's thread while `fn` runs.
- A task cancelled while `fn` runs is destroyed at once. `fn` cannot be stopped: it finishes on the pool and its result is dropped.
- Needs `-mt`, since the pool is the goroutine scheduler's.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"

dim shared as int32 ticks

function Shout( byval s as ustring ) as ustring     '' blocks its thread
    sleep 200, 1
    return ucase( s ) & "!"
end function

async sub Ticker( )
    while true
        await async.Delay( 20 )
        ticks += 1
    wend
end sub

async sub Main( )
    discard async.StartSub( Ticker( ) )
    dim as ustring r = await async.Offload( of ustring, ustring )( @Shout, "hello" )
    print r
    print "the loop ran meanwhile: "; cbool( ticks > 0 )
end sub

async.RunSub( Main( ) )
```

Output:

```
HELLO!
the loop ran meanwhile: true
```

## See Also

- [ReadAllText](Modern-Aio-ReadAllText)
- [ConnectHost](Modern-Aio-ConnectHost)
- [Goroutines and Channels](Category-Goroutines-and-Channels)
- [Async and Await](Category-Async-Await#blocking-calls-offload)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
