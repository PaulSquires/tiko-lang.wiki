[Home](Home) › [All Categories](Categories) › **Error Propagation**

# Error Propagation

```freebasic
#import "std/outcome"
using outcome

function LoadPort( byref path as ustring ) as Result( of int64, ustring )
    dim as ustring text = ReadText( path )?      ' a failure returns from LoadPort here
    dim as int64 port = ParsePort( text )?
    return Ok( port )
end function

discard SaveLog( "started" )                     ' dropped on purpose: no warning
```

Three pieces work on [Result](Category-Result) and [Optional](Category-Optional): the postfix `?`, which passes a failure up to the caller, the warning **TKO1151** for a result nobody looked at, with `discard` to say that was meant, and the `mustuse` type word, which extends the warning to a type of your own. A third, separate switch, [`-fcleanup-on-error`](Compiler-Option-Fcleanup-On-Error), is about runtime errors rather than `Result`.

New code returns a `Result` and uses `?`. A runtime error is a bug, not control flow: [`On Error`](On-Error) stays for code written for FreeBASIC.

## The Postfix `?`

`x?` is the value inside `x` when `x` holds one. When it does not, the enclosing function returns at once:

| `x` is | `x?` is | when `x` holds no value, the function returns |
|---|---|---|
| `Result( of T, E )` | the `T` | `Fail( e )` with `x`'s failure |
| `Optional( of T )` | the `T` | `None` |

```freebasic
function Twice( byval k as int32 ) as Optional( of int32 )
    return Some( Find( k )? * 2 )               ' no value from Find: Twice returns None
end function
```

**What runs on the way out.** The early return is an ordinary `return`: every [`defer`](Category-Defer) and every destructor of the scopes it leaves runs, and the temporaries the statement had already built are released. In a call's argument list it leaves in place, so arguments evaluated before it have run and the ones after have not -- and arguments are evaluated **right to left**, as in FreeBASIC.

**The failure type.** In a function returning `Result( of T2, E2 )`, `x?` over a `Result( of T, E )` needs `E` to be `E2`, `E2` to have a constructor taking an `E`, or `E` to have an [`operator cast`](Operator-Cast) to `E2`. The constructor is asked first, as an initialiser asks it:

```freebasic
type AppError
    as ustring msg
    declare constructor( )
    declare constructor( byref m as ustring )   ' a ustring failure becomes an AppError
end type

function Conv( ) as Result( of int32, AppError )
    dim as int32 v = ReadCount( )?              ' ReadCount returns Result( of int32, ustring )
    return Ok( v + 1 )
end function
```

`?` works in any expression of a function, a method or a lambda: an assignment, an argument, an `if` condition, a string concatenation. At the **start** of a statement `?` is still [`Print`](Print).

### Where It Is Refused

| | |
|---|---|
| TKO1330 | the operand is not a `std/outcome` `Optional` or `Result` |
| TKO1331 | the enclosing procedure cannot return the failure: a `sub`, a constructor or destructor, module-level code, a function with a byref result or one returning another type |
| TKO1332 | an `Optional` inside a function returning a `Result`, or the reverse: the failure cannot change kind. Test it with [`match`](Category-Match) |
| TKO1333 | no constructor of the function's failure type takes the operand's failure type, and the operand's failure type has no cast to it |

## One Failure Type: `IError` and `AnyError`

Each `std` module has its own error type (`fs.FsError`, `json.JsonError`, `net.NetError`, ...), and every one of them implements the interface `outcome.IError`:

| Member | Returns |
|---|---|
| `Domain( )` | the module's name: `"fs"`, `"json"`, `"net"`, ... |
| `Code( )` | the module's own error code, as an `int32`; it means something together with `Domain( )` |
| `OsCode( )` | the operating system's or library's code, `0` when there is none |
| `Message( )` | the module's own message |

`outcome.AnyError` has a constructor taking any `IError`, so `?` carries every `std` error into one failure type:

```freebasic
#import "std/outcome"
#import "std/fs"
#import "std/json"
using outcome

function LoadConfig( byref path as const ustring ) as Result( of json.JsonValue, AnyError )
    dim as ustring text = fs.ReadAllText( path )?      ' an FsError becomes an AnyError
    dim as json.JsonValue doc = json.Parse( text )?    ' and so does a JsonError
    return Ok( of json.JsonValue, AnyError )( doc )
end function
```

An `AnyError` copies the four answers: an `IError` value is only a reference to an error that is gone once its `Result` is, so `AnyError` can be stored and returned like any value, and the original type is not recoverable from it. It implements `IError` itself, and `AnyError( domain, code, osCode, message )` builds one directly.

An application's error type joins in by implementing `IError`, its methods saying which member they provide (`declare const function Message( ) as ustring implements IError.Message`). A sum type can too: an `implements IError` line in its body passes through to the type the sum becomes.

## Must-Use: TKO1151

A statement that calls a function and drops a `Result`, an `Optional` or a `mustuse` type gets a warning:

```freebasic
Save( "a" )            ' warning TKO1151: the 'result( of boolean, ustring )' that 'save( )'
                       ' returns is discarded: check it, propagate it with '?', or write
                       ' 'discard save( ... )'
```

The three ways to answer it:

```freebasic
if Save( "a" ).IsOk( ) = false then print "not saved"    ' check it
Save( "a" )?                                             ' propagate it
discard Save( "a" )                                      ' drop it, on purpose
```

`discard` is a contextual word: a program with its own procedure called `discard` keeps it, and inside a type with a `Discard` method the word is that method. A warning that must not appear at all is switched off with `-Wno-TKO1151`. In a [strict file](Category-Strict) TKO1151 is an error, and `-Wno-TKO1151` does not silence it.

### `mustuse` Types

```freebasic
type ParseError mustuse
    as int32 code
end type
```

`mustuse` after a type's name (or after its base, in either order with `nomove`) makes every function returning that type warn when its result is dropped, as `Result` does.

## Runtime Errors

A runtime error -- `error 5`, an array bounds check, `Value( )` of an empty `Optional` -- leaves through [`On Error`](On-Error) or ends the program, and by default no destructor or `defer` of the procedures it leaves runs, as in FreeBASIC. [`-fcleanup-on-error`](Compiler-Option-Fcleanup-On-Error) changes that for the code it compiles, and so does [`#strict`](Category-Strict) for the file it is written in.

## Differences from FreeBASIC

- Not in FreeBASIC: fbc 1.10.1 rejects a `?` after an expression, and has no must-use warning.

## See also

- [Result](Category-Result)
- [Optional](Category-Optional)
- [Sum Types](Category-Sum-Types)
- [Compiler Option: -fcleanup-on-error](Compiler-Option-Fcleanup-On-Error)
- [Strict Files](Category-Strict)
- [Error Handling](Error-Handling)
