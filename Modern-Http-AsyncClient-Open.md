[Home](Home) › [HTTP and TLS](Category-Http) › **AsyncClient.Open**

# AsyncClient.Open

Returns a task that sends a request and stops after the head, leaving the body to walk.

## Syntax

```freebasic
dim as http.HttpResultAsyncResponse r = await c.Open( req )
for each await ch in r.Value( ).Body( )
```

## Notes

- Like [Send](Modern-Http-AsyncClient-Send), redirects included, but the result is an [http.AsyncResponse](Modern-Http-AsyncResponse): the status and headers, with the body still unread.
- Walk [Body( )](Modern-Http-AsyncResponse-Body) with `for each await` to read the body in chunks as they arrive, at your own pace, without holding it all in memory.
- The connection goes back to the client only when the body was read to its end. A walk left early, or a response dropped unread, closes it.
- The `AsyncClient` must outlive the walk.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = 200
    r.SetBody( string( 300000, "x" ) )       '' a large body
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )

    dim as http.AsyncClient c
    dim as http.HttpResultAsyncResponse r = await c.Open( http.Request( "GET", "http://127.0.0.1:" & srv.Port( ) & "/big" ) )
    if r.IsOk( ) = false then print r.Failure( ).Message( ) : return
    print r.Value( ).StatusCode; ", length"; r.Value( ).ContentLength( )
    dim as int64 total = 0
    dim as int32 chunks = 0
    for each await ch in r.Value( ).Body( )
        if ch.IsOk( ) = false then print ch.Failure( ).Message( ) : exit for
        total += ch.Value( ).Count( )
        chunks += 1
    next
    print total; " bytes in more than one chunk: "; cbool( chunks > 1 )
    print "connection kept:"; c.IdleCount( )

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 200, length 300000
 300000 bytes in more than one chunk: true
connection kept: 1
```

## See Also

- [AsyncResponse](Modern-Http-AsyncResponse)
- [AsyncResponse.Body](Modern-Http-AsyncResponse-Body)
- [AsyncClient.Send](Modern-Http-AsyncClient-Send)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
