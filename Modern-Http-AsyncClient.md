[Home](Home) › [HTTP and TLS](Category-Http) › **AsyncClient**

# AsyncClient

Holds HTTP request settings and reused connections, with every request awaited.

## Syntax

```freebasic
dim as http.AsyncClient c
dim as http.HttpResultResponse r = await c.Fetch( url )
```

## Notes

- The blocking `Client`'s settings and behaviour, for code on a [std/async](Category-Async-Await) loop: [Send](Modern-Http-AsyncClient-Send), [Fetch](Modern-Http-AsyncClient-Fetch), `Head` and `Post` are awaited, and [Open](Modern-Http-AsyncClient-Open) streams the body.
- Fields: `TimeoutMs` (30 000; bounds the connect, the TLS handshake and each read or write), `MaxRedirects` (10), `MaxBodyBytes` (64 MiB), `KeepAlive` (true), `MaxIdle` (8), `UserAgent` (`"tiko-http/0.1"`), `DefaultHeader` (added to every request that lacks them) and `TlsOptions`, a `tls.TlsConfig`.
- Redirects are followed, with the rule for dropping credentials; 1xx replies are skipped; a reused connection that fails before any reply is retried once.
- Idle connections are kept per host, up to `MaxIdle`, and belong to the loop that opened them. `IdleCount( )` says how many; `CloseIdle( )` closes them.
- Cancelling a request closes its connection.
- Needs `-mt`, since a host name is looked up on the goroutine pool. For one request with the defaults, use [FetchAsync](Modern-Http-FetchAsync).

## Examples

```freebasic
#cmdline "-mt"
#import "std/async"
#import "std/http"

async function Handle( byval req as http.ServerRequest ) as http.Response
    dim as http.Response r
    r.StatusCode = 200
    r.SetBody( req.Path( ) & " from " & req.Header.Get( "User-Agent" ).ValueOr( "?" ) & _
               ", key " & req.Header.Get( "X-Api-Key" ).ValueOr( "none" ) )
    return r
end function

async sub Main( )
    dim as http.Server srv
    srv.Handler = @Handle
    if srv.Listen( "127.0.0.1:0" ).IsOk( ) = false then return
    dim as async.Task serving = async.StartSub( srv.Serve( ) )
    dim as ustring url = "http://127.0.0.1:" & srv.Port( )

    dim as http.AsyncClient c
    c.UserAgent = "notes-app/1.0"
    c.TimeoutMs = 5000
    c.DefaultHeader.Add( "X-Api-Key", "k123" )
    for i as int32 = 1 to 2
        dim as http.HttpResultResponse r = await c.Fetch( url & "/item/" & i )
        if r.IsOk( ) then print r.Value( ).StatusCode; " "; r.Value( ).Text( )
    next
    print "idle connections:"; c.IdleCount( )        '' both requests used one

    srv.Close( )
    await serving
end sub

async.RunSub( Main( ) )
```

Output:

```
 200 /item/1 from notes-app/1.0, key k123
 200 /item/2 from notes-app/1.0, key k123
idle connections: 1
```

## See Also

- [AsyncClient.Send](Modern-Http-AsyncClient-Send)
- [AsyncClient.Fetch](Modern-Http-AsyncClient-Fetch)
- [AsyncClient.Open](Modern-Http-AsyncClient-Open)
- [FetchAsync](Modern-Http-FetchAsync)
- [HTTP and TLS](Category-Http#async-asyncclient-and-server)

---

**Library:** `std/http`  
**Category:** [HTTP and TLS](Category-Http)
