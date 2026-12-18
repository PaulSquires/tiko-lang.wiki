[Home](Home) › [Async and Await](Category-Async-Await) › **TaskGroup.Start**

# TaskGroup.Start

Starts a task on the current loop and adds it to the group.

## Syntax

```freebasic
g.Start( F( args ) )
```

## Notes

- The task is scheduled, as [Start](Modern-Async-Start) schedules it, and runs from the loop's next turn.
- The group keeps a handle; read it back with [Item](Modern-Async-TaskGroup-Item). Children are numbered from 0 in the order started.
- A task already running may be added; it is not started a second time.

## Examples

```freebasic
#import "std/async"

async function Greet( byval who as ustring ) as ustring
    await async.Yield( )
    return "hello, " & who
end function

async sub Main( )
    dim as async.TaskGroup( of ustring ) g
    g.Start( Greet( "Ada" ) )
    g.Start( Greet( "Grace" ) )
    print "started"; g.Count( )
    await g.JoinAll( )
    print g.Item( 0 ).Result( )
    print g.Item( 1 ).Result( )
end sub

async.RunSub( Main( ) )
```

Output:

```
started 2
hello, Ada
hello, Grace
```

## See Also

- [TaskGroup](Modern-Async-TaskGroup)
- [TaskGroup.JoinAll](Modern-Async-TaskGroup-JoinAll)
- [Start](Modern-Async-Start)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
