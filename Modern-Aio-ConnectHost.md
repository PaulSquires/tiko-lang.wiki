[Home](Home) › [Async and Await](Category-Async-Await) › **ConnectHost**

# ConnectHost

Returns a task that looks up a host name and connects to the first address that answers.

## Syntax

```freebasic
dim as aio.StreamResult r = await aio.ConnectHost( host, port )
```

## Notes

- The name is resolved on the goroutine pool through [Offload](Modern-Async-Offload), since the lookup blocks; then each address is tried in turn with [Connect](Modern-Aio-Connect), as std/net's blocking `TcpStream.Connect( host, port )` does.
- An IP literal such as `"127.0.0.1"` needs no lookup and is used as it is.
- A name that does not resolve is a `NET_HOST_NOT_FOUND` failure; when every address fails, the last address's error is given.
- Needs `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/aio"
#import "std/async"
#import "std/net"

async sub AcceptOne( byval l as aio.TcpListener )
    dim as aio.StreamResult a = await l.Accept( )
    if a.IsOk( ) then print "accepted"
end sub

async function Main( ) as int32
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as ushort port = l.LocalAddress( ).Value( ).Port
    dim as async.Task t = async.StartSub( AcceptOne( l ) )

    dim as aio.StreamResult r = await aio.ConnectHost( "127.0.0.1", port )
    print "connected: "; r.IsOk( )
    await t

    return 0
end function

print async.Run( Main( ) )
```

Output:

```
accepted
connected: true
 0
```

## See Also

- [Connect](Modern-Aio-Connect)
- [Offload](Modern-Async-Offload)
- [TlsStream](Modern-Aio-TlsStream)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
