[Home](Home) › [Async and Await](Category-Async-Await) › **Async and Await Tutorial**

# Async and Await Tutorial

**Who this is for:** a tiko programmer who has written ordinary procedures and wants to wait for several things at once -- timers now, I/O later -- without a thread for each.

**The reference** is [Async and Await](Category-Async-Await). This page teaches; that one specifies.

Every program here was compiled and run with tiko on windows-x86_64, and the output shown is what it printed. None needs `-mt`.

## 1. A task is made, then run

```freebasic
#import "std/async"

async function Twice( byval n as int32 ) as int32
    print "Twice starts"
    await async.Delay( 10 )
    print "Twice resumes"
    return n * 2
end function

async function Main( ) as int32
    dim as async.Task( of int32 ) t = Twice( 21 )
    print "task made, nothing ran"
    dim as int32 r = await t
    print "result"; r
    return 0
end function

async.Run( Main( ) )
```

```text
task made, nothing ran
Twice starts
Twice resumes
result 42
```

Calling `Twice( 21 )` ran **nothing**: it made a task holding a copy of `21`. `await t` ran it, here and now, until its `Delay` suspended it. While a task is suspended, its loop is free to run others. `async.Run` is that loop: it runs on this thread until `Main` is done.

Inside `Twice`, `return n * 2` returns an `int32`, as in any function. Only the caller sees a `Task( of int32 )`.

## 2. Two tasks at once

```freebasic
#import "std/async"

async sub Count( byval name_ as ustring, byval n as int32 )
    for i as int32 = 1 to n
        print name_; i
        await async.Yield( )
    next
end sub

async function Main( ) as int32
    dim as async.Task a = async.StartSub( Count( "a", 3 ) )
    dim as async.Task b = async.StartSub( Count( "b", 3 ) )
    await a
    await b
    print "both done"
    return 0
end function

async.Run( Main( ) )
```

```text
a 1
b 1
a 2
b 2
a 3
b 3
both done
```

`async.StartSub` (`async.Start` for a function) puts a task on the loop's ready queue and gives the handle back. Each `await async.Yield( )` hands the thread to the next task that is ready, so `a` and `b` take turns. One thread, no locks: **code between two awaits is never interrupted**.

## 3. All of them, or the first

```freebasic
#import "std/async"

async function Fetch( byval id as int32, byval ms as int32 ) as ustring
    await async.Delay( ms )
    return "item " & id
end function

async function Main( ) as int32
    var ( a, b ) = await async.WhenAll( Fetch( 1, 30 ), Fetch( 2, 10 ) )
    print a; ", "; b
    var ( i, v ) = await async.WhenAny( Fetch( 3, 40 ), Fetch( 4, 5 ) )
    print "first:"; i; " "; v
    return 0
end function

async.Run( Main( ) )
```

```text
item 1, item 2
first: 1 item 4
```

`WhenAll` starts every task it is given and gives back a tuple of their values once all are done. `WhenAny` gives the position and the value of the first to finish. Here that is `Fetch( 4, 5 )`, at position 1, counting from 0; the other one goes on running.

## 4. Cancelling runs the cleanup

```freebasic
#import "std/async"
#import "std/outcome"
using outcome

type Conn
    as ustring host
    declare destructor( )
end type

destructor Conn( )
    print "closing "; this.host
end destructor

async function Download( byval host as ustring ) as int32
    dim as Conn c
    c.host = host
    defer print "download of "; host; " ends"
    await async.Delay( 200 )                    ' slow
    print "never printed"
    return 1
end function

async function Main( ) as int32
    dim as Optional( of int32 ) r = await async.WithTimeout( 20, Download( "example.org" ) )
    if r.HasValue( ) then print "got it" else print "timed out"
    return 0
end function

async.Run( Main( ) )
```

```text
download of example.org ends
closing example.org
timed out
```

`WithTimeout` gave up after 20 ms and **cancelled** `Download`. A cancelled task is destroyed where it is stopped, at its `await`. Everything live there is cleaned up exactly as an early `return` would clean it up: first the `defer`, then `c`'s destructor. Nothing after the `await` runs.

## 5. Groups and lambdas

```freebasic
#import "std/async"

async function Work( byval n as int32 ) as int32
    await async.Delay( 5 * n )
    return n * 10
end function

async function Main( ) as int32
    dim as async.TaskGroup( of int32 ) g
    g.Start( Work( 1 ) )
    g.Start( Work( 2 ) )
    await g.JoinAll( )
    print g.Item( 0 ).Result( ), g.Item( 1 ).Result( )
    dim as int32 k = 5
    var f = async function[ byval k ]( byval n as int32 ) as int32
        await async.Yield( )
        return k + n
    end function
    print await f( 1 )
    return 0
end function

async.Run( Main( ) )
```

```text
 10             20
 6
```

A `TaskGroup` holds the tasks it started. `JoinAll` waits for every one of them. A group that goes out of scope with children still running cancels them, so nothing outlives the scope that started it by accident.

An async lambda **copies** what it captures into each task it makes. `byref` captures are refused, because the task may outlive the variable.

## 6. Streams

```freebasic
#import "std/async"

async generator function Countdown( byval n as int32 ) as int32
    defer print "countdown cleaned up"
    for i as int32 = n to 1 step -1
        await async.Delay( 5 )
        yield i
    next
end function

async function Main( ) as int32
    for each await v in Countdown( 3 )
        print v
    next
    for each await v in Countdown( 10 )
        if v = 8 then exit for
        print v
    next
    return 0
end function

async.Run( Main( ) )
```

```text
 3
 2
 1
countdown cleaned up
 10
 9
countdown cleaned up
```

An `async generator function` can both `await` and `yield`. `for each await` walks it: each turn of the loop awaits the next value, and the generator runs only as far as the loop asks. Leaving the loop early destroys the generator where it stopped, so its `defer` still runs.

`for each await` also walks a channel until it is closed, a `TaskGroup` as its tasks finish, the lines of a socket (`aio.ReadLines`) and an HTTP body (`AsyncClient.Open`): see [async streams](Category-Async-Await#async-streams).

## Where to go next

- [Async and Await](Category-Async-Await): every rule, the awaiter protocol for your own awaitables, the diagnostics.
- [Goroutines Tutorial](Modern-Goroutines-Tutorial): threads, for CPU work that should run in parallel.
