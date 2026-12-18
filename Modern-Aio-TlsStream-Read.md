[Home](Home) › [Async and Await](Category-Async-Await) › **TlsStream.Read**

# TlsStream.Read

Returns a task that reads decrypted bytes into an owned buffer; 0 bytes is the end.

## Syntax

```freebasic
dim as aio.BufResult r = await t.Read( move( buf ) )
```

## Notes

- Fills the buffer up to its `Capacity` (16 KiB when it has none) with decrypted bytes and gives it back with its `Count` set.
- **0 bytes is the end of the stream**: the peer sent `close_notify` or closed the connection.
- Errors are `net.NetError`; a record that does not decrypt is `NET_INVALID_DATA`.
- A cancelled read loses nothing: bytes already decrypted wait for the next read. One read at a time; a write may run alongside.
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

async sub Serve( byval c as aio.TcpStream )
    dim as aio.TlsStream t
    if ( await t.Accept( c, serverCfg ) ).IsOk( ) = false then exit sub
    dim as Array( of ubyte ) b
    b.Reserve( 100000 )
    b.SetCount( 100000 )
    discard await t.WriteAll( move( b ) )
    discard await t.Close( )             '' close_notify: the client reads 0
end sub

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
    discard async.StartSub( Serve( peer ) )
    peer.Close( )                         '' the task has its own handle

    dim as aio.TlsStream t
    if ( await t.Connect( s, "localhost", clientCfg ) ).IsOk( ) = false then return 1
    dim as Array( of ubyte ) b
    dim as int64 total = 0
    while true
        dim as aio.BufResult r = await t.Read( move( b ) )
        if r.IsOk( ) = false then print r.Failure( ).Message( ) : exit while
        b = r.Value( )
        if b.Count( ) = 0 then exit while
        total += b.Count( )
    wend
    print total; " bytes, then the end"
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
 100000 bytes, then the end
 0
```

## See Also

- [TlsStream.WriteAll](Modern-Aio-TlsStream-WriteAll)
- [ReadLines](Modern-Aio-ReadLines)
- [TlsStream](Modern-Aio-TlsStream)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
