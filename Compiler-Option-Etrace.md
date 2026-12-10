[Home](Home) › **Compiler Option: -etrace**

# Compiler Option: -etrace

> **In tiko:** when the program stops on a runtime error, print the chain of procedure calls that led to it, each with the line it had reached.

## Syntax

`-etrace`

## Description

A runtime error message names one line. With `-etrace`, the message is followed by the calls that led there, most recent first:

```freebasic
#cmdline "-exx -etrace"
dim shared as int32 arr( 0 to 3 )

sub Inner( byval i as int32 )
    arr( i ) = 1
end sub

sub Outer( byval i as int32 )
    Inner( i + 1 )
end sub

Outer( 4 )
```

```
Aborting due to runtime error 6 (out of bounds array access) at line 5 of demo.tiko::INNER(), 
'ARR' accessed with invalid index = 5, must be between 0 and 3

Stack trace (most recent call first):
  INNER() at line 5 of demo.tiko
  OUTER() at line 9 of demo.tiko
  (module level) at line 12 of demo.tiko
```

The trace is printed for every way the runtime stops a program with a message: a runtime error no handler took (with [`-e`](Compiler-Option-E), [`-ex`](Compiler-Option-Ex), [`-exx`](Compiler-Option-Exx) or [`-eoverflow`](Compiler-Option-Eoverflow)), a crash the runtime turns into an error (a null pointer, a division by zero), and a failed [`Assert`](Assert). A crash needs only `-etrace` and `-e` to be reported with a line at all: the signal's own message has none.

**How it works.** Each procedure, and the module-level code, keeps a small record on its own stack -- its name, its file, the line it has reached -- linked to its caller's. Every statement stores its line; the runtime walks the records when it stops the program. Nothing is read from debug information, so `-g` is not needed and an optimised build traces the same way. A thread has a chain of its own.

The cost is two runtime calls per procedure call and two stores per statement. A loop of nothing but calls to a one-line function runs about a third slower than under `-exx` alone; code that is mostly calls to tiny procedures can take two to four times as long. `tiko build`'s `debug` and `asan` profiles add `-etrace`; `release` does not, and `trace = false` in a `[profile.<name>]` table turns it off (see [tiko build](Category-Tiko-Build#profiles)).

## Remarks

- Only procedures compiled with `-etrace` appear: a library built without it, or the runtime itself, is not in the chain, and its caller is shown at the line of the call.
- After an [`On Error`](On-Error) handler takes an error, the chain is the handler's procedure and its callers again; procedures the jump left are not shown.
- A loop's condition is evaluated after the body: an error in it is shown at the body's last line.
- At most 64 calls are printed, then `... N more`.
- `-etrace` is not part of [`-exx`](Compiler-Option-Exx) and does not change [`__FB_ERR__`](Fb-Err). It is part of the module and unit cache keys.

### Differences from FreeBASIC

- Not in FreeBASIC, whose runtime error messages name only the failing line.

### See also

- [Compiler Option: -eoverflow](Compiler-Option-Eoverflow)
- [Compiler Option: -elocation](Compiler-Option-Elocation)
- [Debugging](Debugging)
- [Error Handling](Error-Handling)
