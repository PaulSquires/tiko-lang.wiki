[Home](Home) › [Async and Await](Category-Async-Await) › **TcpListener**

# TcpListener

Holds a listening TCP socket whose Accept is awaited, for a server on the async loop.

## Syntax

```freebasic
dim as aio.TcpListener l
l.Bind( addr )
dim as aio.StreamResult r = await l.Accept( )
```

## Notes

- [Bind](Modern-Aio-TcpListener-Bind) makes it listen; each [Accept](Modern-Aio-TcpListener-Accept) waits for one connection.
- A handle: copies share the socket, so one can be passed to the task that runs the accept loop. The last copy closes it; `Close( )` lets this handle go.
- `LocalAddress( )` gives the address bound, with the port the system picked for port 0. `IsOpen( )` is true once bound.
- The usual shape is an accept loop that starts one task per connection, as below. Not std/net's `TcpListener`, which blocks.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

async sub Serve( byval c as aio.TcpStream, byval n as int32 )
    dim as Array( of ubyte ) b
    for each ch as ubyte in "you are client " & n
        b.Push( ch )
    next
    discard await c.WriteAll( move( b ) )
end sub

async sub AcceptAll( byval l as aio.TcpListener )
    dim as int32 n = 0
    while true
        dim as aio.StreamResult r = await l.Accept( )
        if r.IsOk( ) = false then exit while
        n += 1
        discard async.StartSub( Serve( r.Value( ), n ) )   '' one task per connection
    wend
end sub

async function Ask( byval addr as net.SocketAddress ) as ustring
    dim as aio.StreamResult r = await aio.Connect( addr )
    if r.IsOk( ) = false then return r.Failure( ).Message( )
    dim as aio.TcpStream s = r.Value( )
    dim as ustring text
    while true
        dim as aio.BufResult got = await s.Read( Array( of ubyte )( ) )
        if ( got.IsOk( ) = false ) orelse ( got.Value( ).Count( ) = 0 ) then exit while
        for each ch as ubyte in got.Value( )
            text &= chr( ch )
        next
    wend
    return text
end function

async function Main( ) as int32
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as net.SocketAddress addr = l.LocalAddress( ).Value( )
    dim as async.Task server = async.StartSub( AcceptAll( l ) )
    print await Ask( addr )
    print await Ask( addr )
    server.Cancel( )                     '' the accept loop ends at its await
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
you are client 1
you are client 2
 0
```

## See Also

- [TcpListener.Bind](Modern-Aio-TcpListener-Bind)
- [TcpListener.Accept](Modern-Aio-TcpListener-Accept)
- [TcpStream](Modern-Aio-TcpStream)
- [Server](Modern-Http-Server)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
