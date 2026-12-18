[Home](Home) › [HTTP and TLS](Category-Http) › **Server.Listen**

# Server.Listen

Binds the server to an "ip:port" address; port 0 picks a free one, which Port( ) gives.

## Syntax

```freebasic
dim as http.HttpResultBool r = srv.Listen( "ip:port" )
dim as int32 port = srv.Port( )
```

## Notes

- The address is an IP and a port, such as `"127.0.0.1:8080"`; an address other than the loopback accepts connections from other machines. A host name is not accepted.
- An address that does not parse is `HTTP_INVALID_ARGUMENT`; one that cannot be bound (a port in use) is `HTTP_IO`, with std/net's message in `Detail( )`.
- Set `Loops` before `Listen`. It does not wait and is not awaited; nothing is accepted until [Serve](Modern-Http-Server-Serve) runs.

## Examples

```freebasic
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = 204
    return r
end function

async sub Main( )
    dim as http.Server a, b
    a.Handler = @Handle
    dim as http.HttpResultBool r = a.Listen( "127.0.0.1:0" )
    print "listening: "; r.IsOk( ); ", a port was picked: "; cbool( a.Port( ) > 0 )

    r = b.Listen( "127.0.0.1:" & a.Port( ) )             '' taken
    if r.IsOk( ) = false then print "in use: "; cbool( r.Failure( ).Code( ) = http.HTTP_IO )
    r = b.Listen( "localhost:80" )                       '' not an IP
    if r.IsOk( ) = false then print "bad address: "; cbool( r.Failure( ).Code( ) = http.HTTP_INVALID_ARGUMENT )
    a.Close( )
end sub

async.RunSub( Main( ) )
```

Output:

```
listening: true, a port was picked: true
in use: true
bad address: true
```

## See Also

- [Server](Modern-Http-Server)
- [Server.Serve](Modern-Http-Server-Serve)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
