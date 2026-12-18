[Home](Home) › [Async and Await](Category-Async-Await) › **ReadAllText**

# ReadAllText

Returns a task that reads a whole UTF-8 text file on the goroutine pool.

## Syntax

```freebasic
dim as fs.FsResultUStr r = await aio.ReadAllText( path )
```

## Notes

- std/fs's `ReadAllText`, awaited: it runs on the goroutine pool through [Offload](Modern-Async-Offload), so the loop goes on while the disk works.
- The result and errors are std/fs's: an `fs.FsResultUStr` with the text, or an `fs.FsError` such as "no such file or directory".
- The text is copied back from the pool.
- A task cancelled while the read runs is destroyed at once; the read itself finishes on the pool and its result is dropped.
- Needs `-mt`, and `#import "std/fs"` for the result types.

## Examples

```freebasic
#cmdline "-mt"
#import "std/aio"
#import "std/async"
#import "std/fs"

async function Main( ) as int32
    dim as ustring p = fs.PathJoin( fs.TempDir( ).Value( ), "aio-notes.txt" )
    discard fs.WriteAllText( p, !"buy milk\nwalk the dog" )

    dim as fs.FsResultUStr t = await aio.ReadAllText( p )
    if t.IsOk( ) then print t.Value( )

    dim as fs.FsResultUStr gone = await aio.ReadAllText( p & ".missing" )
    if gone.IsOk( ) = false then print gone.Failure( ).Message( )
    discard fs.RemoveFile( p )
    return 0
end function

print async.Run( Main( ) )
```

Output:

```
buy milk
walk the dog
no such file or directory
 0
```

## See Also

- [WriteAllText](Modern-Aio-WriteAllText)
- [ReadAllBytes](Modern-Aio-ReadAllBytes)
- [Offload](Modern-Async-Offload)
- [Async and Await](Category-Async-Await#files-stdaio)

---

**Library:** `std/aio`  
**Category:** [Async and Await](Category-Async-Await)
