[Home](Home) › [HTTP and TLS](Category-Http) › **AsyncClient.Fetch**

# AsyncClient.Fetch

Returns a task that GETs a URL, following redirects, and reads the whole reply.

## Syntax

```freebasic
dim as http.HttpResultResponse r = await c.Fetch( url )
```

## Notes

- `Send( http.Request( "GET", url ) )`. `http` and `https` URLs; the response's `Url` is the one that answered, after redirects.
- `c.Head( url )` sends a HEAD request the same way, and `c.Post( url, contentType, body )` a POST with a text body.
- A 301, 302, 303, 307 or 308 with a `Location` is followed up to `MaxRedirects` times; set it to 0 to get the 3xx itself.
- Needs `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    if req.Path( ) = "/old" then
        r.StatusCode = 301
        r.Header.SetValue( "Location", "/new" )
    else
        r.StatusCode = 200
        r.SetBody( "this is " & req.Path( ) )
    end if
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )
    dim as ustring base_ = "http://127.0.0.1:" & srv.Port( )

    dim as http.AsyncClient c
    dim as http.HttpResultResponse r = await c.Fetch( base_ & "/old" )
    if r.IsOk( ) then
        print r.Value( ).StatusCode; " "; r.Value( ).Text( )
        print "answered by /new: "; cbool( r.Value( ).Url = base_ & "/new" )
    end if
    c.MaxRedirects = 0
    r = await c.Fetch( base_ & "/old" )
    if r.IsOk( ) then print r.Value( ).StatusCode; " to "; r.Value( ).Header.Get( "Location" ).ValueOr( "?" )

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 200 this is /new
answered by /new: true
 301 to /new
```

## See Also

- [AsyncClient.Send](Modern-Http-AsyncClient-Send)
- [FetchAsync](Modern-Http-FetchAsync)
- [AsyncClient](Modern-Http-AsyncClient)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
