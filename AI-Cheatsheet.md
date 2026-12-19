[Home](Home) › **AI Cheatsheet**

# tiko AI Cheatsheet

**Who this is for:** an AI coding agent (or a human in a hurry) writing applications in tiko.
It packs the syntax, the standard library's entry points and the mistakes that are most
likely to cost you a build. Drop it into your project as `AGENTS.md`, `CLAUDE.md` or your
agent's equivalent, or paste it into the agent's context.

Every `freebasic` block on this page is a complete program that compiles and runs. Where a
snippet's output matters it is shown in `'' →` comments.

## The rules that cost the most builds

1. **Declare everything, with a type.** `dim as int32 n`, `dim as ustring s`, or
   `var n = 10`. An undeclared name is error `TKO0743`; type suffixes (`n%`, `s$`) are refused.
2. **Text is `ustring`.** `string` holds bytes. Use `string` only at a byte or C boundary.
3. **Join text with `&`**, which converts numbers for you: `"n = " & n`.
4. **`#import` lines come first**, before any code in the file (`TKO0362`).
5. **Anything from `std/tasks` (`spawn`, channels) needs the thread-safe runtime.** Put
   `#cmdline "-mt"` in the main file.
6. **Indexing bases differ.** String functions (`mid`, `instr`, `left`) count from **1**.
   Containers (`xs[ 0 ]`), slices (`s[0 to 2]`) and `s[ i ]` on a `ustring` count from **0**.
   Plain arrays use the bounds you declare, and **`dim a( 4 )` is `0 to 4`, five elements**.
7. **`=` is comparison and assignment**; there is no `==`. Not-equal is `<>`.
8. **Use `andalso` / `orelse`** for conditions. `and` / `or` / `not` are bitwise and
   don't short-circuit.
9. **Many short English words are keywords** and can't be variable names: `step`, `out`,
   `name`, `dir`, `data`, `read`, `open`, `close`, `input`, `line`, `width`, `color`, `len`,
   `str`, `error`, `next`, `print`. Pick another word. The examples append `_` (`out_`, `dir_`)
   to locals and parameters, but never to public API names.
10. **Lambda captures must say `byval` or `byref`**: `sub[ byref total ]( ... )`.
11. **A module's names are private unless marked `public`.**
12. **`defer` is per block.** A `defer` inside an `if` runs at `end if`. A `defer` at
    module level is refused (`TKO0814`). Put it in a procedure.
13. **Identifiers are case-insensitive.** `entry.Key` and `entry.key` are the same member.
    A procedure `F` and a variable `f` collide (`TKO0600`), and `#define X` also rewrites
    every `x`.
14. **A bare integer literal is `integer` (64-bit), not `int32`.** Generic calls that infer
    from it (`outcome.Some( 1 )`, `containers.IndexOf( xs, 3 )`) fail to match. Pass a typed
    variable or `cast( int32, 1 )`. Likewise a bare `"x"` is `string`, not `ustring`.
15. **Don't drop a `Result` or `Optional`.** A call statement that ignores one is warning
    `TKO1151` (an error in a `#strict` file). Check it, pass it up with a postfix `?`, or write
    `discard f( … )`. A `.Value( )` that no `IsOk( )` / `HasValue( )` check covers is warning
    `TKO1150`: check first, or use `.ValueOr( fallback )`.
16. **`match` must handle every value.** Only an enum or a sum type can be covered without an
    `else` arm. Numbers, strings and tuples of booleans need one (`TKO1250`).
17. **`async`, `await` and `for each await` need `#import "std/async"`** (`TKO1392`), and a
    `generator function` needs `#import "std/containers"` (`TKO1402`). Every parameter of an
    async procedure is `byval` (`TKO1399`): the task can outlive the call.

## Files, build and run

| | |
| --- | --- |
| Source files | `.tiko`; headers `.ti` (`.bas` / `.bi` are still accepted) |
| One file | `tiko app.tiko` → `app.exe` (Windows) or `./app` |
| Optimised | `tiko -O2 app.tiko` |
| Runtime checks | **on by default** without `-O`: array bounds and null pointers in your `.tiko` files, the procedure named in the message. `-fno-checks` turns them off; `-exx` keeps them in an `-O2` build. `-g` adds debug info |
| Overflow + call trace | `tiko -eoverflow -etrace app.tiko` (signed overflow is runtime error 20; a runtime error prints the calls behind it); on in `tiko build`'s `debug` profile |
| Memory errors | `tiko -g -fsanitize=address app.tiko`, or `tiko build --profile asan`: use-after-free, double free, overflow |
| Every file strict | `-fstrict`, or `strict = true` under `[lang]` in `tiko.toml`; `#strict off` keeps one file out |
| Format sources | `tiko fmt app.tiko` (in place; `--check`, `--stdout`, `--indent N`, `--tabs`) |
| Thread-safe runtime | `tiko -mt app.tiko`, or `#cmdline "-mt"` in the source |
| Name the output | `-o name` (exact, so `-o name.exe` on Windows) |
| Define a symbol | `-d NAME=value` |
| Machine-readable errors | `--diagnostics-file <path>` |
| Silence one warning | `-Wno-TKO1151` (any id) |
| Profile with gprof | `tiko -profile app.tiko` (Linux targets); the run writes `gmon.out` |
| Android | `tiko -target android-arm64 -app app.tiko` → a signed `app.apk` of an SDL3 or tkControls program (Windows toolchain; `android-x86_64` for the emulator, `-appbundle` for Play). See [Android](Android) |
| Every option | `tiko --help` |

Build needs **clang 18+** (not bundled): `C:\Program Files\LLVM\bin\clang.exe`,
`/usr/bin/clang`, Homebrew's `/opt/homebrew/opt/llvm/bin/clang`, or `TIKO_CLANG`.

**Projects.** A directory with a `tiko.toml`:

```toml
[package]
name = "app"

[dependencies]
units = { path = "../units" }     # a package of modules elsewhere on disk
toml  = { pkg = "paulsquires/toml", version = "1.0" }   # from the index: tiko add paulsquires/toml

[lang]
strict = true                     # every file of this package is a #strict file

[target.app]
main = "main.tiko"                # an executable target
# kind = "lib", sources = [...], options = ["-mt"], libs = [...], libpaths = [...]

[target.app.defines]
EDITION = "2"                     # as if -d EDITION=2

[profile.fast]
inherits = "release"
options  = ["-mt"]
```

