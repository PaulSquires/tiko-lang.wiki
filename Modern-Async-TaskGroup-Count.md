[Home](Home) › [Async and Await](Category-Async-Await) › **TaskGroup.Count**

# TaskGroup.Count

Returns how many children have been started into the group, done or not.

## Syntax

```freebasic
dim as int32 n = g.Count( )
```

## Notes

- Every child started, finished, pending or cancelled: a group never forgets one.
- Valid indexes for [Item](Modern-Async-TaskGroup-Item) are 0 to `Count( ) - 1`.

## Examples

```freebasic
#import "std/async"

async sub Pause( byval ms as int32 )
    await async.Delay( ms )
end sub

async sub Main( )
    dim as async.TaskGroup g
    print g.Count( )
    g.Start( Pause( 10 ) )
    g.Start( Pause( 20 ) )
    print g.Count( )
    await g.JoinAll( )
    print g.Count( )                     '' still 2: done children stay
end sub

async.RunSub( Main( ) )
```

Output:

```
 0
 2
 2
```

## See Also

- [TaskGroup.Item](Modern-Async-TaskGroup-Item)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
