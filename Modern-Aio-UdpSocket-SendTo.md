[Home](Home) › [Async and Await](Category-Async-Await) › **UdpSocket.SendTo**

# UdpSocket.SendTo

Returns an awaitable that sends a buffer as one datagram to an address.

## Syntax

```freebasic
dim as aio.BufResult r = await u.SendTo( move( buf ), dest )
```

## Notes

- All `Count` bytes go as one datagram to `dest`, a `net.SocketAddress`. The buffer comes back in the result.
- Success means the datagram was handed to the network, not that it arrived.
- A datagram larger than UDP allows (about 64 KiB) fails with `NET_MESSAGE_TOO_LONG`.
- The socket must be bound first: `Bind( net.SocketAddress( net.Loopback( ), 0 ) )` for a sender on the loopback.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

async function Main( ) as int32
    dim as aio.UdpSocket a, b
    if a.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    if b.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as net.SocketAddress dest = b.LocalAddress( ).Value( )

    dim as Array( of ubyte ) buf
    for n as int32 = 1 to 3
        buf.SetCount( 0 )
        for i as int32 = 1 to n * 100
            buf.Push( 0 )
        next
        dim as aio.BufResult r = await a.SendTo( move( buf ), dest )
        if r.IsOk( ) = false then print r.Failure( ).Message( ) : return 1
        buf = r.Value( )                 '' the buffer is back, for the next one
    next
    for n as int32 = 1 to 3
        dim as aio.DatagramResult d = await b.ReceiveFrom( Array( of ubyte )( ) )
        if d.IsOk( ) then print d.Value( ).Bytes.Count( ); " bytes"
    next
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
 100 bytes
 200 bytes
 300 bytes
 0
```

## See Also

- [UdpSocket.ReceiveFrom](Modern-Aio-UdpSocket-ReceiveFrom)
- [UdpSocket](Modern-Aio-UdpSocket)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
