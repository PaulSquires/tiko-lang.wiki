[Home](Home) › **Compiler Option: -eoverflow**

# Compiler Option: -eoverflow

> **In tiko:** stop the program with runtime error 20, *integer overflow*, when signed integer arithmetic overflows or an implicit conversion into a smaller signed type loses the value.

## Syntax

`-eoverflow`

## Description

Without it, signed integer arithmetic wraps, as in FreeBASIC: `2147483647 + 1` stored in an `int32` is `-2147483648`. With it, the program stops instead, naming the line:

```freebasic
#cmdline "-eoverflow"
dim as int32 n = 2147483647
n += 1                      '' stops here
print n
```

```
Aborting due to runtime error 20 (integer overflow) at line 3 of demo.tiko()
```

Two things are checked:

| Check | Where |
|---|---|
| The operation | `+`, `-`, `*` and unary `-` on a signed integer (`int8` to `int64`, `integer`) |
| The value stored | an **implicit** conversion into `int8`/`byte`, `int16`/`short` or `int32`/`long` from a wider integer: an assignment, an initialiser, a compound assignment (`+=`, ...), an argument, `return` and `function =` |

The second check is what catches a 32-bit overflow: tiko computes `int32 + int32` as `integer`, as FreeBASIC does, so the sum itself never overflows -- storing it back does.

Not checked, so still wrapping:

- **Unsigned arithmetic**: `uint32`, `ulong`, `uinteger`, ... -- a hash or a checksum wraps on purpose.
- **Explicit conversions**: `clng`, `cint`, `cshort`, `cbyte`, `cast( int32, x )` keep the low bits.
- A `for` loop's step, pointer arithmetic, bitfields, and arithmetic on two constants (the compiler folds it).

The error goes through the same path as the [`Error`](Error) statement, so an [`On Error`](On-Error) handler catches it, and [`Err`](Err) is `20`. Error 20 is tiko's own: FreeBASIC's runtime error codes stop at 19.

Each check is one instruction after the operation and a branch that is never taken while nothing overflows; at `-O2` the cost is small but not nothing. `tiko build`'s `debug` and `asan` profiles add `-eoverflow`; `release` does not, and `overflow = false` in a `[profile.<name>]` table turns it off (see [tiko build](Category-Tiko-Build#profiles)).

## Remarks

- **The toolchain's own modules are not checked.** A program built with `-eoverflow` compiles the `std` (and `sys`, vendor) modules it imports with its options, but code under the toolchain's `pkg/` keeps wrapping: `std/numeric`'s `AddWrapping` is `a + b` on purpose, and `MulChecked` multiplies and then tests the result. The checks are for the program's own code; a library of yours built from source is checked like the rest of the program.
- `-eoverflow` is not part of [`-exx`](Compiler-Option-Exx), and does not change [`__FB_ERR__`](Fb-Err): a program built with `-exx` behaves exactly as under FreeBASIC.
- It is part of the module and unit cache keys, so nothing compiled without it is reused.

### Differences from FreeBASIC

- Not in FreeBASIC, where signed overflow always wraps.

### See also

- [Compiler Option: -etrace](Compiler-Option-Etrace)
- [Compiler Option: -exx](Compiler-Option-Exx)
- [Error Handling](Error-Handling)
- [tiko build](Category-Tiko-Build)
