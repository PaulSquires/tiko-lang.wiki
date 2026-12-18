[Home](Home) › [Async and Await](Category-Async-Await) › **UdpSocket**

# UdpSocket

Holds a UDP socket whose sends and receives are awaited, with owned buffers.

## Syntax

```freebasic
dim as aio.UdpSocket u
u.Bind( addr )
await u.SendTo( move( buf ), dest )
dim as aio.DatagramResult d = await u.ReceiveFrom( move( buf ) )
```

## Notes

- `Bind( addr )` makes the socket; port 0 picks one, and `LocalAddress( )` says which. It is std/net's `Bind`, taken over by aio.
- [SendTo](Modern-Aio-UdpSocket-SendTo) sends one datagram; [ReceiveFrom](Modern-Aio-UdpSocket-ReceiveFrom) waits for one and names its sender.
- Buffers are owned by the operation while it runs, as [TcpStream](Modern-Aio-TcpStream)'s are.
- A handle: copies share the socket, the last closes it; `Close( )` lets one go. One receive and one send at a time.
- UDP delivers whole datagrams, or none: there is no connection and no promise of arrival or order.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

'' Answers each datagram with its bytes reversed.
async sub Reverser( byval u as aio.UdpSocket )
    dim as Array( of ubyte ) b
    while true
        dim as aio.DatagramResult d = await u.ReceiveFrom( move( b ) )
        if d.IsOk( ) = false then exit while
        dim as Array( of ubyte ) back
        dim as aio.Datagram g = d.Value( )
        for i as int32 = g.Bytes.Count( ) - 1 to 0 step -1
            back.Push( g.Bytes[i] )
        next
        discard await u.SendTo( move( back ), g.Sender )
        b = move( g.Bytes )
        b.SetCount( 0 )
    wend
end sub

async function Main( ) as int32
    dim as aio.UdpSocket server, client
    if server.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    if client.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as async.Task t = async.StartSub( Reverser( server ) )

    dim as Array( of ubyte ) msg
    for each ch as ubyte in "stressed"
        msg.Push( ch )
    next
    discard await client.SendTo( move( msg ), server.LocalAddress( ).Value( ) )
    dim as aio.DatagramResult d = await client.ReceiveFrom( Array( of ubyte )( ) )
    if d.IsOk( ) then
        for each ch as ubyte in d.Value( ).Bytes
            print chr( ch );
        next
        print
    end if
    t.Cancel( )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
desserts
 0
```

## See Also

- [UdpSocket.SendTo](Modern-Aio-UdpSocket-SendTo)
- [UdpSocket.ReceiveFrom](Modern-Aio-UdpSocket-ReceiveFrom)
- [Net](Category-Net#udp)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
