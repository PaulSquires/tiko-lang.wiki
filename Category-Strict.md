[Home](Home) › [All Categories](Categories) › **Strict Files**

# Strict Files

```freebasic
#strict

enum Level
    Low, High
end enum

dim as int32 total = 7
dim as int32 half = total \ 2               ' not 'total / 2': that is a float64
dim as boolean any_ = total <> 0            ' not 'total'
dim as Level lv = cast( Level, 1 )          ' not '1'
print half, any_, lv
```

```
 3             true           1
```

`#strict` on a line of its own makes **the file it is written in** a strict file. A strict file keeps every rule of the `#lang "fb"` dialect and adds a few of its own: conversions that lose information or meaning must be written, a few warnings become errors, and the runtime checks a debug build makes are made in every build. A file without `#strict` compiles exactly as before, so FreeBASIC code and strict code mix in one program, each with its own rules.

The directive may stand anywhere in the file, and applies to all of it. It does not reach the files the file includes: a header written for FreeBASIC stays one. Anything after the word on the same line is ignored, with warning TKO1345.

## What Changes in a Strict File

### Conversions that must be written

| Error | The value | stored into | Write instead |
|---|---|---|---|
| TKO1340 | a `float32` or `float64` | an integer | `cint( x )` to round, `fix( x )` to truncate, or `\` for an integer division |
| TKO1341 | an integer, a float or an enum | a `boolean` | a comparison, as in `n <> 0`, or `cbool( n )` |
| TKO1342 | an integer, a float, a boolean, or another enum's value | an enum | `cast( Level, n )` |

"Stored" means an initialiser, an assignment (a compound one such as `n += 0.5` too), a `return` or `function =`, and an argument passed to a parameter. The example above, written the FreeBASIC way:

```
w1.tiko(8,14): error TKO1340: in a #strict file 'float64' does not convert to 'int32' silently: round it with cint( ) or truncate it with fix( )
w1.tiko(9,16): error TKO1341: in a #strict file 'int32' does not convert to boolean silently: compare it, as in '<> 0', or write cbool( )
w1.tiko(10,14): error TKO1342: in a #strict file 'integer' does not convert to the enum 'level' silently: write cast( level, ... )
```

A comparison is a truth value, although FreeBASIC types `x > 3` as an integer: `dim as boolean ok = x > 3` is accepted, and so is any value built from comparisons with `andalso`, `orelse`, `not`, `and`, `or` and `xor`. Widening is never refused: an integer into a `float64`, an enum into an integer, a boolean into an integer.

### Declarations

| Error | What |
|---|---|
| TKO1343 | a method that overrides an inherited virtual method must say `override`. A destructor need not. |
| TKO1344 | `spawn F( ... )` where `F` has a pointer parameter: a goroutine shares memory through a [channel](Category-Goroutines-and-Channels) or a copied value, not a raw pointer. |

### Warnings that are errors

| | |
|---|---|
| TKO1151 | a dropped `Result`, `Optional` or `mustuse` value ([Error Propagation](Category-Error-Propagation)) |
| TKO1311 | a delegate that keeps a local captured `byref` ([Delegates](Category-Delegates)) |

In a strict file `-Wno-TKO1151` and `-Wno-TKO1311` do not silence them.

### Runtime checks in every build

The procedures written in a strict file are compiled as if with [`-earray`](Compiler-Option-Earray), [`-enullptr`](Compiler-Option-Enullptr), [`-elocation`](Compiler-Option-Elocation), [`-eoverflow`](Compiler-Option-Eoverflow) and [`-fcleanup-on-error`](Compiler-Option-Fcleanup-On-Error), whatever the command line says: an array index out of bounds is runtime error 6, a null pointer dereference error 7, signed overflow error 20, the message names the procedure, and the destructors and `defer`s of the procedures an error leaves run before its handler or the abort.

```freebasic
#strict
function Add( byval x as int32 ) as int32
    return x + 2147483647
end function
print Add( 0 )
print Add( 1 )
```

```
 2147483647

Aborting due to runtime error 20 (integer overflow) at line 3 of add.tiko::ADD()
```

The choice is per procedure, by the file it is written in: a strict procedure calling a FreeBASIC one checks its own code and not the callee's.

## Remarks

- An error inside a macro's expansion is reported at the macro's definition, so the file that **defines** a macro decides: a macro from a FreeBASIC header used in a strict file is not judged.
- `#strict` is part of the source, so it is part of the module and unit cache keys like any other line.
- No project-wide switch yet: each file says `#strict` itself.

## Differences from FreeBASIC

- Not in FreeBASIC: fbc 1.10.1 refuses `#strict` with error 17, *Syntax error*. Guard it with `#ifdef __TIKO_COMPILER__` ... `#endif` in a file both compilers build.

## See also

- [Error Propagation](Category-Error-Propagation)
- [Compiler Option: -fcleanup-on-error](Compiler-Option-Fcleanup-On-Error)
- [Compiler Option: -eoverflow](Compiler-Option-Eoverflow)
- [Compiler Option: -exx](Compiler-Option-Exx)
- [Compiler Error Messages](Compiler-Error-Messages)
