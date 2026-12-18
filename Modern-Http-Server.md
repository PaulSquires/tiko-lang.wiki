[Home](Home) › [HTTP and TLS](Category-Http) › **Server**

# Server

Holds an HTTP/1.1 server on the async loop: a handler task answers each request.

## Syntax

```freebasic
dim as http.Server srv
srv.Handler = @Handle
srv.Listen( "127.0.0.1:8080" )
await srv.Serve( )
async function Handle( byval req as http.ServerRequest ) as http.Response
```

## Notes

- `Handler` is an async function taking an `http.ServerRequest` by value and giving an `http.Response`. The request has `Method`, `Target`, `Proto`, `Header`, `Body` (read whole) and `Peer`, with `Path( )`, `Query( )` and `Text( )`. Fill in `StatusCode`, `Header` and `SetBody( text )` or `SetBodyBytes( bytes )`; the server writes `Content-Length`.
- [Listen](Modern-Http-Server-Listen) binds, [Serve](Modern-Http-Server-Serve) serves until [Close](Modern-Http-Server-Close). Each connection is a task on the loop; one request at a time on each, kept alive between requests.
- Limits: `MaxHeadBytes` (16 KiB, 431 beyond), `MaxBodyBytes` (8 MiB, 413 beyond), `TimeoutMs` and `IdleTimeoutMs` (30 s each). A malformed request is 400, a transfer coding other than chunked 501; a reply it cannot send is replaced by 500.
- `Tls`, a `tls.TlsConfig` with an identity, makes it HTTPS. `Loops` above 1 (with `-mt`) serves on that many loops, and handlers then run on several threads at once. `ConnectionCount( )` is the connections open now.
- Needs no `-mt` with one loop. It does no routing, chunked replies, compression or HTTP/2.
- Not copyable; it must outlive its `Serve`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Greet( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    if req.Path( ) = "/hello" then
        r.StatusCode = 200
        dim as ustring who = req.Query( )
        if len( who ) = 0 then who = "world"
        r.SetBody( "hello, " & who )
    elseif req.Method = "POST" then
        r.StatusCode = 201
        r.SetBody( "stored " & req.Body.Count( ) & " bytes" )
    else
        r.StatusCode = 404
    end if
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Greet
    dim as http.HttpResultBool b = srv.Listen( "127.0.0.1:0" )
    if b.IsOk( ) = false then print b.Failure( ).Message( ) : return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )

    dim as ustring url = "http://127.0.0.1:" & srv.Port( )
    dim as http.AsyncClient c
    dim as http.HttpResultResponse r = await c.Fetch( url & "/hello?tiko" )
    if r.IsOk( ) then print r.Value( ).StatusCode; " "; r.Value( ).Text( )
    r = await c.Post( url & "/notes", "text/plain", "buy milk" )
    if r.IsOk( ) then print r.Value( ).StatusCode; " "; r.Value( ).Text( )
    r = await c.Fetch( url & "/missing" )
    if r.IsOk( ) then print r.Value( ).StatusCode
    print "connections open:"; srv.ConnectionCount( )

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 200 hello, tiko
 201 stored 8 bytes
 404
connections open: 1
```

## See Also

- [Server.Listen](Modern-Http-Server-Listen)
- [Server.Serve](Modern-Http-Server-Serve)
- [Server.Close](Modern-Http-Server-Close)
- [AsyncClient](Modern-Http-AsyncClient)
- [HTTP and TLS](Category-Http#async-asyncclient-and-server)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
