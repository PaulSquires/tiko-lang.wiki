[Home](Home) › [Async and Await](Category-Async-Await) › **TlsStream.Close**

# TlsStream.Close

Returns a task that sends close_notify, then lets the TCP handle go.

## Syntax

```freebasic
dim as tls.TlsResultBool r = await t.Close( )
```

## Notes

- Tells the peer the stream is ending, so its next read gives 0 bytes, then releases the stream's handle on the TCP connection. The socket closes with its last handle.
- `IsOpen( )` is false afterwards, and reads and writes fail with `NET_CLOSED`.
- `t.Abort( )` lets the handle go at once, without `close_notify`; it does not wait.
- The examples need `localhost.crt` and `localhost.key`: see [TlsStream](Modern-Aio-TlsStream).

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
#import "std/tls"
using containers

dim shared as tls.TlsConfig serverCfg, clientCfg

async function ServeUntilEnd( byval c as aio.TcpStream ) as ustring
    dim as aio.TlsStream t
    if ( await t.Accept( c, serverCfg ) ).IsOk( ) = false then return "no handshake"
    dim as aio.BufResult r = await t.Read( Array( of ubyte )( ) )
    if r.IsOk( ) andalso ( r.Value( ).Count( ) = 0 ) then return "the client closed"
    return "something else"
end function

async function Main( ) as int32
    if serverCfg.SetIdentityFiles( "localhost.crt", "localhost.key" ).IsOk( ) = false then print "no localhost.crt / .key" : return 1
    if clientCfg.AddRootFile( "localhost.crt" ).IsOk( ) = false then return 1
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
    dim as async.Task( of ustring ) server = async.Start( ServeUntilEnd( peer ) )
    peer.Close( )                         '' the task has its own handle

    dim as aio.TlsStream t
    if ( await t.Connect( s, "localhost", clientCfg ) ).IsOk( ) = false then return 1
    print t.IsOpen( )
    dim as tls.TlsResultBool c = await t.Close( )
    print c.IsOk( ), t.IsOpen( )
    print await server
    dim as aio.BufResult r = await t.Read( Array( of ubyte )( ) )
    print "read after Close fails: "; cbool( r.IsOk( ) = false )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
true
true          false
the client closed
read after Close fails: true
 0
```

## See Also

- [TlsStream](Modern-Aio-TlsStream)
- [TcpStream.Close](Modern-Aio-TcpStream-Close)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
