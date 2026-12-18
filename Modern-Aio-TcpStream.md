[Home](Home) › [Async and Await](Category-Async-Await) › **TcpStream**

# TcpStream

Holds a TCP connection whose reads and writes are awaited, with owned buffers.

## Syntax

```freebasic
dim as aio.TcpStream s = r.Value( )
dim as aio.BufResult got = await s.Read( move( buf ) )
dim as aio.BufResult put = await s.WriteAll( move( buf ) )
```

## Notes

- From [Connect](Modern-Aio-Connect), [ConnectHost](Modern-Aio-ConnectHost) or [TcpListener.Accept](Modern-Aio-TcpListener-Accept). Not std/net's blocking `TcpStream`.
- **Owned buffers.** [Read](Modern-Aio-TcpStream-Read) and [WriteAll](Modern-Aio-TcpStream-WriteAll) take an `Array( of ubyte )` by value (hand it over with `move`) and give it back in their `aio.BufResult`. While the operation is pending the operating system may write into it, so nothing else may hold it. A task cancelled at that `await` is destroyed at once, but the buffer stays with the operation until the operating system is done.
- **A handle.** Copies share the socket; the last to go closes it. [Close](Modern-Aio-TcpStream-Close) lets one handle go. A `StreamResult` holding the stream is a handle too.
- One read and one write at a time: two tasks reading the same stream at once is runtime error 1. A read and a write may run together.
- Also `Shutdown( how )`, `SetNoDelay( on )`, `LocalAddress( )`, `PeerAddress( )` and `IsOpen( )`, as std/net's. Errors are `net.NetError`.
- [ReadLines](Modern-Aio-ReadLines) reads it a line at a time.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

'' Echoes everything back until the client closes.
async sub Echo( byval c as aio.TcpStream )
    dim as Array( of ubyte ) b
    while true
        dim as aio.BufResult r = await c.Read( move( b ) )
        if r.IsOk( ) = false then exit while
        b = r.Value( )
        if b.Count( ) = 0 then exit while          '' the peer closed
        r = await c.WriteAll( move( b ) )
        if r.IsOk( ) = false then exit while
        b = r.Value( )
        b.SetCount( 0 )
    wend
end sub

async function Main( ) as int32
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as aio.TcpStream s, peer
    scope                                '' a StreamResult holds a handle too: let it go
        dim as aio.StreamResult cr = await aio.Connect( l.LocalAddress( ).Value( ) )
        dim as aio.StreamResult ar = await l.Accept( )
        if ( cr.IsOk( ) = false ) orelse ( ar.IsOk( ) = false ) then return 1
        s = cr.Value( )
        peer = ar.Value( )
    end scope
    dim as async.Task server = async.StartSub( Echo( peer ) )
    peer.Close( )                         '' the task has its own handle

    discard s.SetNoDelay( true )
    dim as Array( of ubyte ) msg
    for each ch as ubyte in "ping"
        msg.Push( ch )
    next
    dim as aio.BufResult w = await s.WriteAll( move( msg ) )
    if w.IsOk( ) = false then return 1
    dim as aio.BufResult r = await s.Read( w.Value( ) )   '' the same buffer goes back in
    if r.IsOk( ) = false then return 1
    for each ch as ubyte in r.Value( )
        print chr( ch );
    next
    print
    s.Close( )                           '' Echo reads 0 bytes and ends
    await server
    print "closed"
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
ping
closed
 0
```

## See Also

- [TcpStream.Read](Modern-Aio-TcpStream-Read)
- [TcpStream.WriteAll](Modern-Aio-TcpStream-WriteAll)
- [TcpStream.Close](Modern-Aio-TcpStream-Close)
- [TlsStream](Modern-Aio-TlsStream)
- [Async and Await](Category-Async-Await#sockets-stdaio)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
