[Home](Home) › **Compiler Option: -fstrict**

# Compiler Option: -fstrict

> **In tiko:** every file of the program's own package is a [strict file](Category-Strict), as if each began with `#strict`.

## Syntax

`-fstrict`

## Description

`-fstrict` is the command-line form of `strict = true` in a `tiko.toml`'s `[lang]` table (see [A Strict Project](Category-Strict#a-strict-project)). The package is found from the first source file:

- **with a `tiko.toml`** (or `project.toml`) at or above its directory, every file whose nearest manifest is that one: the program's sources, the headers it includes from inside the package, and the package's own modules;
- **without one**, every file under the first source's directory.

The standard library, the headers that come with tiko, dependencies and nested packages are never made strict by it. A file that says `#strict off` stays out.

```freebasic
' calc.tiko, built with: tiko -fstrict calc.tiko
dim as float64 rate = 0.25
dim as int32 pct = rate * 100
print pct
```

```
calc.tiko(3,14): error TKO1340: in a strict file 'float64' does not convert to 'int32' silently: round it with cint( ) or truncate it with fix( )
```

A strict file's procedures get bounds, null and overflow checks, the procedure's name in the message, and cleanups on a runtime error, in every build, so `-fstrict -O2` is a checked release build of the package's own code.

## Remarks

- A package whose `tiko.toml` says `[lang] strict = true` needs no `-fstrict`: the compiler reads the setting itself.
- It may be given in a `#cmdline` directive.
- It is part of the module and unit cache keys.

### Differences from FreeBASIC

- Not in FreeBASIC.

### See also

- [Strict Files](Category-Strict)
- [tiko build](Category-Tiko-Build#lang)
- [Compiler Option: -exx](Compiler-Option-Exx)
