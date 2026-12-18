[Home](Home) › [HTTP and TLS](Category-Http) › **AsyncResponse.Body**

# AsyncResponse.Body

Returns the body as an async stream of byte chunks, read as they arrive.

## Syntax

```freebasic
for each await ch in a.Body( )
    if ch.IsOk( ) = false then ... : exit for
    ... ch.Value( ) ...                      '' an Array( of ubyte )
next
```

## Notes

- An [async stream](Modern-Async-AsyncStream) of `http.HttpResultBytes`, `Result( of Array( of ubyte ), http.HttpError )`. A chunk is what one read gave, with the chunked transfer framing removed.
- **An error is the walk's last element**: the read's own, `HTTP_BAD_RESPONSE` for a body cut short or bad chunking, `HTTP_BODY_TOO_LARGE` past `MaxBodyBytes`, `HTTP_TIMED_OUT` for a read past `TimeoutMs`.
- The body is read once: a second walk gives one `HTTP_INVALID_ARGUMENT` Err.
- Read to its end, the connection goes back to the client for reuse; a walk left early closes it. The `AsyncClient` must outlive the walk.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = 200
    r.SetBody( string( 100000, "a" ) )
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )
    dim as ustring url = "http://127.0.0.1:" & srv.Port( ) & "/"

    dim as http.AsyncClient c
    dim as http.HttpResultAsyncResponse r = await c.Open( http.Request( "GET", url ) )
    if r.IsOk( ) = false then return
    dim as http.AsyncResponse a = r.Value( )
    dim as int64 total = 0
    for each await ch in a.Body( )
        if ch.IsOk( ) = false then print ch.Failure( ).Message( ) : exit for
        total += ch.Value( ).Count( )
    next
    print total; " bytes; kept for reuse:"; c.IdleCount( )
    for each await ch in a.Body( )           '' a second walk
        if ch.IsOk( ) = false then print "again: "; cbool( ch.Failure( ).Code( ) = http.HTTP_INVALID_ARGUMENT )
    next

    r = await c.Open( http.Request( "GET", url ) )
    if r.IsOk( ) = false then return
    for each await ch in r.Value( ).Body( )
        exit for                             '' one chunk is enough
    next
    print "left early, kept:"; c.IdleCount( )

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 100000 bytes; kept for reuse: 1
again: true
left early, kept: 0
```

## See Also

- [AsyncResponse](Modern-Http-AsyncResponse)
- [AsyncClient.Open](Modern-Http-AsyncClient-Open)
- [AsyncStream](Modern-Async-AsyncStream)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
