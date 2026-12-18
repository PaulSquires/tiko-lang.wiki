[Home](Home) › [HTTP and TLS](Category-Http) › **FetchAsync**

# FetchAsync

Returns a task that GETs a URL on a fresh AsyncClient with the defaults.

## Syntax

```freebasic
dim as http.HttpResultResponse r = await http.FetchAsync( url )
```

## Notes

- One request on a new [AsyncClient](Modern-Http-AsyncClient) with its default settings; the connection is closed afterwards.
- For several requests, or other settings, make an `AsyncClient` and use its [Fetch](Modern-Http-AsyncClient-Fetch): it reuses connections.
- The blocking twin is `http.Fetch`. Needs `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = 200
    r.SetBody( "hello" )
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )

    dim as http.HttpResultResponse r = await http.FetchAsync( "http://127.0.0.1:" & srv.Port( ) & "/" )
    if r.IsOk( ) then print r.Value( ).StatusCode; " "; r.Value( ).Text( )
    r = await http.FetchAsync( "ftp://127.0.0.1/" )
    if r.IsOk( ) = false then print r.Failure( ).Message( )

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 200 hello
Send 'ftp://127.0.0.1/': unsupported URL scheme
```

## See Also

- [PostAsync](Modern-Http-PostAsync)
- [AsyncClient.Fetch](Modern-Http-AsyncClient-Fetch)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