| Command | Does |
| --- | --- |
| `tiko build [target]` | builds into `out/<profile>/` (incremental) |
| `tiko run [target] [-- args]` | builds an executable target and runs it |
| `tiko check` | reports every error and warning, writes nothing |
| `tiko clean` | removes what `tiko build` wrote |
| `tiko test [dirs]` | builds the project's tests into one program and runs it |
| `tiko doc [dirs]` | writes the modules' API pages into `out/doc/` |
| `tiko metadata` | prints the project as JSON: targets, profiles, modules |
| `tiko add owner/name[@version]` | adds a package from the index at [packages.tiko-lang.net](https://packages.tiko-lang.net/) (`--url`, `--git … --tag` for others); `tiko remove`, `tiko update` |
| `tiko search <words>` | searches the index |
| `tiko fetch`, `tiko tree`, `tiko vendor` | fill the package store from `tiko.lock`; show the locked packages; copy them into `vendor/` |
| `tiko new --lib <name>`, `tiko publish` | start a package to publish; check and publish a tagged version |
| `tiko fmt [files]` | formats sources in place |

`tiko.lock` pins every package's version and content hash, so commit it. A build server runs
`tiko build --offline --locked` after `tiko fetch`. See [Packages from the index](Category-Tiko-Packages).

Diagnostics look like `file.tiko(5,35): error TKO0698: message`, then a caret excerpt.
Fix the first error first.

## A complete program

There is no `main`: top-level statements run from top to bottom. `''` starts a comment,
`/' … '/` is a block comment, `_` at the end of a line continues it, and `:` separates
statements on one line.

```freebasic
#import "std/strings"
#import "std/containers"

type Item
    name as ustring
    price as float64
end type

function Total( byref items as containers.Array( of Item ) ) as float64
    dim as float64 sum = 0
    for each it in items
        sum += it.price
    next
    return sum
end function

dim cart as containers.Array( of Item )
dim as Item x
x.name = "tea"    : x.price = 3.5  : cart.Push( x )
x.name = "scones" : x.price = 4.25 : cart.Push( x )

for each it in cart
    print strings.Format( "{:<8} {:>6.2f}", it.name, it.price )
next
print strings.Format( "{} items, total {:.2f}", cart.Count( ), Total( cart ) )
'' → tea        3.50
'' → scones     4.25
'' → 2 items, total 7.75
```

## Types and declarations

| Type | Notes |
| --- | --- |
| `int8 int16 int32 int64 int128` | signed, size in the name |
| `uint8 uint16 uint32 uint64 uint128` | unsigned; `ubyte` = `uint8`; the 128-bit pair is C's `__int128` |
| `float32 float64` | a bare literal `1.5` is `float64` |
| `boolean` | `true` / `false` |
| `integer` / `uinteger` | pointer-sized (64-bit). A bare `1` literal is `integer`. `long` is 32-bit |
| `ustring` | text, UTF-16, grows as needed. The default text type |
| `string` | bytes (UTF-8 when converted from `ustring`) |
| `zstring ptr` | C `char*` |
| `uslice` | a view into a `ustring`, no copy |
| `T ptr`, `any ptr` | pointers; `nullptr` is the null pointer |

```freebasic
dim as int32 count                  '' starts at 0; "" for text, false for boolean
dim as float64 rate = 0.25, limit = 10
dim total as int64 = 100            '' "dim name as T" works too
var n = 10                          '' inferred: integer
var label = "x" & n                 '' inferred from the expression
const MaxItems = 100                '' compile-time constant
dim as const int32 lives = 3        '' run-time value, then read-only
dim as int32 scratch = any          '' skip zeroing; write before reading
dim as typeof( rate ) other = 1.5   '' typeof( x ) names x's type
type Score as int32                 '' a type alias
print count; rate; total; n; " "; label; MaxItems; lives; other
'' →  0 0.25 100 10 x10 100 3 1.5
```

Conversions: `cast( T, v )`, `cint`, `clng` (int32), `clngint` (int64), `cdbl`, `csng`,
`cbool`, `cubyte`. **Float to integer rounds** (`cint( 2.7 )` is 3, `cint( 2.5 )` is 2, to
even). Use `fix( x )` to truncate and `int( x )` for the floor. Narrowing an integer wraps
silently. Text: `str( n )`, `val( s )`, `valint( s )`, `hex( n )`, `bin( n )`.

Operators: `+ - * /` (`/` is always floating-point), `\` integer division, `mod`, `^` power,
`shl` / `shr`, `&` join, `+=` `-=` `*=` `&=`, `= <> < > <= >=`, `andalso orelse`,
`and or xor not` (bitwise), `iif( cond, a, b )`. A comparison prints as `-1` / `0`, so wrap it
in `cbool( … )` to print `true` / `false`.

`print a; b` puts no gap between items, but a signed number prints with a sign position, so a
positive one gets a leading space (` 5`). Unsigned results such as `asc( )` and C's `strlen`
get none. A trailing `;` stays on the line, and `print` alone ends it.

**A bare integer literal is `integer` (64-bit).** Where a generic's type is inferred from a
literal, it becomes `integer`, which won't match `int32`. Pass a typed variable or
`cast( int32, 1 )`.

## Control flow

```freebasic
dim as int32 n = 7
if n > 5 andalso n < 10 then
    print "mid"
elseif n = 0 then
    print "zero"
else
    print "other"
end if
if n mod 2 = 1 then print "odd"          '' one-line if

select case n
case 0                : print "zero"
case 1, 2, 3          : print "small"
case 4 to 9           : print "digit"
case is < 0           : print "negative"
case else             : print "big"
end select

for i as int32 = 1 to 10 step 3          '' both ends included
    if i = 4 then continue for
    print i;
next
print

dim as int32 k = 0
do while k < 3                           '' also: do until, loop while, loop until
    k += 1
    if k = 2 then exit do
loop

dim as int32 primes( 0 to 3 ) = { 2, 3, 5, 7 }
for each p in primes                     '' element type is inferred
    print p;
next
print
'' → mid
'' → odd
'' → digit
'' →  1 7 10
'' →  2 3 5 7
```

`exit for` / `exit do` / `exit sub` / `exit function` leave; `continue for` / `continue do` skip.
`for each byref x in xs` lets the loop change elements.

## Match and sum types

`match` is the checked `select case`: it can produce a value, take tuples, UDTs and sum types
apart, and refuses to compile until every value is handled. A **sum type** is an `enum` whose
members carry fields; a value holds exactly one variant.

```freebasic
enum Shape                                   '' a sum type: an enum whose members carry fields
    Round( r as float64 )
    Rect( w as float64, h as float64 )
    Empty
end enum

function Area( byref s as Shape ) as float64
    return match s                           '' no else: every variant is handled
        Round( r )   => 3.14159 * r * r
        Rect( w, h ) => w * h
        Empty        => 0
    end match
end function

dim as Shape a = Round( 1.0 ), b = Shape.Rect( 2, 3 ), e = Empty
print Area( a ); Area( b ); Area( e ); " "; cbool( e = Empty )

dim as int32 code = 404
dim as ustring label = match code            '' a value: pattern => value
    200        => "OK"
    400 to 499 => "client error"
    else       => "other"
end match
print label

dim as ustring cmd = "load notes.txt"
match cmd                                    '' a statement: case arms
    case "quit", "exit"      : print "bye"
    case starts "load " rest : print "loading "; rest
    case else                : print "unknown"
end match

match ( code >= 400, len( cmd ) > 20 )       '' tuples, with any as a wildcard
    case ( true, any )   : print "error"
    case ( false, true ) : print "long"
    case else            : print "fine"      '' a tuple of booleans still needs else
end match
'' →  3.14159 6 0 true
'' → client error
'' → loading notes.txt
'' → error
```

- Patterns: a value, `a to b`, `is < v`, `p1, p2` (top level), `any`, `( p1, p2 )`, `Point( x, y )`
  (a UDT field by field), `Variant( x )`, `c as Circle` (a `Shape ptr` that points at a `Circle`),
  and `starts "pre" rest`. A guard follows the pattern: `case Point( x, y ) if x = y`.
- At the top level a bare name compares; inside a tuple or UDT pattern it binds.
- Only `match` reaches a variant's fields. A variant is built as `Round( 1.0 )` or
  `Shape.Round( 1.0 )`, and `e = Empty` tests which variant a value holds.
- See [Match](Category-Match) and [Sum Types](Category-Sum-Types).

## Procedures

```freebasic
'' sub: no result. function: returns one.
sub Greet( byval who as ustring, byval times as int32 = 1 )   '' a default value
    for i as int32 = 1 to times
        print "hello, " & who
    next
end sub

function Square( byval x as float64 ) as float64
    return x * x
end function

'' byref changes the caller's variable; byref ... as const reads it without a copy.
sub Bump( byref n as int32 )
    n += 1
end sub

'' Several results: return a tuple, optionally with named elements.
function Divide( byval a as int32, byval b as int32 ) as ( q as int32, r as int32 )
    return ( a \ b, a mod b )
end function

'' Overloads say so.
function Describe overload ( byval n as int32 ) as ustring
    return "int " & n
end function
function Describe overload ( byval s as ustring ) as ustring
    return "text " & s
end function

Greet( "ada" )
Greet( "bob", 2 )
print Square( 1.5 )
dim as int32 c = 1
Bump( c ) : print c
var ( q, r ) = Divide( 17, 5 )
print q; r; Divide( 9, 2 ).q
print Describe( 3 ); " / "; Describe( "x" )
'' → hello, ada
'' → hello, bob
'' → hello, bob
'' →  2.25
'' →  2
'' →  3 2 4
'' → int 3 / text x
```

Write `byval` or `byref` on every parameter. When neither is written, numbers are passed by
value but `ustring`s and UDTs are passed **by reference**.

**Lambdas and closures.** A lambda that captures nothing is a plain function pointer (it
works as a C callback).

```freebasic
type IntFn as function( byval x as int32 ) as int32

sub ApplyAll( values( ) as int32, byval f as IntFn )
    for each byref v in values
        v = f( v )
    next
end sub

dim as int32 xs( 0 to 2 ) = { 1, 2, 3 }
ApplyAll( xs( ), function( byval x as int32 ) as int32
    return x * 10
end function )
print xs( 0 ); xs( 1 ); xs( 2 )

dim as int32 calls = 0, offset = 5
var tick = sub[ byref calls ]( )          '' byref: works on the caller's variable
    calls += 1
end sub
var add = function[ byval offset ]( byval x as int32 ) as int32   '' byval: a copy, taken now
    return x + offset
end function
tick( ) : tick( )
offset = 1000
print calls; add( 1 )
'' →  10 20 30
'' →  2 6
```

**Delegates and typed variadics.** A capturing lambda can't be returned or stored, and a
procedure pointer carries no state. A `delegate` type holds either one, or a method bound to its
object (`@obj.Method`), so it can be returned, stored in a field or kept in an array.

```freebasic
type IntOp as delegate function( byval x as int32 ) as int32   '' any procedure, lambda or bound method

function MakeAdder( byval n as int32 ) as IntOp
    return function[ byval n ]( byval x as int32 ) as int32    '' the closure outlives MakeAdder
        return x + n
    end function
end function

function Twice( byval x as int32 ) as int32
    return x * 2
end function

'' Typed variadics: any number of arguments, each converted, received as an array.
function Sum( nums( ) as const int32 ... ) as int64
    dim as int64 t = 0
    for each n in nums
        t += n
    next
    return t
end function

dim as IntOp ops( 0 to 1 )
ops( 0 ) = MakeAdder( 5 )
ops( 1 ) = @Twice
print ops( 0 )( 10 ); ops( 1 )( 10 ); Sum( ); Sum( 1, 2, 3 )
'' →  15 20 0 6
```

A plain `function( … ) as T` type stays a C procedure pointer: a delegate does not convert to
one. The `...` parameter is the last one, takes no default, and also accepts an array itself
(`Sum( xs( ) )`, no copy).

**Events.** `std/events` keeps a list of handlers: `Event`, `Event( of A )` and `Event( of A, B )`
take handlers of no, one and two `byref` arguments.

```freebasic
#import "std/events"

dim as events.Event( of ustring ) saved          '' Event, Event( of A ), Event( of A, B )
dim as int32 token = saved.Add( sub( byref p as ustring ) : print "saved "; p : end sub )
saved.Raise( "report.pdf" )
saved.Remove( token )
saved.Raise( "ignored.pdf" )
'' → saved report.pdf
```

## Arrays

```freebasic
dim as int32 fixed( 1 to 3 ) = { 10, 20, 30 }  '' bounds as written
dim as ustring names( 0 to 1 ) = { "a", "b" }
dim grid( 1 to 2, 1 to 3 ) as float64

dim values( any ) as int32                    '' dynamic, empty: 0 to -1
redim values( 1 to 3 )                        '' resize, zeroed
redim preserve values( 1 to 5 )               '' resize, keep contents
erase values                                  '' free

'' Pass with "name( )", on both sides. The callee sees the caller's array.
function Sum( a( ) as const int32 ) as int64
    dim as int64 t = 0
    for each v in a
        t += v
    next
    return t
end function

'' Return an array: result type ends in ( ).
function Squares( byval n as int32 ) as int32( )
    dim as int32 r( )
    redim r( 1 to n )
    for i as int32 = 1 to n
        r( i ) = i * i
    next
    return r
end function

print Sum( fixed( ) ); lbound( fixed ); ubound( fixed ); ubound( grid, 2 )
var sq = Squares( 4 )
print sq( 4 ); ubound( sq )
'' →  60 1 3 3
'' →  16 4
```

**Spans.** `a( lo to hi )` is part of a one-dimensional array where it already is: no copy.
A span counts from 0, writes go through to the array, and it passes wherever an array
parameter is wanted.

```freebasic
sub DoubleAll( b( ) as int32 )
    for i as int32 = lbound( b ) to ubound( b )
        b( i ) *= 2
    next
end sub

dim as int32 a( 1 to 6 ) = { 10, 20, 30, 40, 50, 60 }
dim as span( of int32 ) v = a( 2 to 4 )      '' elements 2 to 4, no copy
print len( v ); v( 0 )                       '' a span counts from 0
v( 1 ) = 99                                  '' writes a( 3 )
DoubleAll( a( 5 to 6 ) )                     '' a span where an array is wanted
print a( 3 ); a( 5 ); a( 6 )
'' →  3 20
'' →  99 100 120
```

Arrays slice with `( lo to hi )` and strings with `[lo to hi]`. The compiler refuses a span
in use while its array could be freed or resized, and `-exx` checks what it can't see.
`span( of T )( p, n )` views `n` elements at a `T ptr`.

For a growable list, prefer `containers.Array( of T )` (see [Containers](#containers)).

## Strings

```freebasic
#import "std/strings"

dim as ustring s = "The quick brown fox"
print left( s, 3 ); "|"; right( s, 3 ); "|"; mid( s, 5, 5 )   '' 1-based
print instr( s, "brown" ); instr( s, "zebra" )               '' 0 when not found
print ucase( s ); " "; len( s )
print trim( "  pad  " ) & "|" & space( 2 ) & string( 3, "=" )
print chr( 65 ); asc( "B" ); " "; str( 42 ); val( "2.5" ) * 2

'' std/strings
print strings.Format( "{} + {} = {:05}", 2, 3, 5 )            '' {} {0} {:>8} {:.3f} {:x}
print $"{left( s, 3 )} has {len( s ),4} chars, {len( s ):x} in hex"   '' interpolation: {expr,align:spec}
var parts = strings.Split( "a,b,,c", "," )                    '' containers.Array( of ustring )
print parts.Count( ); " "; strings.Join( parts, "|" )
print strings.Replace( "a-b-c", "-", "+" ); " "; strings.StartsWith( s, "The" )
print strings.PadLeft( "7", 3, "0" ); " "; strings.Repeat( 3, "ab" )

'' Escapes need the ! prefix. A doubled quote is a quote.
print !"tab:\there"; " say ""hi"""

'' Block strings: the closing """ line's indentation is removed from every line.
dim as ustring sql = """
    select *
      from users
    """
print sql
'' → The|fox|quick
'' →  11 0
'' → THE QUICK BROWN FOX  19
'' → pad|  ===
'' → A66 42 5
'' → 2 + 3 = 00005
'' → The has   19 chars, 13 in hex
'' →  4 a|b||c
'' → a+b+c true
'' → 007 ababab
'' → tab:	here say "hi"
'' → select *
'' →   from users
```

- `$"…{x}…"` is [string interpolation](Category-String-Interpolation), lowered to `strings.Format`:
  needs `#import "std/strings"`; no `"` inside a hole; `!$"…"` reads escapes. A brace meant as text
  (a regex's `{3}`) goes in a plain `"…"` literal.
- Build long strings with `&=` (amortised), or collect pieces and `strings.Join` them.
- `s[lo to hi]` is a zero-copy `uslice`, 0-based and inclusive. Assign it to a `ustring` to
  keep it.
- `len` counts UTF-16 units. Keep non-ASCII text in `ustring` variables, or build it with
  `wchr( codepoint )`. `len` of a bare non-ASCII literal counts UTF-8 bytes.
- Other `std/strings` functions: `EndsWith( s, x, ignoreCase )`, `Contains`, `Tally`,
  `Extract`, `Remain`, `Between`, `Remove`, `Shrink`, `MCase`, `Reverse`, `PadRight`,
  `PadCenter`, `IsNumeric`, `IsBlank`, `SplitChars`, `Find`, `SplitSlices`, `TrimSpace`.

## User-defined types and objects

```freebasic
type Account
  public:
    declare constructor( byval opening as int64 = 0 )
    declare destructor( )
    declare sub Deposit( byval amount as int64 )
    declare property Balance( ) as int64                 '' read-only property
    declare property Owner as ustring get, set           '' auto-property
  private:
    balance_ as int64
end type

constructor Account( byval opening as int64 )
    balance_ = opening
end constructor

destructor Account( )
    print "closing " & Owner
end destructor

sub Account.Deposit( byval amount as int64 )
    if amount > 0 then balance_ += amount
end sub

property Account.Balance( ) as int64
    return balance_
end property

'' Binary operators are global procedures.
operator = ( byref a as Account, byref b as Account ) as boolean
    return a.Balance = b.Balance
end operator

scope
    var acct = Account( 100 )
    acct.Owner = "ada"
    acct.Deposit( 50 )
    print acct.Balance; " "; cbool( acct = Account( 150 ) )
end scope                                 '' destructors run here, in reverse order
'' →  150 true
'' → closing
'' → closing ada
```

- Inside methods, members are reached directly or with `this.`.
- `with obj … end with` lets you write `.field`.
- Members can also be written `as T name` or `name as T`. Fields can have defaults:
  `sep as ustring = "="`.
- A type with no constructor can be built from a positional list:
  `dim as Point p = ( 1, 2 )`, or `type( 1, 2 )` as an expression.
- `enum Color … end enum`, `union … end union` and `type … extends Base` exist too.
- A `derive equal, order, hash, text` line in a type has the compiler write `=`/`<>`,
  `<` `>` `<=` `>=`, a hash for Map and Set keys, and `p.ToText( )` (`Point(x=1, y=2)`) from
  the fields. `print p` still needs `p.ToText( )`.
- `enumname( v )` is a value's constant name (`""` if none), `enumcount( E )` the number of
  constants (a compile-time constant), `enumvalue( E, i )` the i-th in declaration order.
- `derive fields` lets `visitfields( x, v )` call a visitor per field, base first, private too:
  `v.Visit( "name", x.f )`, `v.Enter( "name" )` … `v.Leave( )` around a nested `derive fields`
  type, `v.VisitList( "name", x.f )` for a `containers.Array`. One `Visit` overload per field
  type (a `byref` takes no widening); `VisitList( of U )` is the visitor's one generic and loops
  `visitvalue( "", a[ i ], this )`.
- `partial type Point … end type` may be written in several blocks (or files of one module),
  which the compiler pools into one type: the Form Designer's half and yours.
- `type ParseError mustuse` makes every dropped result of that type warning `TKO1151`, as for
  `Result`.
- **`for each` over your own type:** give it `GetIterator( )`, returning an iterator type
  with `IsValid( ) as boolean`, `Value( )` (the element, `byref` to let the loop write) and
  `sub MoveNext( )`. A fresh iterator is already on the first element. See
  [Iterators](Category-Iterators).

```freebasic
type Countdown                               '' the iterator
    n as int32
    declare function IsValid( ) as boolean
    declare function Value( ) as int32
    declare sub MoveNext( )
end type
function Countdown.IsValid( ) as boolean
    return n > 0
end function
function Countdown.Value( ) as int32
    return n
end function
sub Countdown.MoveNext( )
    n -= 1
end sub

type Launch                                  '' iterable: GetIterator( ) hands out a Countdown
    from_ as int32
    declare function GetIterator( ) as Countdown
end type
function Launch.GetIterator( ) as Countdown
    return type( from_ )
end function

dim as Launch l = ( 3 )
for each i in l
    print i;
next
print
'' →  3 2 1
```

**Generators** write an iterator as straight-line code: `yield` hands one element to the
loop, and the body carries on from there when the loop asks for the next. A call returns a
`containers.Generator( of T )`. `containers.MapIter`, `FilterIter`, `TakeIter`, `SkipIter`,
`TakeWhileIter`, `SkipWhileIter`, `ToArray`, `ReduceIter` and `CountIter` work lazily over
anything `for each` can walk.

```freebasic
#import "std/containers"

generator function Evens( byval limit as int32 ) as int32
    for i as int32 = 0 to limit step 2
        yield i                                  '' hands one value to the loop, then waits
    next
end function

generator function Words( ) as ustring
    defer print "(cleanup)"                      '' also runs when the loop leaves early
    yield "alpha" : yield "beta" : yield "gamma"
end function

for each n as int32 in Evens( 8 )
    print n;
next
print
for each w as ustring in Words( )
    print w
    if w = "beta" then exit for
next
var big = containers.FilterIter( Evens( 20 ), function( byref x as int32 ) as boolean : return x > 10 : end function )
for each sq as int32 in containers.MapIter( big, function( byref x as int32 ) as int32 : return x \ 2 : end function )
    print sq;
next
print
'' →  0 2 4 6 8
'' → alpha
'' → beta
'' → (cleanup)
'' →  6 7 8 9 10
```

**Inheritance and interfaces.**

```freebasic
type Animal extends Object                  '' extends Object: has a vtable
    declare virtual function Sound( ) as ustring
    declare abstract function Legs( ) as int32
end type
function Animal.Sound( ) as ustring
    return "..."
end function

type Dog extends Animal
    declare function Sound( ) as ustring override
    declare function Legs( ) as int32 override
end type
function Dog.Sound( ) as ustring
    return "woof"
end function
function Dog.Legs( ) as int32
    return 4
end function

interface INamed                            '' a contract: no data, no code
    function Name( ) as ustring
end interface

class Robot                                 '' class = a type that extends Object
    implements INamed
    declare function Name( ) as ustring implements INamed.Name
end class
function Robot.Name( ) as ustring
    return "R2"
end function

sub Speak( byref a as Animal )
    print a.Sound( ); a.Legs( ); " "; cbool( a is Dog )
end sub
sub Show( byval n as INamed )               '' an interface value
    print n.Name( )
end sub

dim as Dog d
dim as Robot r
Speak( d )
Show( r )
'' → woof 4 true
'' → R2
```

## Generics

```freebasic
type Stack( of T )
    declare sub Push( byval item as T )
    declare function Pop( ) as T
    declare property Count( ) as int32
private:
    as T items( any )
    as int32 used
end type

sub Stack( of T ).Push( byval item as T )
    if used > ubound( items ) then redim preserve items( used * 2 + 3 )
    items( used ) = item
    used += 1
end sub
function Stack( of T ).Pop( ) as T
    used -= 1
    return items( used )
end function
property Stack( of T ).Count( ) as int32
    return used
end property

function Larger( of T )( byval a as T, byval b as T ) as T   '' T inferred at the call
    return iif( a > b, a, b )
end function

dim s as Stack( of ustring )
s.Push( "a" ) : s.Push( "b" )
print s.Pop( ); s.Count; " "; Larger( 3, 9 ); " "; Larger( of float64 )( 2, 2.5 )
'' → b 1  9  2.5
```

A type name exists once per number of type arguments: `Box`, `Box( of T )` and
`Box( of K, V )` may all be declared, and each use takes the one whose count it writes.

## Compile-time execution and `when`

A `const`, a `shared` or `static` initialiser, an array bound or an `#assert` may call your own
procedures: the compiler runs them while it compiles, and a UDT or fixed array goes into the
executable already filled. `when` picks a branch while compiling, once per instantiation of a
generic, and only that branch is checked.

```freebasic
function Factorial( byval n as int32 ) as int64
    dim as int64 r = 1
    for i as int32 = 2 to n
        r *= i
    next
    return r
end function

type Squares
    v( 0 to 9 ) as int32
end type

function MakeSquares( ) as Squares
    dim as Squares s
    for i as int32 = 0 to 9
        s.v( i ) = i * i
    next
    return s
end function

const Fact20 = Factorial( 20 )                   '' computed while compiling
#assert Fact20 > 0                               '' the build stops if this is false
dim shared as Squares sq = MakeSquares( )        '' in the executable already filled

function Describe( of T )( byref v as T ) as ustring
    when typeof( T ) = typeof( ustring )         '' chosen per instantiation, while compiling
        return "text " & v
    elsewhen T is Integral
        return "integer of " & sizeof( T ) & " bytes"
    else
        static_fail "Describe: no case for this type"
    end when
end function

dim as ustring word = "x"                        '' a bare "x" would make T string, not ustring
dim as int16 small = 3
print Fact20; sq.v( 9 ); " "; Describe( word ); " / "; Describe( small )
'' →  2432902008176640000 81 text x / integer of 2 bytes
```

- A call that can't be computed is `TKO1386`, naming why: I/O, `str` of a float, `sin` and the
  other transcendentals, reading a variable that isn't constant, an address, a loop past
  10,000,000 steps.
- A procedure of another module needs `#ctfe` to be called this way.
- A `when` condition is a `typeof` comparison, `T is X` (a constraint such as `Integral`, an
  interface or a base type), `sizeof`, or a constant. `static_fail "text"` stops the build
  (`TKO1383`) only in the branch that is chosen.
- See [Compile-Time Execution](Category-Compile-Time-Execution) and
  [Generics](Category-Generics).

## Errors: Result and Optional

Fallible library calls return a `Result` or an `Optional`. Check before taking `.Value( )`.

```freebasic
#import "std/outcome"
#import "std/fs"

type PortResult as outcome.Result( of int32, ustring )

function ParsePort( byref text as ustring ) as PortResult
    var p = valint( text )
    if str( p ) <> text orelse p < 1 orelse p > 65535 then
        return outcome.Fail( of int32, ustring )( "bad port '" & text & "'" )
    end if
    return outcome.Ok( of int32, ustring )( p )
end function

function Find( byref needle as ustring ) as outcome.Optional( of int32 )
    if needle = "b" then return outcome.Some( cast( int32, 1 ) )   '' not a bare 1: that is integer
    return outcome.None( of int32 )( )
end function

var r = ParsePort( "80x" )
if r.IsOk( ) then print r.Value( ) else print "error: "; r.Failure( )
print ParsePort( "8080" ).ValueOr( 0 ); Find( "z" ).ValueOr( -1 ); " "; Find( "b" ).HasValue( )

'' Library errors carry a message.
var t = fs.ReadAllText( "no-such-file.txt" )
if t.IsOk( ) = false then print "read failed: "; cbool( len( t.Failure( ).Message( ) ) > 0 )
'' → error: bad port '80x'
'' →  8080-1 true
'' → read failed: true
```

**Pass a failure up with a postfix `?`.** `x?` is the value inside `x`. When `x` holds none, the
enclosing function returns at once with `x`'s failure (or `None`), running its `defer`s and
destructors on the way out.

```freebasic
#import "std/outcome"
using outcome

function ParsePort( byref text as ustring ) as Result( of int32, ustring )
    var p = valint( text )
    if str( p ) <> text orelse p < 1 orelse p > 65535 then
        return Fail( of int32, ustring )( "bad port '" & text & "'" )
    end if
    return Ok( of int32, ustring )( cast( int32, p ) )
end function

function NextPort( byref text as ustring ) as Result( of int32, ustring )
    dim as int32 p = ParsePort( text )?      '' a failure returns from NextPort here
    return Ok( of int32, ustring )( p + 1 )
end function

print NextPort( "8080" ).Value( ); " "; NextPort( "80x" ).Failure( )
discard ParsePort( "1" )                     '' dropped on purpose: no TKO1151 warning
'' →  8081 bad port '80x'
```

- `?` needs a function that returns the same kind (`Result` or `Optional`): not a `sub`, not
  module-level code (`TKO1331`). An `Optional` can't pass up through a `Result` (`TKO1332`).
  A different failure type is converted when the function's failure type has a constructor
  taking it.
- At the **start** of a statement `?` is still `print`.
- There are no exceptions. `assert( cond )` stops the program when built with `-g`, and `-exx`
  adds bounds and null checks.

**Strict files.** `#strict` on its own line makes its file refuse silent lossy conversions and
turns on the runtime checks in every build: bounds (error 6), null pointers (7), signed overflow
(20), the procedure's name in the message, and cleanup when a runtime error leaves a procedure.
It also makes `TKO1151` an error and requires `override` on every overriding method.

```freebasic
#strict
dim as int32 total = 7
dim as int32 half = total \ 2                '' not total / 2: that is a float64 (TKO1340)
dim as boolean nonzero = total <> 0          '' not total (TKO1341)
print half; " "; nonzero
'' →  3 true
```

A number into an enum needs `cast( Level, n )` (`TKO1342`). Files without `#strict` compile
as before, and the two mix in one program. `strict = true` under `[lang]` in `tiko.toml` (or
`-fstrict`) makes every file of the package strict, and `#strict off` keeps one out. See [Strict Files](Category-Strict).

## Memory and resources

Strings, arrays, containers and objects free themselves at the end of their scope. There is
no GC.

```freebasic
#import "std/memory"

type Conn
    id as int32
    declare destructor( )
end type
destructor Conn( )
    print "close"; id
end destructor

sub Work( )
    dim as int64 ptr buf = allocate( 8 * sizeof( int64 ) )
    defer deallocate( buf )               '' runs on every way out of this block
    if buf = nullptr then return
    buf[ 0 ] = 42
    print buf[ 0 ]
end sub
Work( )

dim as Conn ptr c = new Conn( 1 )         '' new / delete; new T[ n ] / delete[]
delete c

var s = memory.MakeShared( of Conn )( )   '' reference-counted owner
s->id = 2
scope
    var s2 = s
    print s.UseCount( )
end scope
s.Reset( )
'' →  42
'' → close 1
'' →  2
'' → close 2
```

`@x` takes an address, `*p` dereferences, `p->field` reaches a field, and `cptr( T ptr, p )`
casts. Test pointers against `nullptr`.

**Moves.** Returning a local, or passing a temporary `byval`, moves it: the caller gets the
buffers, nothing is copied. `move( x )` asks for it explicitly and leaves `x` empty but usable:
`names.Push( move( s ) )` hands over a string's buffer and leaves `s` as `""`. Assigning one
variable to another still copies. See [Move Semantics](Category-Move-Semantics).

## Modules and packages

A **module is a directory**, and its files start with `#module "name"`:

```freebasic
'' greet/greet.tiko
#module "greet"

public function Hello( byval who as ustring ) as ustring   '' public: importers see it
    return "Hello, " & Cap( who ) & "!"
end function

public const DEFAULT_NAME = "world"

function Cap( byval s as ustring ) as ustring              '' no keyword: this module only
    return ucase( left( s, 1 ) ) & mid( s, 2 )
end function
```

```freebasic
'' main.tiko, beside greet/
#import "./greet"                    '' a relative path: the directory greet/
#import "std/strings" as txt         '' rename the prefix in this file
#import "std/containers"
using containers                     '' drop the prefix for this module's names

dim words as Array( of ustring )
words.Push( greet.Hello( greet.DEFAULT_NAME ) )
print txt.Join( words, "" )
'' → Hello, World!
```

- Names are reached as `module.Name`. The module name is the last part of the path.
- With no keyword, a name is visible to every file of the module and refused to importers.
  `private` also keeps it inside the module, and hides it from outside completely.
- `#import "../x" public` re-exports a module to your importers.
- A dependency in `tiko.toml` (`units = { path = "../units" }`) lets you write
  `#import "units/length"`.
- `#include once "file.ti"` is textual inclusion, for headers and C bindings.
- `tiko --print-graph main.tiko` lists the modules a program imports.

## Standard library map

Import with `#import "std/<name>"` and call as `<name>.Function( )`.

| Module | Main entry points |
| --- | --- |
| `std/strings` | `Format`, `Split`, `Join`, `Replace`, `StartsWith`, `Contains`, `PadLeft`, `Repeat`, … (see [Strings](#strings)) |
| `std/containers` | `Array`, `Map`, `Set`, `OrderedMap`, `OrderedSet`, `LinkedList`, `Deque`, `PriorityQueue`, `BitSet`, `Generator`; `MapIter`, `FilterIter`, `TakeIter`, `SkipIter`, `ToArray`, `ReduceIter`, `CountIter`; `Sort`, `StableSort`, `IsSorted` (with or without a comparer), `IndexOf`, `Contains`, `BinarySearch`, `LowerBound`, `UpperBound`; `Hashable`, `HashOf` |
| `std/outcome` | `Result( of T, E )`, `Optional( of T )`, `Ok`, `Fail`, `Some`, `None` |
| `std/memory` | `SharedPtr`, `WeakPtr`, `MakeShared` |
| `std/fs` | `ReadAllText`, `WriteAllText`, `AppendAllText`, `ReadAllLines`, `ReadAllBytes`, `ReadLines`, `WriteAtomic`, `File`, `TextWriter`, `PathJoin`, `PathFileName`, `PathStem`, `PathExtension`, `PathParent`, `Exists`, `CreateDirAll`, `CreateTempDir`, `RemoveDirAll`, `WalkDir` |
| `std/os` | `Args`, `GetEnv` (Optional), `SetEnv`, `UnsetEnv`, `ExpandEnv`, `OS_NAME`, `ARCH_NAME` |
| `std/process` | running and talking to child processes |
| `std/tasks` | `Channel`, `SendChan`, `RecvChan`, `WaitGroup`, cancellation (needs `-mt`) |
| `std/async` | `Run`, `Start`, `Delay`, `Yield`, `WhenAll`, `WhenAny`, `WithTimeout`, `TaskGroup`, `Task( of T )`, `Offload` (see [Async and await](#async-and-await)) |
| `std/aio` | TCP, UDP and TLS sockets and file reads and writes for async code |
| `std/events` | `Event`, `Event( of A )`, `Event( of A, B )` |
| `std/json` | `Parse`, `ParseFile`, `JsonValue`, JSON Pointer, `EncodeText` / `DecodeText` of `derive fields` types |
| `std/cli` | `Parser`: flags, typed options, positionals, subcommands, generated `--help` |
| `std/archive` | reading `.tar.gz` and gzip files |
| `std/chrono` | `LocalDate`, `DateTime`, `Stopwatch`, durations, ISO 8601, formats |
| `std/tz`, `std/tzdata` | named time zones, and the zone database built into the program |
| `std/numeric` | math, statistics, vectors and matrices, seeded random |
| `std/money` | exact `Currency` and `Decimal`, finance functions |
| `std/config` | `LoadToml`, INI files |
| `std/codec`, `std/hash`, `std/uuids` | base64, hex and URL encoding; checksums and hashes; UUIDs |
| `std/logs` | `Logger`, sinks, levels, structured fields |
| `std/net`, `std/http`, `std/tls` | TCP and UDP, Unix domain sockets (`UnixListener`, `UnixStream`), `http.Fetch`, TLS; async `http.AsyncClient`, `FetchAsync`, `PostAsync` and a small `http.Server` |
| `std/hardware` | `GetSystem`, `GetFirmware`, `GetCpu`, `GetDisks`, `GetSmbios` |
| `std/tui` | terminal UI toolkit |
| `vendor/compression/codecs` | `CompressBytes`, `DecompressBytes` (zlib, gzip, deflate, zstd, xz, brotli, lz4, bzip2), `ZipReader`, `ZipWriter` |
| `vendor/sqlite3`, `vendor/cJSON`, `vendor/pcre2`, `vendor/mxml`, `vendor/libpq`, `vendor/mariadb`, `vendor/miniaudio`, `vendor/pl_mpeg`, `vendor/libssh2`, `vendor/libcurl`, `vendor/zint` | C libraries shipped with the toolchain, used through their C API |
| `vendor/tkControls`, `vendor/SDL3`, `vendor/raylib6` | cross-platform GUI and graphics |
| `sys/win` | the Windows API |

Each feature has a reference page in the [Feature Index](Feature-Index).

## Containers

```freebasic
#import "std/containers"

dim xs as containers.Array( of int32 ) = { 5, 3, 9 }
xs.Push( 7 ) : xs[ 0 ] = 50                   '' 0-based
print xs.Count( ); xs.Pop( ); xs[ xs.Count( ) - 1 ]
xs.Insert( 0, 1 ) : xs.Remove( 1 )            '' Remove( index )
containers.Sort( xs )
containers.SortBy( xs, function( byref a as int32, byref b as int32 ) as boolean
    return a > b                              '' true when a goes first
end function )
dim as int32 wanted = 3
print xs[ 0 ]; containers.IndexOf( xs, wanted )   '' a bare 3 would be integer, not int32

dim ages as containers.Map( of ustring, int32 )   '' hash map, unordered
ages[ "ada" ] = 36                                '' insert or replace
print ages.Add( "ada", 99 ); " "; ages.Contains( "bob" ); ages[ "ada" ]   '' Add refuses an existing key
dim as int32 age
if ages.TryGet( "ada", age ) then print age        '' read without inserting
for each e in ages
    print e.Key; e.Value
next

dim om as containers.OrderedMap( of ustring, int32 ) = { { "b", 2 }, { "a", 1 } }
for each (k, v) in om.Pairs( )                    '' sorted by key
    print k; v;
next
print

dim seen as containers.Set( of ustring ) = { "x", "y", "x" }
print seen.Count( ); " "; seen.Contains( "y" )
'' →  4 7 9
'' →  9 1
'' → false false 36
'' →  36
'' → ada 36
'' → a 1b 2
'' →  2 true
```

`with xs.Emplace( ) … end with` appends a default element and fills it in place; the reference
is valid until the array next grows. `Push( move( x ) )` adds without a copy.

`Map` and `Set` iterate in no particular order. Use `OrderedMap` / `OrderedSet`, or sort
`m.Keys( )` / `s.Items( )`. A `Map` key type of your own needs a `derive equal, hash` line, or must extend
`containers.Hashable`, override `HashOf( ) as ulongint`, and define `operator =`.

## Concurrency

```freebasic
#cmdline "-mt"
#import "std/tasks"

sub Squares( byval out_ as tasks.SendChan( of int32 ), byval n as int32 )
    for i as int32 = 1 to n
        out_.Send( i * i )
    next
    out_.Close( )
end sub

var results = tasks.Channel( of int32 )( 8 )   '' capacity 8
spawn Squares( results, 5 )                    '' arguments are copied at the spawn
dim as int32 total = 0
for each v in results                          '' ends when the sender closes
    total += v
next
print total

var quick = tasks.Channel( of ustring )( 1 )
dim as ustring msg
select channel
    case receive msg from quick : print msg
    case timeout 50             : print "timed out"
end select
'' →  55
'' → timed out
```

- A channel has `Send`, `Receive( byref v ) as boolean` (false once it is closed and empty),
  `TrySend`, `ReceiveFor( v, ms )`, `Close`, `Count` and `Capacity`.
- `tasks.WaitGroup` has `Add( )`, `Done( )` and `Wait( )`. Pass it as a `ptr` to spawned
  procedures.
- `spawn` takes a `sub` call. A goroutine reports its results through a channel.
- Low-level primitives (`threadcreate`, `mutexcreate`, `condcreate`) and atomics exist too.

## Async and await

An `async function` (or `async sub`) can stop at an `await` and carry on later, on the same
thread, while other tasks run. It is for waiting: timers, sockets, files, UI events. For
parallel CPU work use goroutines (above).

```freebasic
#import "std/async"

async function Fetch( byval id as int32, byval ms as int32 ) as ustring
    await async.Delay( ms )                      '' suspends: other tasks run meanwhile
    return "item " & id
end function

async generator function Ticks( byval n as int32 ) as int32
    for i as int32 = 1 to n
        await async.Delay( 5 )
        yield i
    next
end function

async function Main( ) as int32
    var ( a, b ) = await async.WhenAll( Fetch( 1, 30 ), Fetch( 2, 10 ) )   '' both run at once
    print a; " / "; b
    var ( i, v ) = await async.WhenAny( Fetch( 3, 40 ), Fetch( 4, 5 ) )    '' index from 0
    print i; " "; v
    var late = await async.WithTimeout( 20, Fetch( 5, 500 ) )              '' an Optional
    print late.HasValue( )
    for each await t in Ticks( 3 )               '' an async stream
        print t;
    next
    print
    return 7
end function

print async.Run( Main( ) )                       '' runs the loop until Main is done
'' → item 1 / item 2
'' →  1 item 4
'' → false
'' →  1 2 3
'' →  7
```

- A call runs nothing: it returns a cold `async.Task( of T )` (`async.Task` for an `async sub`).
  `await` runs it; `async.Start( t )` schedules it to run on its own.
- `async.Run( t )` (`async.RunSub` for a sub) runs the event loop until `t` is done. No `-mt`
  needed for the loop itself.
- **Cancelling destroys a task where it is suspended**: `t.Cancel( )`, `WithTimeout` and a
  `TaskGroup` going out of scope run its destructors and `defer`s. There are no exceptions.
- `await` can't go in a `defer` (`TKO1395`). `on error` is refused in an async body: use `Result`
  and `?` (`dim as int32 v = await Parse( s )?`).
- An async lambda copies its captures; a `byref` capture is refused (`TKO1400`).
- Channels have `ReceiveAsync` / `SendAsync`, and `for each await` walks a channel too.
- `http.Server` answers HTTP/1.1 from an async handler, and `http.AsyncClient` fetches. See
  [Async and Await](Category-Async-Await) and [HTTP](Category-Http).

## Files, environment, processes

```freebasic
#import "std/fs"
#import "std/os"
#import "std/containers"

dim as ustring dir_ = fs.CreateTempDir( "demo" ).Value( )
dim as ustring p = fs.PathJoin( dir_, "notes.txt" )
discard fs.WriteAllText( p, "one" & chr( 10 ) & "two" & chr( 10 ) )   '' a Result: discard says "on purpose"
discard fs.AppendAllText( p, "three" & chr( 10 ) )

dim lines as containers.Array( of ustring )
print fs.ReadAllLines( p, lines ).Value( ); " lines"
for each ln in fs.ReadLines( p )                 '' streaming; each item is a Result
    print ln.ValueOr( "" );
next
print
print fs.PathFileName( p ); " "; fs.PathExtension( p ); " "; fs.Exists( p )
discard fs.RemoveDirAll( dir_ )

print os.GetEnv( "SURELY_UNSET_VAR" ).ValueOr( "default" )
print cbool( os.Args( ).Count( ) >= 1 ); " "; cbool( len( command( 0 ) ) > 0 )   '' argv[0] is the program
'' →  3 lines
'' → onetwothree
'' → notes.txt .txt true
'' → default
'' → true true
```

- `command( n )` is argument n (`""` past the end).
- `environ( "NAME" )` reads a variable, and `setenviron "NAME=value"` sets one.
- `end n` exits with status n.
- `exec( program, args )` returns the child's exit code, and `shell( cmdline )` runs through
  the system shell.
- `open pipe cmd for input as #f` reads a command's output.

## JSON and command lines

```freebasic
#import "std/json"
#import "std/cli"
#import "std/containers"

type Server
    derive fields
    as ustring Host = "localhost"
    as int32 Port = 8080
end type

dim r as json.JsonResult = json.Parse( "{""name"": ""tiko"", ""tags"": [""fast"", ""small""]}" )
if r.IsOk( ) then
    dim as json.JsonValue doc = r.Value( )
    print doc.Member( "name" ).StringOr( "?" ); doc.Member( "tags" ).Count( ); " "; doc.AtPointer( "/tags/1" ).ValueOr( json.JsonValue( ) ).StringOr( "" )
end if

dim as Server s                                  '' derive fields: to JSON and back, no mapping code
print json.EncodeText( s ).ValueOr( "" )
if json.DecodeText( "{""Port"": 443}", s ).IsOk( ) then print s.Host; ":"; s.Port

dim p as cli.Parser = cli.Parser( "pack", "Pack files." )
p.AddFlag( "verbose", "v", "Print each file" ).AsCount( )
p.AddOption( "level", "l", "N", "Compression level" ).AsInt( 6 ).Range( 0, 9 )
p.AddPositional( "files", "Files to pack" ).Many( )
dim as containers.Array( of ustring ) argv = { "-vv", "-l3", "a.txt", "b.txt" }
var a = p.ParseArgs( argv )                      '' p.ParseOrExit( ) reads the real command line
if a.IsOk( ) then print a.Value( ).GetInt( "level" ); a.Value( ).GetCount( "verbose" ); a.Value( ).GetList( "files" ).Count( )
'' → tiko 2 small
'' → {"Host":"localhost","Port":8080}
'' → localhost: 443
'' →  3 2 2
```

- `json.Parse` is strict: comments and trailing commas are errors unless a `ParseOptions` allows
  them. Read with `Member( key )`, `[ i ]`, `StringOr`, `IntOr`, `AtPointer( "/a/0" )`; write with
  `SetKey` and `ToJson( )`.
- `p.ParseOrExit( )` handles `--help`, `--version` and mistakes (message, usage, exit code 2)
  for the program's own arguments. See [JSON](Category-JSON) and [CLI](Category-CLI).

## Calling C

```freebasic
#cinclude once "stdlib.h"            '' reads the real C header: no binding to write

function ByValue cdecl( byval a as const any ptr, byval b as const any ptr ) as int32
    return *cptr( const int32 ptr, a ) - *cptr( const int32 ptr, b )
end function

dim nums( 0 to 4 ) as int32 = { 5, 3, 9, 1, 7 }
qsort( @nums( 0 ), 5, sizeof( int32 ), @ByValue )
for each n in nums
    print n;
next
print

'' Or declare a function by hand.
extern "C"
    declare function strlen( byval s as const zstring ptr ) as uinteger
end extern
dim as string bytes = "hello"
print strlen( strptr( bytes ) )
'' →  1 3 5 7 9
'' → 5
```

- A C field named like a tiko keyword gets a `_` suffix (`rem` becomes `rem_`).
- A `ustring` passed to a `zstring ptr` goes as UTF-8.
- Copy C-owned text out with `dim as ustring s = *zptr`.
- Memory that C allocated, C frees.
- `#foreignlib` links a library kept in your source tree.
- [tiko c2t](C2t-Tutorial) turns a C header into a readable `.ti`.

## Preprocessor and platforms

```freebasic
#if defined( TIKO_OS_WINDOWS )
    const PLATFORM = "windows"
#elseif defined( TIKO_OS_LINUX )
    const PLATFORM = "linux"
#elseif defined( TIKO_OS_MACOS )
    const PLATFORM = "macos"
#endif

#ifndef EDITION
    #define EDITION 1                '' override with -d EDITION=2
#endif

print cbool( len( PLATFORM ) > 0 ); EDITION; " "; cbool( __LINE__ > 0 )
#ifdef __TIKO_COMPILER__
    print "tiko"
#endif
'' → true 1 true
'' → tiko
```

- `#cmdline "-mt -d X=1"` puts compiler options in the source.
- `#embed Notes "notes.txt"` puts a file's bytes in the program as a read-only `ubyte`
  array, `0 to size - 1`, with a NUL after the last byte, so text reads as
  `*cast( zstring ptr, @Notes( 0 ) )`. The path is searched like an `#include`; module level
  only; `public #embed` exports it.
- `TIKO_OS_ANDROID` is defined for the two Android targets.
- `#error "msg"`, `#assert`, `TIKO_ARCH_X86_64`, `TIKO_ARCH_ARM64`, `__FB_64BIT__`, `__FB_DEBUG__`
  and `__FB_MT__` are available too.
- Test the platform with tiko's names, `TIKO_OS_WINDOWS`, `TIKO_OS_LINUX` and `TIKO_OS_MACOS` —
  not the older `__FB_WIN32__`, `__FB_LINUX__`, `__FB_DARWIN__`, which exist only for existing
  headers. "Any Unix" is `defined( TIKO_OS_LINUX ) orelse defined( TIKO_OS_MACOS )`.
- Write code that builds on every platform. A branch for a platform you didn't build for
  is never compiled, so it can hide errors.

## Testing

A test is a `test "name" ... end test` block in a file named `*_test.tiko`.
Beside a module, starting `#module "<that module>"`, it reaches the module's private names;
anywhere else it is a program of its own that uses the module through `#import`. Either way it
does `#import "std/testing"` and checks with `testing.ExpectEq( got, want )`, `testing.Expect`,
`testing.ExpectNear` or `testing.Require` (which stops the test), and each failure names its file
and line. `tiko test` builds and runs them all; a normal build drops test blocks. A test in a
program's main file is never run: put the code under test in a module.
See [tiko test](Category-Tiko-Test).

With tiko 0.1.6 and earlier, use fbcunit:

```freebasic
#include once "fbcunit.bi"

function Clamp( byval v as int32, byval lo as int32, byval hi as int32 ) as int32
    if v < lo then return lo
    if v > hi then return hi
    return v
end function

SUITE( clamping )
    TEST( inside )
        CU_ASSERT_EQUAL( Clamp( 5, 0, 10 ), 5 )
    END_TEST
    TEST( edges )
        CU_ASSERT_EQUAL( Clamp( -3, 0, 10 ), 0 )
        CU_ASSERT_TRUE( Clamp( 99, 0, 10 ) = 10 )
    END_TEST
END_SUITE

end iif( fbcu.run_tests( ), 0, 1 )   '' exit 0 only if every test passed
```

Also available: `CU_ASSERT`, `CU_ASSERT_FALSE`, `CU_ASSERT_NOT_EQUAL` and
`CU_ASSERT_DOUBLE_EQUAL( a, b, tolerance )`. Build with `-g` for source-level debugging
(lldb, gdb, or tkEdit's debugger).

## Older forms to avoid

tiko accepts older BASIC code, but new code should use the modern forms:

| Avoid | Write |
| --- | --- |
| `string` for text | `ustring` |
| `long`, `integer` for counts | `int32`, `int64` |
| `while … wend` | `do while … loop` |
| `+` to join strings | `&` |
| `goto` / `gosub` / `on error` | structured flow, `Result` with `?`, `defer` |
| `select case` that must cover an enum | `match` (checked for every value) |
| an enum tag beside a field for each case | a sum type (`enum` with fields) |
| `n%`, `s$` suffixes, undeclared variables | `dim as int32 n`, `dim as ustring s` |
| a thread per job that mostly waits | `async` / `await` |
| `vendor/cJSON` for JSON | `std/json` |
| `events.Event0`, `Event1`, `Event2` | `events.Event`, `Event( of A )`, `Event( of A, B )` |
| `#lang "qb"` / `"fblite"` | not supported; the `fb` dialect is the only one |

See [Compatibility](Compatibility) for the full list.

## Where to look next

- [tiko by Example](https://tiko-lang.net/by-example/): a short runnable program for every
  feature, with its output. It is the best source of idiomatic code to copy.
- [The tiko Programming Language](https://tiko-lang.net/book/): the book.
- [Feature Index](Feature-Index): one reference page per language feature and library
  module.
- [Packages and Modules Tutorial](Packages-and-Modules-Tutorial),
  [Interfaces Tutorial](Interfaces-Tutorial),
  [Goroutines Tutorial](Modern-Goroutines-Tutorial),
  [Async and Await Tutorial](Modern-Async-Await-Tutorial).
- [Compiler Error Messages](Compiler-Error-Messages): the `TKOnnnn` diagnostics.
