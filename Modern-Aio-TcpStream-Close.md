[Home](Home) › [Async and Await](Category-Async-Await) › **TcpStream.Close**

# TcpStream.Close

Lets this handle go; the connection closes when its last handle does.

## Syntax

```freebasic
s.Close( )
```

## Notes

- A `TcpStream` is a shared handle. `Close( )` releases this one, and `IsOpen( )` turns false; another copy keeps the connection open, and so does a `StreamResult` still holding it.
- When the last handle goes, by `Close` or by its destructor, the socket closes and the peer's next read gives 0 bytes.
- To end only the sending side and keep reading, use `Shutdown` with `SHUTDOWN_WRITE`.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

async function ReadsEnd( byval c as aio.TcpStream ) as boolean
    dim as aio.BufResult r = await c.Read( Array( of ubyte )( ) )
    return r.IsOk( ) andalso ( r.Value( ).Count( ) = 0 )
end function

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
    dim as async.Task( of boolean ) watcher = async.Start( ReadsEnd( peer ) )
    peer.Close( )                         '' the task has its own handle

    dim as aio.TcpStream copy = s
    s.Close( )
    print s.IsOpen( ), copy.IsOpen( )
    await async.Delay( 50 )
    print "peer saw the end: "; watcher.IsDone( )
    copy.Close( )                        '' the last handle: the socket closes
    print "peer saw the end: "; await watcher
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
false          true
peer saw the end: false
peer saw the end: true
 0
```

## See Also

- [TcpStream](Modern-Aio-TcpStream)
- [TlsStream.Close](Modern-Aio-TlsStream-Close)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
