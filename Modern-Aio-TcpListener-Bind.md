[Home](Home) › [Async and Await](Category-Async-Await) › **TcpListener.Bind**

# TcpListener.Bind

Binds a listener to an address and starts listening; port 0 lets the system pick one.

## Syntax

```freebasic
dim as net.NetResultBool r = l.Bind( addr [, backlog [, dualStack [, reusePort ]]] )
```

## Notes

- `addr` is a `net.SocketAddress`; `net.SocketAddress( net.Loopback( ), 0 )` listens on 127.0.0.1 on a free port, and [LocalAddress](Modern-Aio-TcpListener) says which.
- `backlog` (128) is the queue of connections not yet accepted. `dualStack` (true) lets an IPv6 listener on `::` take IPv4 connections too.
- `reusePort` (false), on Linux and Android, lets one listener per loop share a port, and the kernel spreads connections over them (`SO_REUSEPORT`). See [RunLoops](Modern-Async-RunLoops).
- The socket is made by std/net's `Bind` and taken over by aio, so the options and errors are std/net's. Binding an open listener again is `NET_ALREADY_OPEN`.
- Bind does not wait, and is not awaited.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/net"

async function Main( ) as int32
    dim as aio.TcpListener l
    dim as net.NetResultBool r = l.Bind( net.SocketAddress( net.Loopback( ), 0 ) )
    print "bound: "; r.IsOk( ), l.IsOpen( )
    dim as net.SocketAddress a = l.LocalAddress( ).Value( )
    print "a port was picked: "; cbool( a.Port <> 0 )

    r = l.Bind( net.SocketAddress( net.Loopback( ), 0 ) )
    if r.IsOk( ) = false then print "again: "; cbool( r.Failure( ).Code( ) = net.NET_ALREADY_OPEN )

    dim as aio.TcpListener other
    r = other.Bind( a )                  '' the port is taken
    print "same port: "; r.IsOk( )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
bound: true    true
a port was picked: true
again: true
same port: false
 0
```

## See Also

- [TcpListener](Modern-Aio-TcpListener)
- [TcpListener.Accept](Modern-Aio-TcpListener-Accept)
- [Net](Category-Net)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
