[Home](Home) › **Compiler Option: -fno-checks**

# Compiler Option: -fno-checks

> **In tiko:** turns off the checks an unoptimised build makes by default in the program's own `.tiko` files.

## Syntax

`-fno-checks`

## Description

A compile without `-O` (or with `-O0`) checks, in every procedure written in a `.tiko` or `.ti` file of the program's own package, what [`-earray`](Compiler-Option-Earray), [`-enullptr`](Compiler-Option-Enullptr) and [`-elocation`](Compiler-Option-Elocation) check: an array index out of bounds is runtime error 6, a null pointer dereference error 7, and the message names the procedure.

```freebasic
' go.tiko, built with: tiko go.tiko
sub Go( )
    dim as int32 a(0 to 3)
    dim as int32 n = valint( "7" )
    print a(n)
end sub
Go( )
```

```
Aborting due to runtime error 6 (out of bounds array access) at line 5 of go.tiko::GO(),
'A' accessed with invalid index = 7, must be between 0 and 3
```

`-fno-checks` builds it the way fbc does, with no checks unless an `-e` option asks for them.

**Which code.** The program's own package: every file whose nearest `tiko.toml` (or `project.toml`) is the program's, or with none, every file under the first source's directory -- the same files as a [strict project](Category-Strict#a-strict-project). The standard library, dependencies and nested packages are not checked by default. A `.bas` or `.bi` file never is: FreeBASIC code compiles as fbc compiles it. The file a procedure is written in decides, so a procedure in an included `.bi` is unchecked in a checked program, and one in an included `.ti` is checked.

**When.** Only in an unoptimised build: `-O1`, `-O2`, `-O3` and `-Os` drop the default checks, so `tiko build`'s `release` profile is unchecked as before (its `debug` profile has `-exx`, which includes them). Signed overflow ([`-eoverflow`](Compiler-Option-Eoverflow)) and stack traces ([`-etrace`](Compiler-Option-Etrace)) are not among them: ask for those, or use `tiko build`'s debug profile.

## Remarks

- The default checks are each procedure's own, by its file, so [`__FB_ERR__`](Fb-Err) does not count them: it reads 0 in a bare compile, as in fbc.
- The checks are lowered inline: a loop of array reads costs about what it does under `-exx`.
- It may be given in a `#cmdline` directive. The default checks are part of a module's cache key, so an object built without them is never reused by a build with them.
- A [strict file](Category-Strict) is checked in every build, `-O2` and `-fno-checks` included.

### Differences from FreeBASIC

- fbc checks nothing unless asked: `fbc x.bas` has no bounds or null checks. tiko keeps that rule for `.bas` and `.bi` files and checks `.tiko` files by default.

### See also

- [Compiler Option: -exx](Compiler-Option-Exx)
- [Strict Files](Category-Strict)
- [tiko build](Category-Tiko-Build#profiles)
- [Error Handling](Error-Handling)
