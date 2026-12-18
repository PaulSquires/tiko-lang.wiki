[Home](Home) › [HTTP and TLS](Category-Http) › **AsyncClient.Send**

# AsyncClient.Send

Returns a task that sends a Request, follows redirects and reads the whole reply.

## Syntax

```freebasic
dim as http.HttpResultResponse r = await c.Send( req )
```

## Notes

- `req` is an `http.Request`: `Method`, `Url`, `Header` and `Body` (`SetBody( text, contentType )`, `SetBodyBytes`, `SetBasicAuth`). It is copied into the task.
- The result is an `http.HttpResultResponse`: an `http.Response` with `StatusCode`, `Reason`, `Header`, the final `Url` and the whole `Body` (`Text( )` decodes it), or an `http.HttpError`.
- A 4xx or 5xx status is a successful result: check `StatusCode` or `IsSuccess( )`. A failure is a connection, TLS, timeout or protocol error.
- [Fetch](Modern-Http-AsyncClient-Fetch), `Head` and `Post` are `Send` with a request made for you. To read the body as it arrives, use [Open](Modern-Http-AsyncClient-Open).
- Cancelling the task closes its connection.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = iif( req.Method = "PUT", 201, 405 )
    r.SetBody( req.Method & " " & req.Path( ) & ", " & req.Header.Get( "Content-Type" ).ValueOr( "-" ) & _
               ", " & req.Body.Count( ) & " bytes: " & req.Text( ) )
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )

    dim as http.Request req = http.Request( "PUT", "http://127.0.0.1:" & srv.Port( ) & "/notes/7" )
    req.SetBody( !"{\"text\":\"buy milk\"}", "application/json" )
    dim as http.AsyncClient c
    dim as http.HttpResultResponse r = await c.Send( req )
    if r.IsOk( ) then
        print r.Value( ).StatusCode; " "; r.Value( ).IsSuccess( )
        print r.Value( ).Text( )
    else
        print r.Failure( ).Message( )
    end if

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 201 true
PUT /notes/7, application/json, 19 bytes: {"text":"buy milk"}
```

## See Also

- [AsyncClient](Modern-Http-AsyncClient)
- [AsyncClient.Open](Modern-Http-AsyncClient-Open)
- [HTTP and TLS](Category-Http#requests)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
