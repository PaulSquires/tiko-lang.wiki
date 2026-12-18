[Home](Home) › [Async and Await](Category-Async-Await) › **TlsStream.WriteAll**

# TlsStream.WriteAll

Returns a task that encrypts and sends every byte of an owned buffer, then gives it back.

## Syntax

```freebasic
dim as aio.BufResult r = await t.WriteAll( move( buf ) )
```

## Notes

- Encrypts all `Count` bytes into TLS records and sends them; the buffer comes back unchanged.
- **A write cancelled midway closes the stream**, since part of a record may have gone and cannot be taken back. Whatever follows fails with `NET_CLOSED`.
- One write at a time; a read may run alongside.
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

'' Upper-cases what it reads and sends it back.
async sub Shouter( byval c as aio.TcpStream )
    dim as aio.TlsStream t
    if ( await t.Accept( c, serverCfg ) ).IsOk( ) = false then exit sub
    dim as Array( of ubyte ) b
    while true
        dim as aio.BufResult r = await t.Read( move( b ) )
        if r.IsOk( ) = false then exit while
        b = r.Value( )
        if b.Count( ) = 0 then exit while
        for i as int32 = 0 to b.Count( ) - 1
            if ( b[i] >= 97 ) andalso ( b[i] <= 122 ) then b[i] -= 32
        next
        r = await t.WriteAll( move( b ) )
        if r.IsOk( ) = false then exit while
        b = r.Value( )
        b.SetCount( 0 )
    wend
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
    discard async.StartSub( Shouter( peer ) )
    peer.Close( )                         '' the task has its own handle

    dim as aio.TlsStream t
    if ( await t.Connect( s, "localhost", clientCfg ) ).IsOk( ) = false then return 1
    dim as Array( of ubyte ) msg
    for each ch as ubyte in "quiet please"
        msg.Push( ch )
    next
    dim as aio.BufResult w = await t.WriteAll( move( msg ) )
    if w.IsOk( ) = false then return 1
    dim as aio.BufResult r = await t.Read( w.Value( ) )
    if r.IsOk( ) = false then return 1
    for each ch as ubyte in r.Value( )
        print chr( ch );
    next
    print
    discard await t.Close( )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
QUIET PLEASE
 0
```

## See Also

- [TlsStream.Read](Modern-Aio-TlsStream-Read)
- [TlsStream](Modern-Aio-TlsStream)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
