[Home](Home) › [All Categories](Categories) › **Delegates**

# Delegates

```freebasic
type IntFn as delegate function( byval x as int32 ) as int32

function MakeAdder( byval n as int32 ) as IntFn
    return function[ byval n ]( byval x as int32 ) as int32 : return x + n : end function
end function

dim as IntFn add5 = MakeAdder( 5 )        ' the closure outlives MakeAdder's frame
print add5( 10 )                           ' 15

dim as IntFn fns( 2 )
fns( 0 ) = @Square                         ' a procedure
fns( 1 ) = add5                            ' a capturing lambda, shared
fns( 2 ) = @counter.Bump                   ' a method, bound to its object
```

A delegate is a **callable value**: anything that can be called with one signature, in one type. A procedure, a lambda, a capturing lambda and a method bound to an object all convert to it, so one array, one field or one parameter can hold any of them.

## Why They Exist

A [capturing lambda](Category-Lambdas) is a stack object of its own type. It cannot be returned, stored in a field or an array, or passed anywhere but a generic parameter, and two lambdas with the same signature are two different types. A procedure pointer can go anywhere but carries no state.

A delegate is the third kind: it has a signature as a procedure pointer does, and it carries its state as a closure does.

## The Type

```freebasic
type Action as delegate sub( )
type Pred   as delegate function( byref p as Person ) as boolean
dim as delegate sub( byref msg as ustring ) onLog
```

It is written as a procedure-pointer type with `delegate` in front. Parameters, `byval` / `byref` and the result type mean what they mean for a procedure pointer.

`delegate` is a keyword only directly before `sub` or `function` in a type. Everywhere else it is an ordinary name: `dim as int32 delegate` still works.

A plain `function( ... ) as T` stays a C procedure pointer, unchanged.

## What Converts To A Delegate

| Source | What the delegate holds | Cost |
| --- | --- | --- |
| a procedure, `@Proc`, a procedure-pointer value, a non-capturing lambda | the procedure | nothing |
| a capturing lambda | its closure, moved to the heap and counted | one allocation |
| a closure variable (`var c = function[ ... ]`) | a copy of its closure on the heap | one allocation |
| `@obj.Method`, `@p->Method` | the method and the object's address | nothing |
| `nullptr` | nothing: the empty delegate | nothing |

The conversion is implicit wherever a delegate is expected: an initialiser, an assignment, an argument, a `return`. The signature must match exactly. A procedure of another signature is `TKO1009 ... the signatures differ`.

Nothing converts implicitly out of a delegate. A delegate is not a C procedure pointer: `dim as function( ... ) as int32 p = f` is TKO1009, and C APIs keep their procedure pointers.

A capturing lambda that is not converted stays what it always was: a stack object with no allocation.

## Semantics

| | |
| --- | --- |
| Size | three pointers: the procedure, the environment, and the closure's release procedure. 24 bytes on 64-bit. |
| Copy | copies the three words and adds one to the closure's count. Copies SHARE the closure: a counter copied into two places counts once. |
| Drop | subtracts one. At zero the closure's captures are destroyed and its block freed. |
| Move | `move( f )` leaves `f` empty. |
| Threads | the count is atomic under `-mt`. A delegate passed to `spawn` is copied like any argument. |
| Call | `f( args )`. Calling an empty delegate under `-exx` is runtime error 7, null pointer access, at the caller's line. |
| Empty | `f = nullptr`, `f <> nullptr` and `if f then` test it. A delegate starts empty. |
| Equality | none. Two delegates do not compare (TKO0720): two closures with equal captures are not meaningfully the same handler. |

## Bound Methods

```freebasic
dim as delegate sub( ) onClick = @form.SaveClicked     ' calls form.SaveClicked( )
dim as Animal ptr pa = @rex
dim as delegate sub( ) speak = @pa->Speak                ' a virtual method: Dog's, if rex is a Dog
```

`@obj.Method` binds the object where a delegate is expected. Into a procedure pointer it is still TKO1310, because a procedure pointer cannot carry the object.

The object is **borrowed**: the delegate holds its address and does not keep it alive. Remove the handler before the object goes.

## Lifetime -- byref Captures

A `byref` capture is an address into the frame that owns the variable. A delegate exists to be stored, so a lambda capturing a procedure's variable `byref` and converted to a delegate is a warning:

```freebasic
function MakeCounter( ) as delegate sub( )
    dim as int32 n = 0
    return sub[ byref n ]( ) : n += 1 : end sub
    ' warning TKO1311: a delegate keeps 'n', captured byref, as an address into the frame
    '                 that owns it; it dangles once that frame returns
end function
```

Capture `byval` instead, and the delegate owns a copy. A `byref` capture of a module-level, `shared` or `static` variable is not warned about: that variable outlives every frame. A closure variable converted later is not traced back to its lambda, so it is not warned about either.

## Generics And Inference

A delegate type may name a generic's type parameters, and a lambda argument's DECLARED types fill them in:

```freebasic
function Apply( of T, U )( byval x as T, byval f as delegate function( byval v as T ) as U ) as U
    return f( x )
end function

print Apply( 4, function( byval v as int32 ) as ustring : return "[" & v & "]" : end function )
' T = int32 and U = ustring, both read off the lambda
```

The lambda's types win over the other arguments, which then convert: above, the literal `4` alone would have made T `integer`. This is matching, not lambda type inference: the lambda's parameter and result types are written.

