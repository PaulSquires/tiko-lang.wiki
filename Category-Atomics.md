[Home](Home) › [All Categories](Categories) › **Atomics**

# Atomics

```freebasic
#cmdline "-mt"
#include once "fbatomic.bi"
using FB

dim shared as Atomic( of int64 ) hits
dim shared as Atomic( of int32 ) peak
dim shared as int32 payload
dim shared as Atomic( of boolean ) ready

sub Worker( byval p as any ptr )
    for i as int32 = 1 to 1000
        hits.FetchAdd( 1, MemoryOrder.Relaxed )       ' a counter: indivisible, no ordering
        peak.FetchMax( i, MemoryOrder.Relaxed )
    next
end sub

sub Producer( byval p as any ptr )
    payload = 42                                      ' a plain write ...
    ready.Store( true, MemoryOrder.Release )          ' ... published by the Release store
end sub

dim as any ptr t( 0 to 3 )
for i as int32 = 0 to 3
    t( i ) = threadcreate( @Worker )
next
dim as any ptr pr = threadcreate( @Producer )
while ready.Load( MemoryOrder.Acquire ) = false       ' sees what preceded the Release
    sleep 1
wend
print "payload:"; payload                             ' payload: 42
for i as int32 = 0 to 3
    threadwait( t( i ) )
next
threadwait( pr )

dim as Atomic( of int32 ) v = 21
dim as int32 seen = v.Load( )
while v.CompareExchangeWeak( seen, seen * 2 ) = false  ' a compare-and-swap loop
wend
print hits.Load( ), peak.Load( ), v.Load( )            ' 4000  1000  42
```

`fbatomic.bi` declares `FB.Atomic( of T )`, one value that threads read and change in indivisible steps with no lock, and `FB.MemoryOrder`, which says how each step orders the plain reads and writes around it. Every method compiles to one processor atomic instruction (`lock xadd`, `lock cmpxchg` on x86-64; LSE or LL/SC on arm64): there is no runtime call and no lock.

## Why It Exists

A counter shared by threads, a flag that publishes data, a reference count, a lock-free slot: each needs one read-modify-write that no other thread can split, and a rule for what the other threads see. A mutex gives both, at the cost of a system object and possible blocking. An atomic gives exactly one variable's worth, and the memory order makes the visibility rule part of the call instead of an accident of the processor (x86-64 orders much more than arm64 does, so code that only ever ran on x86-64 can hide a missing order).

## Atomic( of T )

`T` is an integer of 1, 2, 4 or 8 bytes, a `boolean` or a pointer. Anything else -- a float, a UDT, `int128` -- is TKO1380 at the first member that uses it.

| Member | Does | Returns |
|---|---|---|
| `constructor( )` / `constructor( initial )` | zero, or `initial` | |
| `Load( [order] )` | reads | the value |
| `Store( v [, order] )` | writes `v` | nothing |
| `Exchange( v [, order] )` | writes `v` | the value **before** |
| `FetchAdd`, `FetchSub`, `FetchAnd`, `FetchOr`, `FetchXor`( v [, order] ) | combines `v` into the value | the value **before** |
| `FetchMax`, `FetchMin`( v [, order] ) | keeps the larger / smaller | the value **before** |
| `CompareExchange( expected, desired [, success [, failure]] )` | stores `desired` if the value is `expected` | `true` if it stored; otherwise `false`, and `expected` now holds the value found |
| `CompareExchangeWeak( ... )` | the same, but may fail even when the value is `expected` | as above |

- **Every `Fetch*` returns the value before**, as C11 does. (Win32's `InterlockedIncrement` returns the value after.)
- `FetchMax` and `FetchMin` compare as `T` does: signed for a signed integer, unsigned for an unsigned one, a `boolean` or a pointer.
- `CompareExchangeWeak` belongs in a retry loop: on arm64 it saves a loop inside the loop you write anyway. Use `CompareExchange` when one attempt decides something.
- **An atomic cannot be copied** (TKO0746 on `b = a`; the copy constructor is private too). A copy is another location, and two threads holding one each share nothing. Pass one `byref` or by pointer.

## MemoryOrder

Every member takes an optional last `FB.MemoryOrder`; the default is `SeqCst`.

| Order | Means | Typical use |
|---|---|---|
| `Relaxed` | indivisible, ordered with nothing else | a statistics counter read after `threadwait` |
| `Acquire` | a load: what follows stays after it, and sees what preceded the `Release` it read | reading a published flag |
| `Release` | a store: what precedes it is visible to the `Acquire` that reads it | publishing data |
| `AcqRel` | both, for a read-modify-write | a reference count's decrement |
| `SeqCst` | `AcqRel`, plus one total order of all `SeqCst` operations | the safe default |

There is no `Consume`: every compiler treats it as `Acquire`. An order an operation cannot have is clamped as clang clamps it: a `Load` never releases (`Release` becomes `Relaxed`, `AcqRel` becomes `Acquire`), a `Store` never acquires, and neither does a compare-exchange's failure order. The order may be a variable; it is then a switch over the five, which `-O2` folds once the call is inlined.

## Fences

| Procedure | Does |
|---|---|
| `AtomicFence( [order] )` | orders the plain loads and stores around it, with no variable of its own: `Release` before a relaxed store publishes, `Acquire` after a relaxed load consumes. `AtomicFence( Relaxed )` is no fence. |
| `AtomicSignalFence( [order] )` | the same between a thread and a signal handler on that thread: it stops the compiler reordering and emits no instruction |

## The Three Older Calls

`AtomicFetchAddLong( p, v )`, `AtomicCasLong( p, expected, desired )` and `AtomicLoadLong( p )` remain for code that uses them. They are tiko-rt procedures over a `long ptr`: 32-bit, sequentially consistent, a call each. `AtomicCasLong` returns the value held before, so success is `result = expected`. New code uses `Atomic( of int32 )`.

## Predefine

A compiler with the atomic builtins defines `__TIKO_ATOMICS__`; `fbatomic.bi` declares `MemoryOrder`, `Atomic` and the fences only under it. The `__tko_atomic_*` builtins the members call are the compiler's, not an API: use the type.

## Differences from FreeBASIC

fbc has no atomics header; `fbatomic.bi` is tiko's. A program that does not include it is unaffected.

## Known Limits

- No float atomics: no target has a float read-modify-write, and a compare-and-swap loop under that name would hide its cost.
- No UDT or 16-byte atomics.
- The tests on x86-64 cannot catch a missing order, because x86-64 orders stores and loads strongly; the IR tests check the exact ordering emitted for each call instead.

## See Also

- [Threading Support Functions](Category-Threading-Support-Functions) -- threads, mutexes, condition variables
- [Goroutines and Channels](Category-Goroutines-and-Channels) -- passing values instead of sharing them
- [Smart Pointers](Category-Smart-Pointers) -- `SharedPtr`, whose count is atomic

---

[Home](Home) · [Keyword Index](Keyword-Index)
