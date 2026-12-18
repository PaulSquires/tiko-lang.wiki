[Home](Home) › [Async and Await](Category-Async-Await) › **TlsStream.Accept**

# TlsStream.Accept

Returns a task that shakes hands as a TLS server over an accepted aio.TcpStream.

## Syntax

```freebasic
dim as tls.TlsResultBool h = await t.Accept( tcp, cfg )
```

## Notes

- `tcp` is a connection from [TcpListener.Accept](Modern-Aio-TcpListener-Accept). `cfg` must carry the server's certificate chain (leaf first) and its PKCS#8 private key: `SetIdentityPem( certPem, keyPem )` or `SetIdentityFiles( certPath, keyPath )`.
- Each connection gets its own `aio.TlsStream`, in the task that serves it; the config can be shared.
- A client that fails the handshake, or speaks no TLS, gives a `tls.TlsError`; the stream is closed.
- On Windows the private key is put into the user's key store for the life of the connection and deleted afterwards.
- For HTTPS, `http.Server`'s `Tls` field does this for you. The examples need `localhost.crt` and `localhost.key`: see [TlsStream](Modern-Aio-TlsStream).

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
#import "std/tls"
using containers

dim shared as tls.TlsConfig serverCfg

async sub Serve( byval c as aio.TcpStream )
    dim as aio.TlsStream t
    dim as tls.TlsResultBool h = await t.Accept( c, serverCfg )
    if h.IsOk( ) = false then print "handshake failed" : exit sub
    print "server: "; t.Protocol( )
    discard await t.Close( )
end sub

async sub AcceptAll( byval l as aio.TcpListener )
    while true
        dim as aio.StreamResult a = await l.Accept( )
        if a.IsOk( ) = false then exit sub
        discard async.StartSub( Serve( a.Value( ) ) )
    wend
end sub

async function Main( ) as int32
    dim as tls.TlsResultBool id = serverCfg.SetIdentityFiles( "localhost.crt", "localhost.key" )
    if id.IsOk( ) = false then print id.Failure( ).Message( ) : return 1
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as net.SocketAddress addr = l.LocalAddress( ).Value( )
    dim as async.Task server = async.StartSub( AcceptAll( l ) )

    dim as tls.TlsConfig cfg
    if cfg.AddRootFile( "localhost.crt" ).IsOk( ) = false then return 1
    dim as aio.StreamResult c = await aio.Connect( addr )
    if c.IsOk( ) = false then return 1
    dim as aio.TlsStream t
    dim as tls.TlsResultBool h = await t.Connect( c.Value( ), "localhost", cfg )
    print "client: "; h.IsOk( )
    discard await t.Close( )

    dim as aio.StreamResult raw = await aio.Connect( addr )    '' no TLS at all
    if raw.IsOk( ) = false then return 1
    dim as aio.TcpStream s = raw.Value( )
    dim as Array( of ubyte ) junk
    for each ch as ubyte in !"GET / HTTP/1.1\r\n\r\n"
        junk.Push( ch )
    next
    discard await s.WriteAll( move( junk ) )
    await async.Delay( 200 )
    server.Cancel( )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
client: true
server: TLSv1.3
handshake failed
 0
```

## See Also

- [TlsStream.Connect](Modern-Aio-TlsStream-Connect)
- [TlsStream](Modern-Aio-TlsStream)
- [Server](Modern-Http-Server)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
