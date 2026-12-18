[Home](Home) › [All Categories](Categories) › **Sum Types**

# Sum Types

```freebasic
enum Shape
    Round( r as float64 )
    Rect( w as float64, h as float64 )
    Label( text as ustring )
    Empty
end enum

function Area( byref s as Shape ) as float64
    return match s                         ' no 'else': the variants are a closed set
        Round( r )   => 3.14159 * r * r
        Rect( w, h ) => w * h
        Label( any ) => 0
        Empty        => 0
    end match
end function

dim as Shape a = Round( 2.5 ), b = Shape.Rect( 2, 3 ), e = Empty
print Area( a ), Area( b ), a = Round, e = Empty
```

A sum type is an `enum` whose members carry fields. A value of the type is exactly one of its
**variants** at a time, holding that variant's fields and no others. `match` takes it apart and
refuses to compile until every variant is handled.

## Why They Exist

Without them a value that is "one of several shapes" is written one of two ways, and both leak:

- **a class hierarchy** with a type pattern (`c as Circle`): heap allocation for every value, a
  `virtual` destructor, and a `match` that can never be exhaustive, because anyone may add a class.
- **an enum tag beside every field**: every field of every variant is stored, constructed and
  destroyed whatever the tag says, and nothing stops `s.w` being read from a `Round`.

A sum stores the tag and the **largest** variant's fields, constructs and destroys only the live
variant, and only `match` reaches a variant's fields.

## Declaring One

```freebasic
[public | private] enum Name [( of T, ... )] [explicit]
    Variant( field as Type, ... )          ' a variant with fields
    Other                                  ' a variant without
    A, B( n as int32 )                     ' several on one line
    declare function Describe( ) as ustring   ' members, as a type declares them
end enum
```

An `enum` is a sum type when at least one member has `( fields )`. Anything else is an ordinary
`enum`, unchanged. A sum type:

- is declared at module or namespace level, never inside a procedure or a type;
- may be generic: `enum Opt( of T )`;
- may declare member procedures and define them as a type's are (`function Shape.Describe( ) ...`);
- gives its variants no values: `= 3` on a member of a sum is refused.

A field is `name as Type`: no `byval` or `byref`, no empty `( )` (write a variant without fields
without parentheses), and no two fields of one variant with the same name.

## Construction

```freebasic
dim as Shape s1 = Rect( 2, 3 )             ' unqualified: the variants are visible, as enum members are
dim as Shape s2 = Shape.Rect( 2, 3 )       ' qualified
dim as Shape s3 = Empty                    ' a variant without fields, without parentheses
dim as Shape s4                            ' the FIRST variant, with default fields
```

**Payloads are built in place**, each field copy-constructed from the value given, never
default-built and then assigned. So a field's type needs no default constructor -- except in the
first variant, which is the sum's default value and is built from nothing: there a field whose type
has no default constructor is TKO0657, with a note saying why. Put a variant without fields first.

`enum Shape explicit` makes the variants qualified-only, as it does for an ordinary enum. A variant
whose name is a keyword or a built-in (`Circle`, `Line`) is qualified-only too.

**Target typing.** The type arguments of a generic sum's constructor come from where the value is
going when its own arguments cannot give them, or give the wrong ones:

```freebasic
function Find( byval id as int64 ) as Optional( of ustring )
    if id = 7 then return Some( "ada" )    ' Some( of ustring ): "ada" alone would say string
    return None                            ' None( of ustring )( )
end function

dim as Result( of int64, ustring ) r = Ok( 5 )     ' Ok( of int64, ustring )
```

This applies, when the whole expression is the constructor call, to a `return` value, a typed
`dim`'s initialiser, the right side of an assignment (`x = None`, `r.opt = Some( 3 )`,
`a( i ) = None`, `function = None`), and an argument to a callee that is one procedure -- not
overloaded, not generic -- whose parameter is the target (`Save( path, None )`). An argument to an
overloaded callee is not: no one parameter is the target until an overload is picked, so it is
TKO0809, and the fix is to write the type arguments (`None( of int32 )( )`).
A variant written qualified is target-typed the same way: `Optional.None`, `outcome.None( )` and
`ns.Maybe.Just( 5 )` are the bare `None`, `None( )` and `Just( 5 )` of the `Optional` or `Maybe` that
is wanted. With no target, `m = Maybe.Nothing` is still the tag test.
Written through the instance, as `Maybe( of int32 ).Nothing` or `Maybe( of int32 ).Just( 5 )`, a
variant needs no target: the type arguments are on the sum, so `var m = Maybe( of int32 ).Just( 5 )`
is a `Maybe( of int32 )`.

## Taking One Apart

