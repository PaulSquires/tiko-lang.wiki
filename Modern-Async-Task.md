[Home](Home) › [Async and Await](Category-Async-Await) › **Task**

# Task

Holds an async procedure's work, started or not; await it for its value or its end.

## Syntax

```freebasic
dim as async.Task( of T ) t = F( args )    '' an async function
dim as T v = await t

dim as async.Task s = S( args )            '' an async sub
await s
```

## Notes

- A call to `async function F( ... ) as T` runs nothing: it gives a **cold** `async.Task( of T )` holding copies of the arguments.
- `await t` runs a cold task inline, until it first suspends, and waits for a started one. [Start](Modern-Async-Start) runs it alongside instead.
- A handle: copies share the one task. The last handle to go destroys a task that never started; a started task keeps running without handles.
- One task can be awaited by one task at a time; a second awaiter while the first waits is runtime error 1.
- Members: [Result](Modern-Async-Task-Result), [IsDone](Modern-Async-Task-IsDone), [IsCancelled](Modern-Async-Task-IsCancelled), [Cancel](Modern-Async-Task-Cancel).
- **The plain `async.Task`**, with no type argument, is what a call to an `async sub` gives. It has no value, so no `Result` and no [Outcome](Modern-Async-Outcome); it has `Cancel( )`, `IsDone( )` and `IsCancelled( )`. Run it with [RunSub](Modern-Async-RunSub), [StartSub](Modern-Async-StartSub) or `await`, and group several in a plain [TaskGroup](Modern-Async-TaskGroup). `Task` and `Task( of T )` are two types of one name: a name exists once per number of type arguments (see [Generics](Category-Generics#one-name-several-counts)).
- The type is `mustuse`: a call whose task is dropped unused is warned about (TKO1151), since it never runs. Write `discard` to drop one on purpose.

## Examples

```freebasic
#import "std/async"

async function Twice( byval n as int32 ) as int32
    print "running"
    await async.Delay( 10 )
    return n * 2
end function

async sub Main( )
    dim as async.Task( of int32 ) t = Twice( 21 )    '' nothing printed yet
    print "made"
    dim as async.Task( of int32 ) u = t              '' the same task
    print await t
    print u.IsDone( ), u.Result( )
end sub

async.RunSub( Main( ) )
```

Output:

```
made
running
 42
true           42
```

The plain `Task` of an `async sub`:

```freebasic
#import "std/async"

async sub Chime( byval n as int32 )
    for i as int32 = 1 to n
        await async.Delay( 10 )
        print "chime"; i
    next
end sub

async sub Main( )
    dim as async.Task t = async.StartSub( Chime( 2 ) )
    print t.IsDone( )
    await t
    print t.IsDone( )

    dim as async.Task u = async.StartSub( Chime( 100 ) )
    await async.Yield( )                 '' u runs to its first Delay
    u.Cancel( )
    print u.IsCancelled( )
end sub

async.RunSub( Main( ) )
```

Output:

```
false
chime 1
chime 2
true
true
```

## See Also

- [Start](Modern-Async-Start)
- [StartSub](Modern-Async-StartSub)
- [TaskGroup](Modern-Async-TaskGroup)
- [Outcome](Modern-Async-Outcome)
- [Async and Await](Category-Async-Await#async-procedures)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