A bound method and a delegate-typed argument answer the same way, from the method's declared parameters and result or from the delegate's signature:

```freebasic
type Scale
    as int32 k
    declare function Label( byref x as int32 ) as ustring
end type
function Scale.Label( byref x as int32 ) as ustring : return "n" & ( x * k ) : end function

dim as Scale tens : tens.k = 10
dim as containers.Array( of int32 ) xs = { 1, 2, 3 }
var labels = containers.MapArray( xs, @tens.Label )     ' T = int32, U = ustring, from Label

dim as delegate function( byref x as int32 ) as int32 twice = function( byref x as int32 ) as int32 : return x * 2 : end function
var doubled = containers.MapArray( xs, twice )          ' T = int32, U = int32, from the delegate
```

An overloaded method answers nothing (which overload is meant is not known yet): write the type arguments, `MapArray( of int32, ustring )( xs, @tens.Label )`.

## In The Standard Library

`std/containers` maps, filters and reduces an `Array` through a delegate:

```freebasic
#import "std/containers"
var names  = containers.MapArray( people, function( byref p as Person ) as ustring : return p.name : end function )
var adults = containers.FilterArray( people, function( byref p as Person ) as boolean : return p.age >= 18 : end function )
var total  = containers.ReduceArray( orders, 0.0, function( byval acc as float64, byref o as Order ) as float64 : return acc + o.total : end function )
```

`Map` is the hash map's name, hence the `-Array` suffix. In a hot loop the generic `...By` forms (`SortBy`, `LowerBoundBy`) take any callable as a type parameter and allocate nothing.

The `-Iter` forms are **lazy** and take any iterable — an `Array`, `Map`, `Set`, `LinkedList`, `Channel`, your own type with a `GetIterator( )`, or another adaptor. They build nothing: each returns a small value holding the source's iterator and the delegate, and the work happens as a `for each` or a terminal walks it.

```freebasic
var evens = containers.FilterIter( xs, function( byref x as int32 ) as boolean : return ( x and 1 ) = 0 : end function )
var sq    = containers.MapIter( evens, function( byref x as int32 ) as int32 : return x * x : end function )
for each v as int32 in containers.TakeIter( sq, 3 )    ' squares three numbers, and stops
    print v;
next
print containers.ReduceIter( evens, 0, function( byval acc as int32, byref x as int32 ) as int32 : return acc + x : end function )
```

`MapIter`, `FilterIter`, `TakeIter`, `SkipIter`, `TakeWhileIter` and `SkipWhileIter` adapt; `ToArray`, `ReduceIter` and `CountIter` walk. A container must outlive an adaptor over it, as it must outlive any iterator. Built-in arrays, strings and spans have no `GetIterator( )` and are not sources. (`pkg/std/containers/lazy.tiko`)

`std/events` keeps lists of handlers:

```freebasic
#import "std/events"
dim as events.Event( of ustring ) saved
dim as int32 token = saved.Add( sub( byref p as ustring ) : print "saved "; p : end sub )
saved.Add( @auditLog.OnSaved )
saved.Raise( "report.pdf" )      ' calls both, in the order added
saved.Remove( token )            ' by the token Add returned: delegates have no equality
```

`Event`, `Event( of A )` and `Event( of A, B )` take handlers of no, one and two `byref` arguments. Raise calls a snapshot, so a handler may add or remove handlers while it runs.

## Diagnostics

| Case | tiko |
| --- | --- |
| a procedure or lambda of another signature | `TKO1009: '...' does not convert to 'delegate ...': the signatures differ` |
| a delegate into a procedure pointer | `TKO1009: 'delegate ...' does not convert to '... ptr'` |
| two delegates compared | `TKO0720: no operator = compares this type` |
| `@obj.Method` into a procedure pointer | `TKO1310` |
| a lambda capturing a procedure's variable byref, converted | warning `TKO1311` (an error in a [strict file](Category-Strict)) |
| an empty delegate called, `-exx` | runtime error 7 |

## Implementation

The type is a synthetic three-pointer type built in `src/symbols/delegate.tiko`, marked `TF_DELEGATE`, carrying its signature. Check records each conversion's kind on the value (`COER_DLG_PROC`, `COER_DLG_CLOSURE`, `COER_DLG_NULL`, `COER_DLG_BOUND`, `src/symbols/semdelegate.tiko`) and lowering reads it (`src/mir/lowerdelegate.tiko`). Copy, assignment and release are the runtime's (`lib/rt/src/oop/delegate.tiko`): a count in front of the heap closure, and per closure type one release procedure that destroys the captures and frees the block.

A call loads the procedure and the environment and branches once: with no environment it calls the procedure with the arguments alone; with one it passes the environment first, which is exactly a closure's own invoke procedure and a method's `this`. No adapter thunk is generated per signature.

## Tests

tiko's own suite: `tests/mir/delegate-run.test` (every conversion, calls, copies, move, the empty tests, bound and virtual methods, inference, the closure's destructor balance), `delegate-std-run.test` (std/containers and std/events), `bound-method-generic-run.test` (a bound method into a generic's delegate parameter, written and inferred), `delegate-mt-run.test` (one delegate copied from eight goroutines under `-mt`), `delegate-exx-run.test` (the empty call) and `tests/diagnostics/delegate-refusals.test`.

There is no fbc ground truth: fbc has no delegates. What must not change -- every vendored lambda test -- is the ground truth for the rest.

---

[Home](Home) · [Keyword Index](Keyword-Index)
