[Home](Home) › [HTTP and TLS](Category-Http) › **PostAsync**

# PostAsync

Returns a task that POSTs a text body to a URL on a fresh AsyncClient.

## Syntax

```freebasic
dim as http.HttpResultResponse r = await http.PostAsync( url, contentType, body )
```

## Notes

- One POST on a new [AsyncClient](Modern-Http-AsyncClient) with its defaults. The body is sent as UTF-8 with the given `Content-Type`.
- For other methods or headers, build an `http.Request` and use [Send](Modern-Http-AsyncClient-Send). Needs `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = 201
    r.SetBody( "stored " & req.Header.Get( "Content-Type" ).ValueOr( "?" ) & ": " & req.Text( ) )
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )

    dim as http.HttpResultResponse r = await http.PostAsync( "http://127.0.0.1:" & srv.Port( ) & "/notes", "text/plain", "buy milk" )
    if r.IsOk( ) then print r.Value( ).StatusCode; " "; r.Value( ).Text( )

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 201 stored text/plain: buy milk
```

## See Also

- [FetchAsync](Modern-Http-FetchAsync)
- [AsyncClient.Send](Modern-Http-AsyncClient-Send)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
