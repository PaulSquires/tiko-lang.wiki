[Home](Home) › [Async and Await](Category-Async-Await) › **UdpSocket.ReceiveFrom**

# UdpSocket.ReceiveFrom

Returns an awaitable that waits for the next datagram and gives its bytes and its sender.

## Syntax

```freebasic
dim as aio.DatagramResult d = await u.ReceiveFrom( move( buf ) )
```

## Notes

- The result is an `aio.DatagramResult`, `Result( of aio.Datagram, net.NetError )`. An `aio.Datagram` has `Bytes`, the buffer back with its `Count` set, and `Sender`, a `net.SocketAddress` to reply to.
- The datagram is read into the buffer up to its `Capacity`; a buffer with none gets 64 KiB.
- **A datagram longer than the buffer is `NET_MESSAGE_TOO_LONG`, and is gone.** Size the buffer for the largest you expect.
- A task cancelled while it waits is destroyed; a datagram that arrives later stays queued.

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

    dim as Array( of ubyte ) msg
    for each ch as ubyte in "a datagram of 28 bytes, here"
        msg.Push( ch )
    next
    discard await a.SendTo( msg, b.LocalAddress( ).Value( ) )
    discard await a.SendTo( move( msg ), b.LocalAddress( ).Value( ) )

    dim as Array( of ubyte ) buf
    buf.Reserve( 64 )
    dim as aio.DatagramResult d = await b.ReceiveFrom( move( buf ) )
    if d.IsOk( ) then
        print d.Value( ).Bytes.Count( ); " bytes from loopback: "; d.Value( ).Sender.Ip.IsLoopback( )
        print "sender is a: "; cbool( d.Value( ).Sender.Port = a.LocalAddress( ).Value( ).Port )
    end if

    dim as Array( of ubyte ) small
    small.Reserve( 8 )
    d = await b.ReceiveFrom( move( small ) )
    if d.IsOk( ) = false then print "too long: "; cbool( d.Failure( ).Code( ) = net.NET_MESSAGE_TOO_LONG )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
 28 bytes from loopback: true
sender is a: true
too long: true
 0
```

## See Also

- [UdpSocket.SendTo](Modern-Aio-UdpSocket-SendTo)
- [UdpSocket](Modern-Aio-UdpSocket)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
