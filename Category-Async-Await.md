[Home](Home) › [All Categories](Categories) › **Async and Await**

# Async and Await

```freebasic
#import "std/async"

async function Fetch( byval id as int32, byval ms as int32 ) as ustring
    await async.Delay( ms )                  ' suspends; the thread runs other tasks
    return "item " & id
end function

async function Main( ) as int32
    var ( a, b ) = await async.WhenAll( Fetch( 1, 30 ), Fetch( 2, 10 ) )
    print a, b                               ' item 1        item 2
    return 0
end function

async.Run( Main( ) )
```

An **async procedure** is a function that can stop at an `await` and carry on later, on the same thread, while other tasks run. Thousands of them cost one small heap frame each: no thread, no stack. They are for waiting -- timers, I/O, user interface events -- and cooperative work on one thread. For parallel CPU work, use [goroutines](Category-Goroutines-and-Channels).

Start with the [tutorial](Modern-Async-Await-Tutorial).

## Async procedures

```freebasic
async function Name( byval p as T, ... ) as R
async sub Name( byval p as T, ... )
declare async function Name( ... ) as R      ' in a TYPE too: an async method
```

- A **call runs nothing**. It returns a cold [`async.Task( of R )`](Modern-Async-Task) -- the plain [`async.Task`](Modern-Async-Task) for an `async sub` -- holding copies of the arguments.
- Inside the body, `return` gives an `R`, as in any function.
- **Every parameter is `byval`** (TKO1399). The task may outlive the call, so it must own what it reads. A string or a UDT is copied into the task.
- `async` is a keyword only directly before `sub` or `function`. Everywhere else `async` and `await` stay ordinary names, so existing code keeps compiling.
- A constructor, destructor, operator or property cannot be async (TKO1391), nor can a function returning `byref`.
- `#import "std/async"` is required in the file (TKO1392).

## await

```freebasic
dim as int32 n = await Count( )              ' a Task: runs it, gives its value
await async.Delay( 100 )                     ' an awaitable: a timer
dim as int32 v = await Parse( s )?           ' ( await Parse( s ) )? -- the '?' applies after
```

`await` is a keyword only inside an async body. It takes the tightest operand there is: a call and its postfix chain, but not a `?` in it.

Awaiting a **cold** task runs it right there, inline, until it first suspends. A task already **started** is waited for.