```freebasic
match s
    case Rect( w, h ) if w = h : print "square"; w
    case Rect( w, h )          : print w; " x "; h
    case Round( any )          : print "round"
    case Label( t )            : print t
    case Empty                 : print "empty"
end match

if s = Empty then ...                      ' a tag test, outside 'match' too
```

- `Variant( p1, p2 )` matches that variant and its fields in declaration order; each `pi` is any
  pattern, so variants nest: `Wrap( Just( x ) )`.
- At the **top level** a bare `Empty` is the variant, as `case Red` is an enum member.
- **Inside** a tuple or variant pattern a bare name binds, as it does everywhere in `match`. A
  variant without fields is written `Empty( )` there: `case ( Just( p ), Nothing( ) )`. A bare
  variant name in that position is TKO1323.
- `x = Variant` compares tags, whatever the fields hold.

### Exhaustiveness

A `match` over a sum is exhaustive when every variant is covered, with every combination of each
variant's fields covered in turn — the same rule as for tuples. A missing variant is TKO1250, which
names it; an arm the ones above it cover is warning TKO1251.

## Copying, Assigning, Moving

A sum copies, assigns and destroys its **live** variant only. Assigning another variant destroys the
old payload first. `move( s )` takes the payload bitwise and leaves `s` as its first variant with
default fields.

## Layout

```
sizeof( Shape ) = the tag, padded to the payload's alignment, plus the largest variant's fields
```

The tag is a `ubyte` (a `ushort` past 256 variants). `Shape` above is 32 bytes: 8 for the tag slot
and 24 for `Label`'s `ustring`.

## Optional And Result

`std/outcome`'s [Optional](Category-Optional) and [Result](Category-Result) are sum types:

```freebasic
public enum Optional( of T )
    None
    Some( value as T )
    ...
end enum

public enum Result( of T, E )
    Fail( reason as E )
    Ok( value as T )
    ...
end enum
```

so `match` takes them apart (`Some( x )`, `None`, `Ok( v )`, `Fail( e )`) and checks every case
is handled. Their members (`HasValue`, `Value`, `IsOk`, `Failure`, ...) are unchanged.

## Diagnostics

| Id | |
|---|---|
| TKO1320 | a malformed declaration: inside a procedure or type, a field with `byval`/`byref`, empty `( )`, a duplicate field, a value on a variant |
| TKO1321 | a pattern `Name( ... )` that names no variant of the subject's sum |
| TKO1322 | a variant pattern with the wrong number of fields |
| TKO1323 | a bare variant name inside a pattern, which would bind |
| TKO1250 | a variant not handled |
| TKO1251 | an arm that can never run (warning) |
| TKO0657 | a field of the first variant whose type has no default constructor (the first variant is the default value) |
| TKO0809 | a generic constructor whose type arguments nothing gives: no arguments, no target (an overloaded callee's argument) |

## Known Limits

- A variant without fields inside a pattern needs `( )` (TKO1323).
- Target typing does not reach an argument of an overloaded or generic callee (TKO0809).
- Under `-g` a sum carries a DWARF variant part beside its plain members. gdb prints the live variant
  by name after the tag and the union: `{__tko_tag = 2, __tko_sv = {...}, __tko_tag = 2, Rect = {w =
  3, h = 4}}`. lldb prints the tag and the union only; given the variant part alone it printed `{}`.
- The members the compiler generates (`__tko_is_*`, `__tko_pos*`, the tag and the payload union)
  are reserved names; the storage is private.

## Implementation

`src/parser/sumdecl.tiko` rewrites the declaration in the token buffer, before the parser reads it,
into a UDT: a private tag, a private union of one type per variant with fields, structors that
construct and destroy the live variant, and `__tko_is_<variant>` / `__tko_pos<k>_<variant>` members
for `match`, whose rewrite (`src/parser/match.tiko`) stays type-blind. `src/symbols/semmatch.tiko`
reads a sum back from that UDT for the exhaustiveness check; `src/symbols/sumshape.ti` says which
UDT is a sum and which type is which variant's payload. Target typing is
`src/symbols/genericinfer.tiko`. The DWARF variant part is `src/codegen/llvmdbgtype.tiko`. The
editor scan (`src/driver/scan.tiko`, contract v7) reports the sum as `TKP_KIND_SUM`, each variant as
`TKP_KIND_VARIANT` at its name, its payload's fields as children; a host built for v6 or older gets
`TYPE` and `FUNCTION` for them.

## Tests

`tests/mir/sumtype-run`, `tests/mir/sumplace-run`, `tests/modules/std-outcome-sum`,
`tests/diagnostics/sumtype-refusals`, `tests/diagnostics/sumplace-refusals`,
`tests/codegen/debug-sum-variants`, `tests/api/scan-sum`, `tests/api/scan-sem-match`.

---

[Home](Home) · [Match](Category-Match) · [Keyword Index](Keyword-Index)
