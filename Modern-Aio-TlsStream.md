[Home](Home) › [Async and Await](Category-Async-Await) › **TlsStream**

# TlsStream

Holds a TLS connection over an aio.TcpStream; the handshake, reads and writes are awaited.

## Syntax

```freebasic
dim as aio.TlsStream t
dim as tls.TlsResultBool h = await t.Connect( tcp, serverName, cfg )     '' or t.Accept( tcp, cfg )
dim as aio.BufResult r = await t.Read( move( buf ) )
```

## Notes

- The same TLS as std/tls (SChannel on Windows, OpenSSL 3 on Linux and macOS), with the same checks and errors, over an [aio.TcpStream](Modern-Aio-TcpStream).
- [Connect](Modern-Aio-TlsStream-Connect) shakes hands as a client, [Accept](Modern-Aio-TlsStream-Accept) as a server. Both take a `tls.TlsConfig`: trusted roots for a client, a certificate and key for a server. With `-mt`, `ConnectHost( host, port, cfg )` makes the TCP connection too.
- [Read](Modern-Aio-TlsStream-Read) and [WriteAll](Modern-Aio-TlsStream-WriteAll) take owned buffers, as the TCP stream's do. [Close](Modern-Aio-TlsStream-Close) sends `close_notify`; `Abort( )` drops the connection without it.
- The handshake reports `tls.TlsError`; reads and writes report `net.NetError`.
- One read and one write may be under way at once. A write cancelled midway closes the stream, since half a record cannot be taken back. A cancelled read loses nothing.
- **Not copyable**: pass it `byref` or by pointer. `Protocol( )` is `"TLSv1.2"` or `"TLSv1.3"`, `ServerName( )` the name a client verified, and the field `Tcp` the connection underneath.
- The examples on these pages need `localhost.crt` and `localhost.key` in the current folder: a self-signed certificate for `localhost` and `127.0.0.1` and its key, which the client trusts as its root. OpenSSL 3 makes them:

  ```
  openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 3650 -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" -keyout localhost.key -out localhost.crt
  ```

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
    dim as tls.TlsResultBool h = await t.Accept( c, serverCfg )
    if h.IsOk( ) = false then print "server: "; h.Failure( ).Message( ) : exit sub
    dim as Array( of ubyte ) b
    for each ch as ubyte in "hello over TLS"
        b.Push( ch )
    next
    discard await t.WriteAll( move( b ) )
    discard await t.Close( )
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
    dim as async.Task server = async.StartSub( Serve( peer ) )
    peer.Close( )                         '' the task has its own handle

    dim as aio.TlsStream t
    dim as tls.TlsResultBool h = await t.Connect( s, "localhost", clientCfg )
    if h.IsOk( ) = false then print h.Failure( ).Message( ) : return 1
    print "verified: "; t.ServerName( )
    dim as aio.BufResult r = await t.Read( Array( of ubyte )( ) )
    if r.IsOk( ) then
        for each ch as ubyte in r.Value( )
            print chr( ch );
        next
        print
    end if
    discard await t.Close( )
    await server
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
verified: localhost
hello over TLS
 0
```

## See Also

- [TlsStream.Connect](Modern-Aio-TlsStream-Connect)
- [TlsStream.Accept](Modern-Aio-TlsStream-Accept)
- [TcpStream](Modern-Aio-TcpStream)
- [HTTP and TLS](Category-Http#tls-on-its-own)
- [Async and Await](Category-Async-Await#tls-and-http)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
