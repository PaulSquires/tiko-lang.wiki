[Home](Home) › [Async and Await](Category-Async-Await) › **AsyncStream.GetAsyncIterator**

# AsyncStream.GetAsyncIterator

Returns the walk over a stream: await MoveNextAsync for each element, then read Value.

## Syntax

```freebasic
dim as async.AsyncIter( of E ) it = s.GetAsyncIterator( )
while await it.MoveNextAsync( )
    ... it.Value( ) ...
wend
```

## Notes

- What `for each await` calls. Written out, the walk is an `async.AsyncIter( of E )`:
  - `await it.MoveNextAsync( )` runs the body to its next `yield` (true) or its end (false);
  - `it.Value( )` is the element, valid until the walk moves on. Read before a `true`, it is runtime error 1.
- The walk shares the body with the stream; the last handle to go destroys a body not yet finished.
- **Any type can be walked** by `for each await` if it has a `GetAsyncIterator( )` whose result has `MoveNextAsync( )`, awaitable and giving a boolean, and `Value( )` (TKO1413 names the one missing). [TaskGroup](Modern-Async-TaskGroup-GetAsyncIterator) and `tasks.Channel` are walked this way.

## Examples

```freebasic
#import "std/async"

async generator function Words( ) as ustring
    yield "one"
    await async.Delay( 10 )
    yield "two"
end function

async sub Main( )
    dim as async.AsyncStream( of ustring ) s = Words( )
    dim as async.AsyncIter( of ustring ) it = s.GetAsyncIterator( )
    while await it.MoveNextAsync( )
        print it.Value( )
    wend
    print "end"
end sub

async.RunSub( Main( ) )
```

Output:

```
one
two
end
```

## See Also

- [AsyncStream](Modern-Async-AsyncStream)
- [TaskGroup.GetAsyncIterator](Modern-Async-TaskGroup-GetAsyncIterator)
- [Async and Await](Category-Async-Await#async-streams)

---

**Library:** `std/async`  
**Category:** [Async and Await](Category-Async-Await)
