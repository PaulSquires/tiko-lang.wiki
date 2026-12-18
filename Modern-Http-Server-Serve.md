[Home](Home) › [HTTP and TLS](Category-Http) › **Server.Serve**

# Server.Serve

Returns a task that accepts and serves connections until Close is called.

## Syntax

```freebasic
await srv.Serve( )
dim as async.Task serving = async.StartSub( srv.Serve( ) )
```

## Notes

- An async method. Each connection it accepts becomes a task on the loop that reads a request whole, runs `Handler`, writes the reply, and waits for the next request.
- Returns once [Close](Modern-Http-Server-Close) is called; cancelling the task running `Serve` does the same. Without a successful [Listen](Modern-Http-Server-Listen) first, it returns at once.
- `await srv.Serve( )` makes a program that only serves. To do other work on the same loop, start it with `StartSub` and await it at the end, as below.
- With `Loops` above 1, `Serve`'s loop is loop 0 and it starts the others on their own threads.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

dim shared as http.Server srv

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = 200
    if req.Path( ) = "/quit" then
        r.SetBody( "bye" )
        srv.Close( )                     '' Serve returns after this reply
    else
        r.SetBody( "served " & req.Path( ) )
    end if
    return r
end function

async sub Client( byval port as int32 )
    dim as http.AsyncClient c
    dim as ustring paths( 0 to 2 ) = { "/a", "/b", "/quit" }
    for i as int32 = 0 to 2
        dim as http.HttpResultResponse r = await c.Fetch( "http://127.0.0.1:" & port & paths( i ) )
        if r.IsOk( ) then print r.Value( ).Text( )
    next
end sub

async sub Main( )
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task cl = async.StartSub( Client( srv.Port( ) ) )
    await srv.Serve( )
    print "Serve returned"
    await cl
end sub

async.RunSub( Main( ) )
```

Output:

```
served /a
served /b
Serve returned
bye
```

## See Also

- [Server](Modern-Http-Server)
- [Server.Close](Modern-Http-Server-Close)
- [RunLoops](Modern-Async-RunLoops)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
