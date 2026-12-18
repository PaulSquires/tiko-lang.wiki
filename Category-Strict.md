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

The directive may stand anywhere in the file, and applies to all of it. It does not reach the files the file includes: a header written for FreeBASIC stays one. Anything after the word on the same line but `off` is ignored, with warning TKO1345.

A whole project can be strict without writing `#strict` in every file: see [A Strict Project](#a-strict-project).

## What Changes in a Strict File

### Conversions that must be written

| Error | The value | stored into | Write instead |
|---|---|---|---|
| TKO1340 | a `float32` or `float64` | an integer | `cint( x )` to round, `fix( x )` to truncate, or `\` for an integer division |
| TKO1341 | an integer, a float or an enum | a `boolean` | a comparison, as in `n <> 0`, or `cbool( n )` |
| TKO1342 | an integer, a float, a boolean, or another enum's value | an enum | `cast( Level, n )` |

"Stored" means an initialiser, an assignment (a compound one such as `n += 0.5` too), a `return` or `function =`, and an argument passed to a parameter. The example above, written the FreeBASIC way:

```
w1.tiko(8,14): error TKO1340: in a strict file 'float64' does not convert to 'int32' silently: round it with cint( ) or truncate it with fix( )
w1.tiko(9,16): error TKO1341: in a strict file 'int32' does not convert to boolean silently: compare it, as in '<> 0', or write cbool( )
w1.tiko(10,14): error TKO1342: in a strict file 'integer' does not convert to the enum 'level' silently: write cast( level, ... )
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

## A Strict Project

`strict = true` in the `[lang]` table of `tiko.toml` makes **every file of the package** strict, as if each began with `#strict`:

```toml
[package]
name = "shop"

[lang]
strict = true

[target.shop]
main = "src/main.tiko"
```

```freebasic
' src/main.tiko -- no #strict, but the package is strict
#include once "legacy.bi"

dim as float64 price = 9.99
dim as int32 cents = price * 100
print cents; Rounded( price )
```

```freebasic
#strict off
' src/legacy.bi -- written for FreeBASIC: its conversions stay implicit
function Rounded( byval d as float64 ) as int32
    return d
end function
```

```
src/main.tiko(5,14): error TKO1340: in a strict file 'float64' does not convert to 'int32' silently: round it with cint( ) or truncate it with fix( )
```

With `cint( price * 100 )` the program builds and prints ` 999 10`.

**Which files.** A file belongs to the package when the nearest `tiko.toml` (or `project.toml`) at or above its directory is the package's own. That takes in the program's sources, the headers it includes from inside the package, and the package's own [modules](Packages-and-Modules-Tutorial). It leaves out the standard library, the headers that come with tiko, the package's dependencies and any package nested inside it: each package decides for itself, so a dependency is strict when its own `tiko.toml` says `[lang] strict = true`, whoever builds it, and a strict project does not make its dependencies strict.

**`#strict off`** keeps one file out: a FreeBASIC file in a strict package, or a file on its way to strict. It answers for that file only; the headers it includes keep their package's rule.

**The compiler reads the setting itself**, so `tiko build`, `tiko run`, `tiko test` and a plain `tiko src/main.tiko` agree. [`-fstrict`](Compiler-Option-Fstrict) does the same on the command line, for a project with no `tiko.toml`: every file under the first source's directory is then strict. The setting is the same in every [profile](Category-Tiko-Build#profiles): what compiles in a debug build compiles in a release one.

## Remarks

- An error inside a macro's expansion is reported at the macro's definition, so the file that **defines** a macro decides: a macro from a FreeBASIC header used in a strict file is not judged.
- `#strict` is part of the source, so it is part of the module and unit cache keys like any other line.
- A project-wide setting is part of the module and unit cache keys too: an object built without a strict package's checks is never reused by a build with them, or the reverse.

## Differences from FreeBASIC

- Not in FreeBASIC: fbc 1.10.1 refuses `#strict` and `#strict off` with error 17, *Syntax error*. Guard them with `#ifdef __TIKO_COMPILER__` ... `#endif` in a file both compilers build. fbc has no `[lang]` table or `-fstrict`.

## See also

- [Error Propagation](Category-Error-Propagation)
- [Compiler Option: -fstrict](Compiler-Option-Fstrict)
- [tiko build: the manifest](Category-Tiko-Build#lang)
- [Compiler Option: -fcleanup-on-error](Compiler-Option-Fcleanup-On-Error)
- [Compiler Option: -eoverflow](Compiler-Option-Eoverflow)
- [Compiler Option: -exx](Compiler-Option-Exx)
- [Compiler Error Messages](Compiler-Error-Messages)
