[Home](Home) › [Async and Await](Category-Async-Await) › **TcpStream.Read**

# TcpStream.Read

Returns an awaitable that reads into an owned buffer; 0 bytes back means the peer closed.

## Syntax

```freebasic
dim as aio.BufResult r = await s.Read( move( buf ) )
```

## Notes

- Reads what has arrived, up to the buffer's `Capacity`, and gives the buffer back in the result with its `Count` set to the bytes read. A buffer with no capacity gets 64 KiB.
- **0 bytes is the end of the stream**: the peer closed its side.
- The buffer is moved in because the operating system may fill it after the call returns. Get it back with `r.Value( )` and pass it in again: no allocation per read.
- A task cancelled during a read is destroyed at once; the read is aborted and its buffer freed when the operating system reports it.
- A second read on the same stream while one is pending is runtime error 1.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

async sub Send3( byval c as aio.TcpStream )
    for i as int32 = 1 to 3
        dim as Array( of ubyte ) b
        for j as int32 = 1 to 1000
            b.Push( 65 )
        next
        discard await c.WriteAll( move( b ) )
        await async.Delay( 10 )
    next
end sub                                  '' c goes: the peer reads 0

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
    discard async.StartSub( Send3( peer ) )
    peer.Close( )                         '' the task has its own handle

    dim as Array( of ubyte ) b
    b.Reserve( 512 )                     '' at most 512 bytes a read
    dim as int64 total = 0
    while true
        dim as aio.BufResult r = await s.Read( move( b ) )
        if r.IsOk( ) = false then print r.Failure( ).Message( ) : exit while
        b = r.Value( )
        if b.Count( ) = 0 then exit while
        total += b.Count( )
    wend
    print total; " bytes, then the end"
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
 3000 bytes, then the end
 0
```

## See Also

- [TcpStream.WriteAll](Modern-Aio-TcpStream-WriteAll)
- [ReadLines](Modern-Aio-ReadLines)
- [TcpStream](Modern-Aio-TcpStream)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
