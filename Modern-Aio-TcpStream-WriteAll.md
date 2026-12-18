[Home](Home) › [Async and Await](Category-Async-Await) › **TcpStream.WriteAll**

# TcpStream.WriteAll

Returns an awaitable that sends every byte of an owned buffer, then gives the buffer back.

## Syntax

```freebasic
dim as aio.BufResult r = await s.WriteAll( move( buf ) )
```

## Notes

- Sends all `Count` bytes, in as many system calls as it takes, and gives the buffer back unchanged.
- A large buffer is fine: the task waits while the peer reads, and other tasks run.
- A task cancelled midway is destroyed; part of the buffer may have been sent.
- One write at a time per stream; a read may run alongside it.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

async function CountAll( byval c as aio.TcpStream ) as int64
    dim as Array( of ubyte ) b
    dim as int64 total = 0
    while true
        dim as aio.BufResult r = await c.Read( move( b ) )
        if r.IsOk( ) = false then exit while
        b = r.Value( )
        if b.Count( ) = 0 then exit while
        total += b.Count( )
    wend
    return total
end function

async function Main( ) as int32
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
    dim as async.Task( of int64 ) reader = async.Start( CountAll( peer ) )
    peer.Close( )                         '' the task has its own handle

    dim as Array( of ubyte ) big
    big.Reserve( 4 * 1024 * 1024 )
    big.SetCount( 4 * 1024 * 1024 )      '' 4 MiB of zeros
    dim as aio.BufResult w = await s.WriteAll( move( big ) )
    if w.IsOk( ) then print "sent"; w.Value( ).Count( )    '' the buffer is back
    s.Close( )
    print "received"; await reader
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
sent 4194304
received 4194304
 0
```

## See Also

- [TcpStream.Read](Modern-Aio-TcpStream-Read)
- [TcpStream](Modern-Aio-TcpStream)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
