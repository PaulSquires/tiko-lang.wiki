[Home](Home) › **Compiler Option: -fcleanup-on-error**

# Compiler Option: -fcleanup-on-error

> **In tiko:** a runtime error runs the destructors and `defer`s of the procedures it leaves before its [`On Error`](On-Error) handler takes it, or before the program aborts.

## Syntax

`-fcleanup-on-error`

## Description

In FreeBASIC a runtime error leaves every procedure between the error and its handler without running anything: an object's destructor and a [`defer`](Category-Defer) run on every other way out, but not this one. A file stays unflushed, a lock stays taken, a COM reference leaks. That is tiko's default too, for a plain compile and for `tiko build`'s `release` profile; its `debug` and `asan` profiles give this option, and `cleanup = false` in a `[profile.<name>]` table takes it away (see [tiko build](Category-Tiko-Build#profiles)).

With `-fcleanup-on-error`, they run, newest first, before the handler:

```freebasic
#cmdline "-fcleanup-on-error"
type Guard
    as ustring nm
    declare destructor( )
end type
destructor Guard( )
    print "~Guard "; this.nm
end destructor

sub Work( )
    dim as Guard g : g.nm = "work"
    defer print "defer ran"
    error 5
end sub

on error goto handler
Work( )
end
handler:
print "handler"
```

```
defer ran
~Guard work
handler
```

Without a handler, the same cleanups run and the program then aborts with the message and exit code it would have had. Only the cleanups that are live run: an object whose constructor has not finished, or that was already destroyed, is not touched.

**How it works.** A procedure compiled with the option that has something to clean up keeps a record on its stack, linked to its caller's, and numbers the cleanups that are live at each statement. Before the runtime jumps to the handler or aborts, it enters each record's procedure in turn, which runs its live cleanups and hands on to the next. Nothing is read from unwinding tables. A procedure with no destructible local and no `defer` pays nothing; one that has some pays about 5 ns per call on x86-64 (a `setjmp` and two runtime calls), measured with `bench/cleanup.tiko`. Each goroutine's chain is its own.

## Remarks

- A [strict file](Category-Strict)'s procedures behave as if compiled with this option, whatever the command line says.
- The choice is per procedure: a procedure compiled without the option (a library, FreeBASIC code) is passed over as before, and the ones compiled with it around it still clean up.
- An error raised by a cleanup while they run ends the program at once, with that error, as C++'s `terminate` does.
- A hardware fault the runtime turns into an error (a null pointer read without [`-exx`](Compiler-Option-Exx), a division by zero) runs no cleanup: memory may be corrupt.
- `On Error`'s handler, `Err` and `Erl` are otherwise unchanged, and `Resume` is still not supported.
- A local modified by a statement that then raises is seen by a `defer` with its new value, at every optimisation level.
- An object built by the statement that raises is not destroyed: it joins the live cleanups at the next statement, so it leaks rather than being destroyed twice.
- Part of the module and unit cache keys.

### Differences from FreeBASIC

- Not in FreeBASIC, whose error path runs no destructor and no `defer`; the default is unchanged.

### See also

- [Error Propagation](Category-Error-Propagation)
- [Strict Files](Category-Strict)
- [Error Handling](Error-Handling)
- [Compiler Option: -etrace](Compiler-Option-Etrace)
- [Defer](Category-Defer)
