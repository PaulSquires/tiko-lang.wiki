[Home](Home) › [HTTP and TLS](Category-Http) › **Server.Close**

# Server.Close

Stops accepting and cancels every connection, a handler in flight included.

## Syntax

```freebasic
srv.Close( )
```

## Notes

- Idle connections close; a handler still running is cancelled, so its destructors and `defer`s run and its reply is never sent. [Serve](Modern-Http-Server-Serve) then returns.
- Any of the server's loops may call it, and so may the handler itself (the reply it returns is still sent before the connection closes).
- Before `Serve`, it closes the listener.
- `Close` does not wait: await the task running `Serve` to know it is over.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Slow( byval req as http.ServerRequest ) as http.Response
    defer print "handler cancelled"
    await async.Delay( 10000 )
    dim as http.Response r
    r.StatusCode = 200
    return r
end function

async function Ask( byval url as ustring ) as ustring
    dim as http.HttpResultResponse r = await http.FetchAsync( url )
    if r.IsOk( ) then return "status " & r.Value( ).StatusCode
    return "the request failed"
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Slow
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )
    dim as async.Task( of ustring ) t = async.Start( Ask( "http://127.0.0.1:" & srv.Port( ) & "/" ) )

    await async.Delay( 100 )
    print "closing with"; srv.ConnectionCount( ); " connection open"
    srv.Close( )
    await serving
    print "Serve returned"
    print await t
end sub

async.RunSub( Main( ) )
```

Output:

```
closing with 1 connection open
handler cancelled
Serve returned
the request failed
```

## See Also

- [Server](Modern-Http-Server)
- [Server.Serve](Modern-Http-Server-Serve)
- [Task.Cancel](Modern-Async-Task-Cancel)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
