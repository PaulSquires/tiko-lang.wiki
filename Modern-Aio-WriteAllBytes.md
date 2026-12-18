[Home](Home) › [Async and Await](Category-Async-Await) › **WriteAllBytes**

# WriteAllBytes

Returns a task that writes a buffer's bytes to a file on the goroutine pool, replacing it.

## Syntax

```freebasic
dim as fs.FsResultBool r = await aio.WriteAllBytes( path, move( bytes ) )
```

## Notes

- std/fs's `WriteAllBytes`, awaited and run on the goroutine pool.
- The buffer is taken by value: hand it over with `move` to save a copy, or pass it plainly to keep yours.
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
    dim as ustring p = fs.PathJoin( fs.TempDir( ).Value( ), "aio-out.bin" )
    dim as Array( of ubyte ) b
    b.Reserve( 1000 )
    b.SetCount( 1000 )
    dim as fs.FsResultBool w = await aio.WriteAllBytes( p, move( b ) )
    print w.IsOk( )
    dim as aio.FileResult r = await aio.ReadAllBytes( p )
    if r.IsOk( ) then print r.Value( ).Count( ); " bytes on disk"
    discard fs.RemoveFile( p )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
true
 1000 bytes on disk
 0
```

## See Also

- [ReadAllBytes](Modern-Aio-ReadAllBytes)
- [WriteAllText](Modern-Aio-WriteAllText)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
