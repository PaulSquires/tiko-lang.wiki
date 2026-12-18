[Home](Home) › [Async and Await](Category-Async-Await) › **TcpListener.Accept**

# TcpListener.Accept

Returns an awaitable that waits for the next connection and gives it as a StreamResult.

## Syntax

```freebasic
dim as aio.StreamResult r = await l.Accept( )
```

## Notes

- Waits on the loop's reactor for one incoming connection; other tasks run meanwhile.
- The result is an `aio.StreamResult`: an [aio.TcpStream](Modern-Aio-TcpStream), or the `net.NetError` that stopped it. A listener not bound is an error.
- A task cancelled while it waits is destroyed; a connection that arrives later stays queued for the next `Accept`.
- Start a task per connection, `discard async.StartSub( Serve( r.Value( ) ) )`, so the next `Accept` is not held up.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/net"

async sub Dial( byval addr as net.SocketAddress )
    dim as aio.StreamResult r = await aio.Connect( addr )
end sub

async function Main( ) as int32
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as net.SocketAddress addr = l.LocalAddress( ).Value( )
    for i as int32 = 1 to 3
        discard async.StartSub( Dial( addr ) )
    next
    for i as int32 = 1 to 3
        dim as aio.StreamResult r = await l.Accept( )
        if r.IsOk( ) then print "connection"; i; " from loopback: "; r.Value( ).PeerAddress( ).Value( ).Ip.IsLoopback( )
    next

    dim as aio.TcpListener unbound
    dim as aio.StreamResult e = await unbound.Accept( )
    print "unbound: "; e.IsOk( )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
connection 1 from loopback: true
connection 2 from loopback: true
connection 3 from loopback: true
unbound: false
 0
```

## See Also

- [TcpListener](Modern-Aio-TcpListener)
- [Connect](Modern-Aio-Connect)
- [TcpStream](Modern-Aio-TcpStream)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
