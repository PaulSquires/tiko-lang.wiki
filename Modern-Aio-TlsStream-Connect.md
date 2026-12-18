[Home](Home) › [Async and Await](Category-Async-Await) › **TlsStream.Connect**

# TlsStream.Connect

Returns a task that shakes hands as a TLS client over a connected aio.TcpStream.

## Syntax

```freebasic
dim as tls.TlsResultBool h = await t.Connect( tcp, serverName, cfg )
```

## Notes

- `tcp` is a connected [aio.TcpStream](Modern-Aio-TcpStream); the TLS stream shares its socket. `serverName` is the name the certificate must carry: a DNS name, or an IP address such as `"127.0.0.1"`.
- `cfg` is a `tls.TlsConfig`. A client checks that the chain ends at a trusted root (the system's, plus any `AddRootPem` / `AddRootFile`), that every certificate is in date, and that it names `serverName`.
- A failed check is a `tls.TlsError`: `TLS_CERT_UNTRUSTED`, `TLS_CERT_EXPIRED`, `TLS_CERT_NAME_MISMATCH` and the rest. A cancelled handshake leaves the stream closed.
- With `-mt`, `await t.ConnectHost( host, port, cfg )` looks the host up and connects first.
- The examples need `localhost.crt` and `localhost.key`: see [TlsStream](Modern-Aio-TlsStream).

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/net"
#import "std/tls"

dim shared as tls.TlsConfig serverCfg

async sub Serve( byval l as aio.TcpListener )
    while true
        dim as aio.StreamResult a = await l.Accept( )
        if a.IsOk( ) = false then exit sub
        dim as aio.TlsStream t
        discard await t.Accept( a.Value( ), serverCfg )
    wend
end sub

async function Shake( byval addr as net.SocketAddress, byval host as ustring, byval cfg as tls.TlsConfig ) as ustring
    dim as aio.StreamResult c = await aio.Connect( addr )
    if c.IsOk( ) = false then return c.Failure( ).Message( )
    dim as aio.TlsStream t
    dim as tls.TlsResultBool h = await t.Connect( c.Value( ), host, cfg )
    if h.IsOk( ) = false then
        select case h.Failure( ).Code( )
        case tls.TLS_CERT_UNTRUSTED : return "untrusted"
        case tls.TLS_CERT_NAME_MISMATCH : return "wrong name"
        case else : return h.Failure( ).Message( )
        end select
    end if
    discard await t.Close( )
    return "ok"
end function

async function Main( ) as int32
    if serverCfg.SetIdentityFiles( "localhost.crt", "localhost.key" ).IsOk( ) = false then print "no localhost.crt / .key" : return 1
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as net.SocketAddress addr = l.LocalAddress( ).Value( )
    dim as async.Task server = async.StartSub( Serve( l ) )

    dim as tls.TlsConfig trusting, plain
    if trusting.AddRootFile( "localhost.crt" ).IsOk( ) = false then return 1
    print "localhost: "; await Shake( addr, "localhost", trusting )
    print "127.0.0.1: "; await Shake( addr, "127.0.0.1", trusting )
    print "elsewhere: "; await Shake( addr, "example.com", trusting )
    print "no root:   "; await Shake( addr, "localhost", plain )
    server.Cancel( )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
localhost: ok
127.0.0.1: ok
elsewhere: wrong name
no root:   untrusted
 0
```

## See Also

- [TlsStream.Accept](Modern-Aio-TlsStream-Accept)
- [TlsStream](Modern-Aio-TlsStream)
- [HTTP and TLS](Category-Http#tls-on-its-own)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
