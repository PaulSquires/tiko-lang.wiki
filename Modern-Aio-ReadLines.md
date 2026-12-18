[Home](Home) › [Async and Await](Category-Async-Await) › **ReadLines**

# ReadLines

Returns an async stream of a connection's text, a line at a time, for for each await.

## Syntax

```freebasic
for each await r in aio.ReadLines( tcp [, maxLine ] )
for each await r in aio.ReadLines( @tls [, maxLine ] )
```

## Notes

- Takes an [aio.TcpStream](Modern-Aio-TcpStream), or a pointer to an [aio.TlsStream](Modern-Aio-TlsStream), which must outlive the walk. Gives an [async stream](Modern-Async-AsyncStream) of `aio.LineResult`, `Result( of ustring, net.NetError )`.
- A line ends at LF, and a CR before it is dropped, so CRLF and LF text read the same. The bytes are decoded from UTF-8; bad bytes become U+FFFD.
- A last line with no LF is given when the peer closes. An empty stream gives nothing.
- **An error is the last element**: the read's own, or `NET_MESSAGE_TOO_LONG` for a line longer than `maxLine` bytes (`aio.MAX_LINE_BYTES`, 64 KiB, by default). Nothing follows it.
- The walk reads the stream, so nothing else may read it meanwhile. Leaving early cancels a read in flight; bytes read past the last line given are dropped.

## Examples

```freebasic
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/net"
using containers

async sub Talk( byval c as aio.TcpStream, byval text as ustring )
    dim as Array( of ubyte ) b
    for i as int32 = 1 to len( text )   '' ASCII text: one byte each
        b.Push( asc( text, i ) )
    next
    discard await c.WriteAll( move( b ) )
end sub                                  '' then the connection closes

async function Main( ) as int32
    dim as aio.TcpListener l
    if l.Bind( net.SocketAddress( net.Loopback( ), 0 ) ).IsOk( ) = false then return 1
    dim as net.SocketAddress addr = l.LocalAddress( ).Value( )

    for round as int32 = 1 to 2
        dim as aio.TcpStream s
        scope
            dim as aio.StreamResult cr = await aio.Connect( addr )
            dim as aio.StreamResult ar = await l.Accept( )
            if ( cr.IsOk( ) = false ) orelse ( ar.IsOk( ) = false ) then return 1
            s = cr.Value( )
            if round = 1 then
                discard async.StartSub( Talk( ar.Value( ), !"one\r\ntwo\nthree" ) )
            else
                discard async.StartSub( Talk( ar.Value( ), !"short\nthis line is far too long\n" ) )
            end if
        end scope
        for each await r in aio.ReadLines( s, 16 )
            if r.IsOk( ) = false then print "error: "; r.Failure( ).Message( ) : exit for
            print "["; r.Value( ); "]"
        next
    next
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
[one]
[two]
[three]
[short]
error: ReadLines 'a line longer than 16 bytes': message too long
 0
```

## See Also

- [TcpStream.Read](Modern-Aio-TcpStream-Read)
- [AsyncStream](Modern-Async-AsyncStream)
- [Async and Await](Category-Async-Await#sockets-stdaio)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
