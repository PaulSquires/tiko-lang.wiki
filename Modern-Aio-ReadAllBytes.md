[Home](Home) › [Async and Await](Category-Async-Await) › **ReadAllBytes**

# ReadAllBytes

Returns a task that reads a whole file's bytes on the goroutine pool, as a FileResult.

## Syntax

```freebasic
dim as aio.FileResult r = await aio.ReadAllBytes( path )
```

## Notes

- std/fs's `ReadAllBytes`, awaited and run on the goroutine pool.
- The result is an `aio.FileResult`, `Result( of Array( of ubyte ), fs.FsError )`: the bytes, or why not.
- The bytes are copied back from the pool: one copy more than std/fs's call, and the loop is never blocked.
- Needs `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/aio"
#import "std/async"
#import "std/containers"
#import "std/fs"
using containers

async function Main( ) as int32
    dim as ustring p = fs.PathJoin( fs.TempDir( ).Value( ), "aio-bytes.bin" )
    dim as Array( of ubyte ) b
    for i as int32 = 0 to 255
        b.Push( i )
    next
    discard fs.WriteAllBytes( p, b )

    dim as aio.FileResult r = await aio.ReadAllBytes( p )
    if r.IsOk( ) then
        dim as Array( of ubyte ) got = r.Value( )
        print got.Count( ); " bytes, the last is "; got[got.Count( ) - 1]
    end if
    discard fs.RemoveFile( p )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
 256 bytes, the last is 255
 0
```

## See Also

- [WriteAllBytes](Modern-Aio-WriteAllBytes)
- [ReadAllText](Modern-Aio-ReadAllText)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
