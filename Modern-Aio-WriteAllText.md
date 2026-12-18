[Home](Home) › [Async and Await](Category-Async-Await) › **WriteAllText**

# WriteAllText

Returns a task that writes text to a file as UTF-8 on the goroutine pool, replacing it.

## Syntax

```freebasic
dim as fs.FsResultBool r = await aio.WriteAllText( path, text )
```

## Notes

- std/fs's `WriteAllText`, awaited and run on the goroutine pool: the file is created, or replaced.
- The result and errors are std/fs's.
- Needs `-mt`.

## Examples

```freebasic
#cmdline "-mt"
#import "std/aio"
#import "std/async"
#import "std/fs"

async function Main( ) as int32
    dim as ustring p = fs.PathJoin( fs.TempDir( ).Value( ), "aio-out.txt" )
    dim as fs.FsResultBool w = await aio.WriteAllText( p, "first" )
    w = await aio.WriteAllText( p, "second" )        '' replaces it
    if w.IsOk( ) then print fs.ReadAllText( p ).ValueOr( "?" )

    w = await aio.WriteAllText( fs.PathJoin( p, "not-a-folder", "x.txt" ), "x" )
    print "into a file's folder: "; w.IsOk( )
    discard fs.RemoveFile( p )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
second
into a file's folder: false
 0
```

## See Also

- [ReadAllText](Modern-Aio-ReadAllText)
- [WriteAllBytes](Modern-Aio-WriteAllBytes)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