`await` cannot be used inside a `defer` (TKO1395), because cleanup cannot suspend. Inside a `select channel` in an async procedure it can: there the select itself waits as the task (see [Goroutines and channels](#goroutines-and-channels)).

## Starting and running

| Call | What it does |
| --- | --- |
| [`async.Run( t )`](Modern-Async-Run) | runs a loop on this thread until `t` is done; gives its value |
| [`async.Start( t )`](Modern-Async-Start) / [`async.StartSub( t )`](Modern-Async-StartSub) | schedules `t` on the current loop and gives it back; it runs from the loop's next turn |
| [`async.Delay( ms )`](Modern-Async-Delay) | a timer |
| [`async.Yield( )`](Modern-Async-Yield) | one turn of the loop: every task already ready runs first |

A started task keeps running when its last handle goes. A cold task whose last handle goes is destroyed, and nothing in it ever runs. When `Run`'s task is done, any task it started that is still pending is **cancelled**: its destructors and `defer`s run, since nothing will ever resume it.

## Cancellation is destruction

```freebasic
dim as async.Task( of int32 ) t = async.Start( Slow( ) )
...
t.Cancel( )                                  ' destroyed at the await it is stopped at
```

There are no exceptions to unwind a task. Cancelling one **destroys it at its suspension point**: the destructors and `defer`s live there run, in the same order an early `return` from that point would run them. Code between two awaits is never interrupted.

`await` on a cancelled task cancels the awaiting task too, since there is no value to go on with. To carry on instead, await its [**outcome**](Modern-Async-Outcome):

```freebasic
dim as Optional( of int32 ) o = await async.Outcome( t )   ' None when t was cancelled
```

[`async.IsCancelled( )`](Modern-Async-IsCancelled) is true inside a task that has been asked to stop while it runs. It is for long stretches with no await.

## Combining tasks

| Call | Gives |
| --- | --- |
| [`async.WhenAll( a, b )`](Modern-Async-WhenAll), `( a, b, c )` | a tuple of every value. All are started together; one cancelled cancels the WhenAll. |
| [`async.WhenAny( a, b )`](Modern-Async-WhenAny), `( a, b, c )` | `( index, value )` of the first to finish. The others keep running. |
| [`async.WithTimeout( ms, t )`](Modern-Async-WithTimeout) | an `Optional`: `t`'s value, or None if it took longer, and then `t` has been cancelled |

```freebasic
var ( i, v ) = await async.WhenAny( Fetch( 1, 40 ), Fetch( 2, 5 ) )   ' 1, "item 2"
```

## TaskGroup

```freebasic
dim as async.TaskGroup( of int32 ) g        ' the plain TaskGroup for async subs
g.Start( Work( 1 ) )
g.Start( Work( 2 ) )
await g.JoinAll( )
print g.Item( 0 ).Result( ), g.Item( 1 ).Result( )
```

A [group](Modern-Async-TaskGroup) (the plain [`TaskGroup`](Modern-Async-TaskGroup) for async subs) is structured concurrency: children are started into it and joined explicitly. A group destroyed with children not yet done **cancels** them, because a destructor cannot wait.

## Lambdas

```freebasic
var f = async function[ byval k ]( byval n as int32 ) as int32
    await async.Yield( )
    return k + n
end function
print await f( 1 )
```

An async lambda's captures are **copied into each task** it makes. A `byref` capture is refused (TKO1400), because the task can outlive the variable.

## Async methods borrow their object

An async method's task keeps `this`, a pointer to the object. Awaiting it in the same statement is always safe. **Storing** the task is allowed and warned about (TKO1401): the object must outlive it.

## Errors

`err` belongs to the task that set it. It reads 0 after a task resumes, whatever another task left in it. `on error` and `resume` are refused in an async procedure (TKO1396), because a handler is thread state that a suspension would hand to the next task. Use [`?`](Category-Error-Propagation) and `Result` instead.

## Async streams

An **`async generator function`** awaits and yields. Calling it gives an [`async.AsyncStream( of T )`](Modern-Async-AsyncStream), and **`for each await`** walks it, awaiting each element:

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/tasks"

async generator function Ticks( byval n as int32, byval ms as int32 ) as int32
    for i as int32 = 1 to n
        await async.Delay( ms )          ' an async generator awaits ...
        yield i                          ' ... and yields
    next
end function

async function Work( byval id as int32, byval ms as int32 ) as int32
    await async.Delay( ms )
    return id * 10
end function

sub Producer( byval ch as tasks.Channel( of ustring ) )
    ch.Send( "a" ) : ch.Send( "b" )
    ch.Close( )
end sub

async function Main( ) as int32
    for each await t in Ticks( 5, 10 )
        print "tick"; t
        if t = 3 then exit for           ' the generator is destroyed where it stands
    next

    dim as tasks.Channel( of ustring ) ch = tasks.Channel( of ustring )( 0 )
    spawn Producer( ch )
    for each await s in ch               ' until the channel is closed and empty
        print "got "; s
    next

    dim as async.TaskGroup( of int32 ) g
    g.Start( Work( 1, 30 ) )
    g.Start( Work( 2, 10 ) )
    for each await w in g                ' each child as it finishes
        print "done"; w.Result( )
    next
    return 0
end function

print async.Run( Main( ) )
```

```
tick 1
tick 2
tick 3
got a
got b
done 20
done 10
 0
```

- **The body runs only when the walk asks for the next element**, on the walker's loop. Nothing runs ahead, and a stream nobody walks never starts.
- **Leaving the walk early** -- `exit for`, `return`, the walker cancelled -- destroys the generator where it stands: its destructors and `defer`s run, and an `await` it was in is cancelled.
- A stream is **walked once**. Copies share it, and two walks from different loops are runtime error 1.
- `for each await` is allowed only in an async procedure (TKO1410). It takes one name, by value (TKO1411, TKO1412).
- **Any type can be walked** if it has [`GetAsyncIterator( )`](Modern-Async-AsyncStream-GetAsyncIterator), and that result has `MoveNextAsync( )` -- awaitable, giving a boolean -- and `Value( )` (TKO1413 names the one missing). `tasks.Channel` gives each value until the channel is closed and empty. `async.TaskGroup( of T )` and the plain `TaskGroup` [give each child as it settles](Modern-Async-TaskGroup-GetAsyncIterator), cancelled ones included, so read them with `Outcome( )`.
- An async generator lambda is written `async generator function[ captures ]( ... ) as T`.

## Sockets: std/aio

`std/aio` has the async versions of std/net's sockets: [`aio.TcpListener`](Modern-Aio-TcpListener), [`aio.TcpStream`](Modern-Aio-TcpStream) and [`aio.UdpSocket`](Modern-Aio-UdpSocket). They wait on the loop's own reactor -- IOCP on Windows, epoll on Linux and Android, kqueue on macOS -- so one thread serves every connection.

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"

using containers

' Echoes everything back until the client closes.
async sub Serve( byval c as aio.TcpStream )
    dim as Array( of ubyte ) b
    while true
        dim as aio.BufResult r = await c.Read( move( b ) )   ' the buffer goes in...
        if r.IsOk( ) = false then exit while
        b = r.Value( )                                       ' ...and comes back filled
        if b.Count( ) = 0 then exit while                    ' 0 bytes: the peer closed
        r = await c.WriteAll( move( b ) )
        if r.IsOk( ) = false then exit while
        b = r.Value( )
        b.SetCount( 0 )
    wend
end sub

async sub AcceptAll( byval l as aio.TcpListener )
    while true
        dim as aio.StreamResult r = await l.Accept( )
        if r.IsOk( ) then discard async.StartSub( Serve( r.Value( ) ) )
    wend
end sub

async function Main( ) as int32
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1   ' port 0: the system picks
    dim as net.SocketAddress addr = l.LocalAddress( ).Value( )
    dim as async.Task server = async.StartSub( AcceptAll( l ) )

    dim as aio.TcpStream c = ( await aio.Connect( addr ) ).Value( )
    dim as Array( of ubyte ) msg
    for each ch as ubyte in "hello"
        msg.Push( ch )
    next
    dim as aio.BufResult w = await c.WriteAll( move( msg ) )
    dim as aio.BufResult r = await c.Read( Array( of ubyte )( ) )
    if r.IsOk( ) = false then return 1
    dim as Array( of ubyte ) back = r.Value( )
    for i as int32 = 0 to back.Count( ) - 1
        print chr( back[i] );
    next
    print                                                    ' hello
    server.Cancel( )                                         ' the accept loop ends here
    return 0
end function

async.Run( Main( ) )
```

**The buffer is moved into the call and handed back in the result.** While the operation is pending the operating system may be writing into it, so no one else may hold it. If the task is cancelled at that `await`, its frame goes at once, but the buffer stays with the operation until the operating system is done with it. Nothing is ever written into freed memory.

| | |
|---|---|
| [`l.Bind( addr )`](Modern-Aio-TcpListener-Bind), [`await l.Accept( )`](Modern-Aio-TcpListener-Accept) | a listening socket; each accept is an `aio.StreamResult` |
| [`await aio.Connect( addr )`](Modern-Aio-Connect) | a connection to an address |
| [`await aio.ConnectHost( host, port )`](Modern-Aio-ConnectHost) | the name resolved, then each address tried (`-mt` only) |
| [`await s.Read( move( b ) )`](Modern-Aio-TcpStream-Read) | reads up to `b`'s capacity (64 KiB if it has none); 0 bytes is end of stream |
| [`await s.WriteAll( move( b ) )`](Modern-Aio-TcpStream-WriteAll) | writes all of `b` |
| `s.Shutdown( )`, `s.SetNoDelay( )`, `s.LocalAddress( )`, `s.PeerAddress( )`, [`s.Close( )`](Modern-Aio-TcpStream-Close) | as std/net's |
| `u.Bind( addr )`, [`await u.SendTo( move( b ), addr )`](Modern-Aio-UdpSocket-SendTo) | UDP |
| [`await u.ReceiveFrom( move( b ) )`](Modern-Aio-UdpSocket-ReceiveFrom) | an `aio.Datagram`: `Bytes` and `Sender`. A datagram longer than `b` is `NET_MESSAGE_TOO_LONG` |

Errors are std/net's `NetError`, in a `Result`.

**[`aio.ReadLines( s )`](Modern-Aio-ReadLines)** is a stream's text a line at a time, for `for each await`. It takes an `aio.TcpStream`, or `@t` for an `aio.TlsStream`. Each element is an `aio.LineResult`: a line without its LF (a CR before it is dropped too), decoded from UTF-8. A last line with no LF is given when the peer closes. An error is the last element: the read's own, or `NET_MESSAGE_TOO_LONG` for a line past `maxLine` bytes (64 KiB by default).

```freebasic
for each await r in aio.ReadLines( conn )
    if r.IsOk( ) = false then print r.Failure( ).Message( ) : exit for
    print r.Value( )
next
```

## Blocking calls: Offload

A call that blocks -- a file read, a database driver, a name lookup -- would stop every task on the loop. With `-mt`, [`async.Offload`](Modern-Async-Offload) runs it on the goroutine pool and resumes the task with its result:

```freebasic
function CountLines( byval path as ustring ) as int64
    ' ... ordinary blocking file reads ...
end function

dim as int64 n = await async.Offload( of int64, ustring )( @CountLines, "big.log" )
```

The argument is copied in and the result copied out. A task cancelled while its call runs ends at once; the call itself cannot be stopped, so it finishes on the pool and its result is dropped.

## Files: std/aio

With `-mt`, [`aio.ReadAllText`](Modern-Aio-ReadAllText), [`ReadAllBytes`](Modern-Aio-ReadAllBytes), [`WriteAllText`](Modern-Aio-WriteAllText) and [`WriteAllBytes`](Modern-Aio-WriteAllBytes) are std/fs's calls of the same names, awaited. They run on the goroutine pool through `Offload`, so the loop goes on while the disk works:

```freebasic
#import "std/aio"
#import "std/async"
#import "std/fs"

async function Main( ) as int32
    dim as ustring p = fs.PathJoin( fs.TempDir( ).Value( ), "notes.txt" )
    dim as fs.FsResultBool w = await aio.WriteAllText( p, "buy milk" )
    dim as fs.FsResultUStr t = await aio.ReadAllText( p )
    if t.IsOk( ) then print t.Value( )
    dim as fs.FsResultUStr gone = await aio.ReadAllText( p & ".missing" )
    if gone.IsOk( ) = false then print gone.Failure( ).Message( )
    discard fs.RemoveFile( p )
    return 0
end function

discard async.Run( Main( ) )
```

```
buy milk
no such file or directory
```

The results and errors are std/fs's. `ReadAllBytes( path )` gives an `aio.FileResult`, the bytes in an `Array( of ubyte )`; `WriteAllBytes( path, move( b ) )` takes the buffer. The bytes are copied to the pool and back.

## TLS and HTTP

[`aio.TlsStream`](Modern-Aio-TlsStream) is TLS over an `aio.TcpStream`: [`await t.Connect( tcp, "example.com", cfg )`](Modern-Aio-TlsStream-Connect) or [`await t.Accept( tcp, cfg )`](Modern-Aio-TlsStream-Accept), then [`Read`](Modern-Aio-TlsStream-Read) and [`WriteAll`](Modern-Aio-TlsStream-WriteAll) with owned buffers, as the stream's own. The handshake reports `tls.TlsError`; reads and writes report `net.NetError`. One read and one write may be under way at once. A cancelled write closes the stream, since half a record cannot be taken back.

std/http has two awaited sides:
- **[`http.AsyncClient`](Modern-Http-AsyncClient)** has the `Client`'s settings and rules, with [`Send`](Modern-Http-AsyncClient-Send), [`Fetch`](Modern-Http-AsyncClient-Fetch), `Head` and `Post` awaited; [`http.FetchAsync`](Modern-Http-FetchAsync) and [`http.PostAsync`](Modern-Http-PostAsync) are the shorthands. It needs `-mt`, because a host name is looked up on the pool. **[`Open`](Modern-Http-AsyncClient-Open)** gives the head only, an [`http.AsyncResponse`](Modern-Http-AsyncResponse), whose [`Body( )`](Modern-Http-AsyncResponse-Body) is a stream of chunks read as they arrive:

  ```freebasic
  dim as http.HttpResultAsyncResponse r = await cl.Open( http.Request( "GET", url ) )
  if r.IsOk( ) then
      for each await ch in r.Value( ).Body( )
          if ch.IsOk( ) = false then print ch.Failure( ).Message( ) : exit for
          total += ch.Value( ).Count( )
      next
  end if
  ```
- **[`http.Server`](Modern-Http-Server)** needs no `-mt`: each connection is a task on the loop that runs `Serve`. Its `Handler` is an async function that takes the request by value and gives a `Response`. With `Loops` above 1 (and `-mt`) it serves on that many loops: see [Many loops](#many-loops).

```freebasic
#import "std/async"
#import "std/http"

async function Greet( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    if req.Path( ) = "/hello" then
        r.StatusCode = 200
        dim as ustring who = req.Query( )
        if len( who ) = 0 then who = "world"
        r.SetBody( "hello, " & who )
    elseif req.Method = "POST" then
        r.StatusCode = 201
        r.SetBody( "stored " & req.Body.Count( ) & " bytes" )
    else
        r.StatusCode = 404
    end if
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Greet
    dim as http.HttpResultBool b = srv.Listen( "127.0.0.1:0" )        ' port 0: any free port
    if b.IsOk( ) = false then print b.Failure( ).Message( ) : return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )

    dim as ustring url = "http://127.0.0.1:" & srv.Port( )
    dim as http.AsyncClient c
    dim as http.HttpResultResponse r = await c.Fetch( url & "/hello?tiko" )
    if r.IsOk( ) then print r.Value( ).StatusCode; " "; r.Value( ).Text( )
    r = await c.Post( url & "/notes", "text/plain", "buy milk" )
    if r.IsOk( ) then print r.Value( ).StatusCode; " "; r.Value( ).Text( )
    r = await c.Fetch( url & "/missing" )
    if r.IsOk( ) then print r.Value( ).StatusCode

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

```
 200 hello, tiko
 201 stored 8 bytes
 404
```

Built with `-mt` for the client. The three requests share one connection.
- The server reads each request whole before the handler runs.
- It refuses what it cannot take: 400, 413, 431 or 501, and 500 for a reply it cannot send.
- [`Close`](Modern-Http-Server-Close) stops it, and cancels any handler still running.

[HTTP and TLS](Category-Http#async-asyncclient-and-server) has the details.

## Many loops

A loop runs on one thread. **[`async.RunLoops( n, @Entry )`](Modern-Async-RunLoops)** runs `n` of them, one per thread -- this thread is loop 0 -- with `Entry( index )` as each loop's first task, and returns when every one has ended: the first non-zero result, else 0. `n` of 0 is one per hardware thread ([`async.LoopCount( )`](Modern-Async-LoopCount)). It needs `-mt`.

Nothing is shared between loops by default. A task stays on the loop that first ran it, so tasks on one loop still never race; tasks on two loops do, and data they share needs a mutex, an [atomic](Category-Atomics) or a channel. **[`async.Post( lp, @Fn, arg )`](Modern-Async-Post)** runs `Fn( arg )` on loop `lp`'s thread at its next turn, from any thread -- the way work, or a socket, goes from one loop to another. [`async.CurrentLoop( )`](Modern-Async-CurrentLoop) gives the loop a task runs on.

```freebasic
#cmdline "-mt"
#import "std/async"
#include once "fbatomic.bi"
using FB

dim shared as async.EventLoop ptr loops( 0 to 3 )
dim shared as Atomic( of int32 ) ready( 0 to 3 )
dim shared as int32 got( 0 to 3 )

sub Hello( byval arg as any ptr )                ' runs on the loop it was posted to
    got( cast( integer, arg ) ) += 1
end sub

async function Worker( byval index as int32 ) as int32
    loops( index ) = async.CurrentLoop( )
    ready( index ).Store( 1, MemoryOrder.Release )
    if index = 0 then
        for i as int32 = 1 to 3
            while ready( i ).Load( MemoryOrder.Acquire ) = 0
                await async.Delay( 1 )
            wend
            async.Post( loops( i ), @Hello, cast( any ptr, cast( integer, i ) ) )
        next
    else
        while got( index ) = 0                   ' written by Hello, on this loop's thread
            await async.Delay( 1 )
        wend
    end if
    return 0
end function

print async.RunLoops( 4, @Worker )
print got( 1 ); got( 2 ); got( 3 )
```

```
 0
 1 1 1
```

- The loop posted to must still be running; a Post to a loop that has ended is undefined.
- A socket belongs to the loop that first uses it. It may go to another loop only before that, handed over whole, as `http.Server` does with the connections it accepts.
- On Linux and Android, `aio.TcpListener.Bind( addr, backlog, dualStack, reusePort )` lets one listener per loop share a port, and the kernel spreads connections over them (`SO_REUSEPORT`).
- `http.Server.Loops` does all of this for HTTP: [HTTP and TLS](Category-Http#async-asyncclient-and-server).

Under `-mt` every string assignment takes one process-wide lock, so string-heavy work stops scaling at a few loops: std/http's server peaks at four on a 16-core machine (`bench/http10k/RESULTS.md`).

## UI loops

A UI thread waits in its own message loop, not in `async.Run`. So the loop is **hosted**: the UI's pump drives it, a handler starts a task with `async.Start`, and the code after each `await` runs on the UI thread again -- free to touch the windows.

**Win32.** `async.Win32Open( )` gives the thread a loop driven by its messages; the program's `GetMessage` loop stays as it is:

```freebasic
#import "std/async"

type MSG_
    as any ptr hwnd
    as uint32 message
    as uinteger wParam
    as integer lParam
    as uint32 time_
    as int32 x, y
    as uint32 private_
end type

extern "Windows"
    declare function GetMessageA( byval m as MSG_ ptr, byval hwnd as any ptr, byval lo as uint32, byval hi as uint32 ) as long
    declare function DispatchMessageA( byval m as MSG_ ptr ) as integer
    declare sub PostQuitMessage( byval code as long )
end extern

async sub Countdown( )
    for i as int32 = 3 to 1 step -1
        print i
        await async.Delay( 100 )        ' the message loop keeps running meanwhile
    next
    print "done"
    PostQuitMessage( 0 )
end sub

async.Win32Open( )                      ' this thread's loop, driven by its messages
discard async.StartSub( Countdown( ) )

dim as MSG_ m
while GetMessageA( @m, 0, 0, 0 ) > 0
    DispatchMessageA( @m )
wend
async.Win32Close( )
```

```
 3
 2
 1
done
```

**tkControls.** `tkAsync_Init( )` after `tkApp_Init( )`, from `vendor/tkControls/tkAsync`; `tkApp_Run`'s shutdown cancels what is still pending. It is the same on Windows, Linux, macOS and Android. `examples/tkControls/tkAsync/demo.tiko` is a whole program:

```freebasic
async sub Job( )
    dim as UiRestore ui                     ' its destructor enables Start again, cancelled or not
    for i as long = 1 to 20
        await async.Delay( 25 )
        tkProgressBar_SetPos( gBar, i * 5 ) ' the UI thread again
    next
end sub

sub Start_Click( byval hButton as TK_WIDGET ptr, byval id as long )
    tkWidget_Enable( gBtnStart, false )      ' a second click would start a second job
    gJob = async.StartSub( Job( ) )         ' kept, for Cancel
end sub
```

**Re-entrancy is the hazard**, as in any UI: a button clicked twice starts two tasks. Disable the control, await, enable it again -- with the enabling in a destructor or a `defer`, so a cancelled task does it too -- and keep the task to `Cancel` it.

**Another UI.** [`async.HostOpen( wake, arg )`](Modern-Async-HostOpen) makes the thread's loop and gives it a wake that may be called from any thread. The wake queues a call to [`async.HostDrain( lp )`](Modern-Async-HostDrain) on the UI thread, which runs what is ready and returns the milliseconds to the next timer (`-1`: none), for one timer of the UI's own. [`async.HostClose( lp )`](Modern-Async-HostClose) ends it, cancelling what is pending. Sockets work under any of them: a small thread of the loop's own waits on the operating system and wakes the UI, and it needs no `-mt`.

## Goroutines and channels

With `-mt` and `#import "std/tasks"`, a task works with [goroutines and channels](Category-Goroutines-and-Channels) without blocking its loop:

```freebasic
#import "std/async"
#import "std/tasks"

using tasks

function Checksum( byval text as ustring ) as int32      ' runs on the goroutine pool
    dim as int32 sum = 0
    for i as int32 = 1 to len( text )
        sum += asc( text, i )
    next
    return sum
end function

sub Producer( byval ch as Channel( of int32 ) )
    for i as int32 = 1 to 3
        ch.Send( i )
    next
    ch.Close( )
end sub

async function Main( ) as int32
    dim as int32 sum = await spawn Checksum( "tiko" )   ' a goroutine; the task waits for it

    dim as Channel( of int32 ) nums = Channel( of int32 )( 0 )
    spawn Producer( nums )
    dim as int32 v, total = 0
    while await nums.ReceiveAsync( v )                  ' false once closed and empty
        total += v
    wend

    dim as Channel( of ustring ) words = Channel( of ustring )( 0 )
    dim as ustring w
    select channel                                      ' waits as the task, not the thread
    case receive w from words
        print "word: "; w
    case timeout 50
        print "no word yet"
    end select

    print sum, total
    return 0
end function

print async.Run( Main( ) )
```

```
no word yet
 439           6
 0
```

- `await spawn F( args )` runs `F` as a goroutine and waits for its result. The arguments are copied in, as `spawn` copies them, and `F` is what `spawn` accepts: a sub or function declared at module level, with no `byref` parameter. A sub gives no value.
- [`await ch.ReceiveAsync( v )`](Modern-Chan-Channel-ReceiveAsync) and [`await ch.SendAsync( v )`](Modern-Chan-Channel-SendAsync) are `Receive` and `Send` for a task. The other end may be a goroutine or another task. `ReceiveAsync` gives `false` once the channel is closed and empty; `SendAsync` on a closed channel is an error, as `Send` is.
- `select channel` in an async procedure waits as the task, and its cases may `await`. `case timeout` is a loop timer.
- A task cancelled at any of these ends at once. A waiting receive, send or select leaves its channels' queues. A goroutine already running finishes on the pool, and its result is dropped.

## Writing an awaitable

Anything with this shape can be awaited:

```freebasic
type MyAwaiter
    declare function GetAwaiter( ) as MyAwaiter              ' or another type W
    declare function IsReady( ) as boolean                   ' true: no suspension
    declare function Suspend( byref k as async.Resumer ) as boolean   ' false: go on at once
    declare function Result( ) as T                          ' a sub for no value
end type
```

`Suspend` keeps `k`, an [`async.Resumer`](Modern-Async-Resumer), and calls [`k.Resume( )`](Modern-Async-Resumer-Resume) once, later, to put the task back on its loop. A second `Resume` is runtime error 1, and so is resuming a task that has finished.

To resume from **another thread**, call [`k.Hold( )`](Modern-Async-Resumer-Hold) in `Suspend` first: the loop then waits for that task even when it has nothing else to do, and `k.Resume( )` may come from any thread. A held task that is cancelled instead calls [`k.Unhold( )`](Modern-Async-Resumer-Unhold) from its awaiter's destructor.

## Limits

- One loop per thread, and one hosted (UI) loop per process. Strings take one process-wide lock under `-mt`, which caps how far [many loops](#many-loops) scale.
- No Unix-domain sockets yet. Files are std/fs's calls on the pool (`aio.ReadAllText` and the rest), not overlapped I/O.
- An async generator's `for each await` takes one name by value: no `byref`, no name list.
- A task always runs on its loop's thread. Other threads reach it through `await spawn`, async channels, `Offload` and a held `Resumer`.

<!-- finder:start -->

## API reference

Every entry, grouped by task. [Running things at once](Functions-Concurrency) lists them beside the rest of the area.

### Send and receive values

| Function | What it does | From |
|---|---|---|
| [Channel.SendAsync](Modern-Chan-Channel-SendAsync) | Sends a value from an async procedure, the task waiting rather than the thread. | `std/tasks` |
| [Channel.ReceiveAsync](Modern-Chan-Channel-ReceiveAsync) | Receives a value in an async procedure, the task waiting; false once closed and drained. | `std/tasks` |

### Run async procedures as tasks

| Function | What it does | From |
|---|---|---|
| [Run](Modern-Async-Run) | Runs a loop on this thread until a task is done, then returns the task's value. | `std/async` |
| [RunSub](Modern-Async-RunSub) | Runs a loop on this thread until an async sub's task is done. | `std/async` |
| [Start](Modern-Async-Start) | Schedules a task on the current loop and returns it; it runs from the loop's next turn. | `std/async` |
| [StartSub](Modern-Async-StartSub) | Schedules an async sub's task on the current loop and returns it. | `std/async` |
| [Task](Modern-Async-Task) | Holds an async procedure's work, started or not; await it for its value or its end. | `std/async` |
| [Task.Result](Modern-Async-Task-Result) | Returns the value of a task that is done; runtime error 1 if it is not. | `std/async` |
| [Task.IsDone](Modern-Async-Task-IsDone) | Returns true once a task has finished with a value; false while pending or if cancelled. | `std/async` |

### Wait inside an async procedure

| Function | What it does | From |
|---|---|---|
| [Delay](Modern-Async-Delay) | Returns a timer to await: the task waits ms milliseconds while the loop runs others. | `std/async` |
| [Yield](Modern-Async-Yield) | Returns an awaitable that gives up one turn: every task already ready runs first. | `std/async` |
| [Offload](Modern-Async-Offload) | Runs a blocking function on the goroutine pool and gives its result to the awaiting task. | `std/async` |

### Wait for several tasks at once

| Function | What it does | From |
|---|---|---|
| [WhenAll](Modern-Async-WhenAll) | Starts two or three tasks together and gives all their values as a tuple. | `std/async` |
| [WhenAny](Modern-Async-WhenAny) | Starts two or three tasks and gives the index and value of the first to finish. | `std/async` |
| [WithTimeout](Modern-Async-WithTimeout) | Gives a task's value as an Optional, or None and the task cancelled if it takes too long. | `std/async` |
| [TaskGroup](Modern-Async-TaskGroup) | Holds child tasks started together and joined explicitly; dropped, it cancels the rest. | `std/async` |
| [TaskGroup.Start](Modern-Async-TaskGroup-Start) | Starts a task on the current loop and adds it to the group. | `std/async` |
| [TaskGroup.JoinAll](Modern-Async-TaskGroup-JoinAll) | Returns a task that waits for every child, in the order started. | `std/async` |
| [TaskGroup.Count](Modern-Async-TaskGroup-Count) | Returns how many children have been started into the group, done or not. | `std/async` |
| [TaskGroup.Item](Modern-Async-TaskGroup-Item) | Returns a handle to the child at an index, counting from 0 in the order started. | `std/async` |
| [TaskGroup.GetAsyncIterator](Modern-Async-TaskGroup-GetAsyncIterator) | Returns the walk that for each await uses to give each child as it settles. | `std/async` |

### Cancel a task, or see that it was

| Function | What it does | From |
|---|---|---|
| [WithTimeout](Modern-Async-WithTimeout) | Gives a task's value as an Optional, or None and the task cancelled if it takes too long. | `std/async` |
| [IsCancelled](Modern-Async-IsCancelled) | Returns true inside a running task that has been asked to stop. | `std/async` |
| [Outcome](Modern-Async-Outcome) | Returns an awaitable that gives a task's value as an Optional, None if it was cancelled. | `std/async` |
| [Task.Cancel](Modern-Async-Task-Cancel) | Cancels a task: it is destroyed where it waits, running its destructors and defers. | `std/async` |
| [Task.IsCancelled](Modern-Async-Task-IsCancelled) | Returns true once a task has been cancelled and destroyed. | `std/async` |

### Walk an async stream

| Function | What it does | From |
|---|---|---|
| [TaskGroup.GetAsyncIterator](Modern-Async-TaskGroup-GetAsyncIterator) | Returns the walk that for each await uses to give each child as it settles. | `std/async` |
| [AsyncStream](Modern-Async-AsyncStream) | Holds an async generator's elements, produced one at a time as for each await asks. | `std/async` |
| [AsyncStream.GetAsyncIterator](Modern-Async-AsyncStream-GetAsyncIterator) | Returns the walk over a stream: await MoveNextAsync for each element, then read Value. | `std/async` |

### Run loops on several threads or under a UI

| Function | What it does | From |
|---|---|---|
| [RunLoops](Modern-Async-RunLoops) | Runs n loops, one per thread, each with its own first task; returns when all have ended. | `std/async` |
| [Post](Modern-Async-Post) | Runs a sub on a given loop's thread at its next turn, from any thread. | `std/async` |
| [LoopCount](Modern-Async-LoopCount) | Returns how many loops RunLoops( 0, ... ) runs: one per hardware thread. | `std/async` |
| [CurrentLoop](Modern-Async-CurrentLoop) | Returns the loop running on this thread, or 0 when there is none. | `std/async` |
| [HostOpen](Modern-Async-HostOpen) | Makes a loop on this thread that a UI's own event pump drives, and returns it. | `std/async` |
| [HostDrain](Modern-Async-HostDrain) | Runs what a hosted loop has ready and returns the milliseconds to its next timer. | `std/async` |
| [HostClose](Modern-Async-HostClose) | Ends a hosted loop, cancelling every task still pending so that its cleanup runs. | `std/async` |

### Write your own awaitable

| Function | What it does | From |
|---|---|---|
| [Resumer](Modern-Async-Resumer) | Holds the handle an awaiter keeps to put its suspended task back on the loop. | `std/async` |
| [Resumer.Resume](Modern-Async-Resumer-Resume) | Puts the suspended task back on its loop's ready queue; called once per suspension. | `std/async` |
| [Resumer.Hold](Modern-Async-Resumer-Hold) | Marks the task as waiting for a Resume from another thread or from I/O. | `std/async` |
| [Resumer.Unhold](Modern-Async-Resumer-Unhold) | Ends a hold with no Resume, when the wake will not come; on the loop's thread. | `std/async` |

### Change a shared value without a lock

| Function | What it does | From |
|---|---|---|
| [FB.Atomic](Category-Atomics) | Holds one value that threads read and change in indivisible steps, with a memory order. | `fbatomic.bi` |

### Also in this category

- [aio.Connect](Modern-Aio-Connect)
- [aio.ConnectHost](Modern-Aio-ConnectHost)
- [aio.TcpListener](Modern-Aio-TcpListener)
- [aio.TcpListener.Bind](Modern-Aio-TcpListener-Bind)
- [aio.TcpListener.Accept](Modern-Aio-TcpListener-Accept)
- [aio.TcpStream](Modern-Aio-TcpStream)
- [aio.TcpStream.Read](Modern-Aio-TcpStream-Read)
- [aio.TcpStream.WriteAll](Modern-Aio-TcpStream-WriteAll)
- [aio.TcpStream.Close](Modern-Aio-TcpStream-Close)
- [aio.UdpSocket](Modern-Aio-UdpSocket)
- [aio.UdpSocket.SendTo](Modern-Aio-UdpSocket-SendTo)
- [aio.UdpSocket.ReceiveFrom](Modern-Aio-UdpSocket-ReceiveFrom)
- [aio.TlsStream](Modern-Aio-TlsStream)
- [aio.TlsStream.Connect](Modern-Aio-TlsStream-Connect)
- [aio.TlsStream.Accept](Modern-Aio-TlsStream-Accept)
- [aio.TlsStream.Read](Modern-Aio-TlsStream-Read)
- [aio.TlsStream.WriteAll](Modern-Aio-TlsStream-WriteAll)
- [aio.TlsStream.Close](Modern-Aio-TlsStream-Close)
- [aio.ReadAllText](Modern-Aio-ReadAllText)
- [aio.ReadAllBytes](Modern-Aio-ReadAllBytes)
- [aio.WriteAllText](Modern-Aio-WriteAllText)
- [aio.WriteAllBytes](Modern-Aio-WriteAllBytes)
- [aio.ReadLines](Modern-Aio-ReadLines)

<!-- finder:end -->

## See Also

- [Async and Await Tutorial](Modern-Async-Await-Tutorial)
- [Goroutines and Channels](Category-Goroutines-and-Channels)
- [Networking](Category-Net)
- [Defer](Category-Defer)
- [Error Propagation](Category-Error-Propagation)
- [Lambdas](Category-Lambdas)
- [Generators](Category-Iterators#generators), and [async streams](#async-streams)
