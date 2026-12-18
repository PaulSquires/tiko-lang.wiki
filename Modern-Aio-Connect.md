[Home](Home) › [Async and Await](Category-Async-Await) › **Connect**

# Connect

Returns an awaitable that opens a TCP connection to an address, giving a StreamResult.

## Syntax

```freebasic
dim as aio.StreamResult r = await aio.Connect( addr )
```

## Notes

- `addr` is a `net.SocketAddress`. The result is an `aio.StreamResult`: `Result( of aio.TcpStream, net.NetError )`.
- The connect waits on the loop's reactor, so other tasks run meanwhile. A task cancelled while it waits is destroyed and the half-made socket closed.
- Needs no `-mt`. For a host name, use [ConnectHost](Modern-Aio-ConnectHost).
- The stream belongs to the loop that connected it.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

async sub Greeter( byval l as aio.TcpListener )
    dim as aio.StreamResult a = await l.Accept( )
    if a.IsOk( ) = false then exit sub
    dim as aio.TcpStream c = a.Value( )
    dim as Array( of ubyte ) b
    for each ch as ubyte in "hi there"
        b.Push( ch )
    next
    discard await c.WriteAll( move( b ) )
end sub                                  '' c goes: the connection closes

async function Main( ) as int32
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as async.Task g = async.StartSub( Greeter( l ) )

    dim as aio.StreamResult r = await aio.Connect( l.LocalAddress( ).Value( ) )
    if r.IsOk( ) = false then print r.Failure( ).Message( ) : return 1
    dim as aio.TcpStream s = r.Value( )
    print "peer is loopback: "; s.PeerAddress( ).Value( ).Ip.IsLoopback( )
    dim as aio.BufResult got = await s.Read( Array( of ubyte )( ) )
    if got.IsOk( ) then
        for each ch as ubyte in got.Value( )
            print chr( ch );
        next
        print
    end if
    await g
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
peer is loopback: true
hi there
 0
```

## See Also

- [ConnectHost](Modern-Aio-ConnectHost)
- [TcpStream](Modern-Aio-TcpStream)
- [TcpListener](Modern-Aio-TcpListener)
- [Async and Await](Category-Async-Await#sockets-stdaio)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
