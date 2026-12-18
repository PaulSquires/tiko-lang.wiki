[Home](Home) › [HTTP and TLS](Category-Http) › **AsyncResponse**

# AsyncResponse

Holds a reply's status and headers, with its body left to read as an async stream.

## Syntax

```freebasic
dim as http.HttpResultAsyncResponse r = await c.Open( req )
dim as http.AsyncResponse a = r.Value( )
```

## Notes

- What [AsyncClient.Open](Modern-Http-AsyncClient-Open) gives: `StatusCode`, `Reason`, `Proto`, `Url` (after redirects) and `Header`, read before the body.
- `ContentLength( )` is the body's length when the server sent one, else -1. `IsSuccess( )` is true for 200 to 299.
- [Body( )](Modern-Http-AsyncResponse-Body) is the body, an async stream of chunks; it can be walked once.
- Copies share the one response and its connection.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    if req.Path( ) = "/notes" then
        r.StatusCode = 200
        r.SetBody( "milk, eggs", "text/csv" )
    else
        r.StatusCode = 404
        r.SetBody( "no such page" )
    end if
    return r
end function

async function Show( byval c as http.AsyncClient ptr, byval url as ustring ) as int32
    dim as http.HttpResultAsyncResponse r = await c->Open( http.Request( "GET", url ) )
    if r.IsOk( ) = false then print r.Failure( ).Message( ) : return 1
    dim as http.AsyncResponse a = r.Value( )
    print a.StatusCode; " "; a.Reason; " "; a.Proto; " success: "; a.IsSuccess( )
    print "  "; a.Header.Get( "Content-Type" ).ValueOr( "?" ); ","; a.ContentLength( ); " bytes"
    dim as ustring text
    for each await ch in a.Body( )
        if ch.IsOk( ) = false then exit for
        for each b as ubyte in ch.Value( )
            text &= chr( b )
        next
    next
    print "  "; text
    return 0
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )
    dim as ustring base_ = "http://127.0.0.1:" & srv.Port( )

    dim as http.AsyncClient c
    discard await Show( @c, base_ & "/notes" )
    discard await Show( @c, base_ & "/missing" )

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 200 OK HTTP/1.1 success: true
  text/csv, 10 bytes
  milk, eggs
 404 Not Found HTTP/1.1 success: false
  text/plain; charset=utf-8, 12 bytes
  no such page
```

## See Also

- [AsyncResponse.Body](Modern-Http-AsyncResponse-Body)
- [AsyncClient.Open](Modern-Http-AsyncClient-Open)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
