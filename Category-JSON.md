[Home](Home) › [All Categories](Categories) › **JSON**

# JSON

The `std/json` module reads and writes JSON (RFC 8259) in pure tiko: nothing to ship beside the program. Text becomes a tree of `JsonValue`s you can query, change and write back, and a type with a `derive fields` line goes to JSON and back with no mapping code, the way [Config](Category-Config) does it for TOML. The C library `vendor/cJSON` is still there for code that wants it (see [Vendor Packages](Vendor-Packages)).

```freebasic
#import "std/json"

dim r as json.JsonResult = json.Parse( "{""name"": ""tiko"", ""tags"": [""fast"", ""small""], ""stars"": 1200}" )
if r.IsOk( ) = false then
    print r.Failure( ).Message( )
    end 1
end if
dim as json.JsonValue doc = r.Value( )
print doc.Member( "name" ).StringOr( "?" )
print doc.Member( "tags" ).Count( ); " tags, the first "; doc.Member( "tags" )[0].StringOr( "" )
print doc.Member( "stars" ).IntOr( 0 )
print doc.AtPointer( "/tags/1" ).ValueOr( json.JsonValue( ) ).StringOr( "none" )

doc.SetKey( "stars", json.JsonValue.FromInt( 1201 ) )
dim as json.WriteOptions o
o.Indent = 2
print doc.ToJson( o )

dim bad as json.JsonResult = json.Parse( "[1, 2,]" )
if bad.IsOk( ) = false then print bad.Failure( ).Message( )
```

```text
tiko
 2 tags, the first fast
 1200
small
{
  "name": "tiko",
  "tags": [
    "fast",
    "small"
  ],
  "stars": 1201
}
line 1, column 7: syntax error: expected a value
```

## Reading

| Call | Reads |
|---|---|
| `Parse( text [, opts] )` | a `ustring`; a leading byte-order mark is skipped |
| `ParseBytes( bytes [, opts] )` | a `containers.Array( of ubyte )` of UTF-8, BOM skipped |
| `ParseFile( path [, opts] )` | a UTF-8 file; a file that cannot be read is `JSON_IO` |

Each returns a `JsonResult`: the value, or a `JsonError`. The top level may be any value, not only an object or an array.

**Strict by default.** Leading zeros (`01`), `+1`, `.5`, `1.`, hex, single quotes, comments, trailing commas, raw control characters inside strings, `NaN` and `Infinity` are all errors, and so is a second member of one name in an object. `ParseOptions` relaxes what you ask it to:

| `ParseOptions` field | Default | Does |
|---|---|---|
| `AllowComments` | `false` | `//` to the end of the line, and `/* … */` |
| `AllowTrailingCommas` | `false` | `[1, 2,]` and `{"a": 1,}` |
| `ReplaceInvalidUtf8` | `false` | bad UTF-8 and unpaired surrogates become U+FFFD instead of an error |
| `Duplicates` | `JSON_DUP_ERROR` | `JSON_DUP_LAST_WINS` keeps the last value (in the first one's place), `JSON_DUP_FIRST_WINS` the first |
| `MaxDepth` | `512` | arrays and objects inside one another; deeper is `JSON_TOO_DEEP` |

`MaxDepth` is what keeps a reader of JSON it did not write safe: a long run of `[` is an error, never a stack overflow.

```freebasic
dim as json.ParseOptions loose
loose.AllowComments = true
loose.AllowTrailingCommas = true
dim r as json.JsonResult = json.Parse( "[1, 2, /* three */ 3,]", loose )
```

## The Value

A `JsonValue` is one of:

| `Kind( )` | Read with | Holds |
|---|---|---|
| `JSON_NULL` | `IsNull( )` | nothing; a default-constructed `JsonValue` is null |
| `JSON_BOOL` | `AsBool( )`, `BoolOr( d )` | `boolean` |
| `JSON_INT` | `AsInt( )`, `IntOr( d )` | `int64` |
| `JSON_FLOAT` | `AsFloat( )`, `FloatOr( d )` | `float64` |
| `JSON_STRING` | `AsString( )`, `StringOr( d )` | `ustring` |
| `JSON_ARRAY` | `Count( )`, `[ i ]`, `Item( i )` | values, any mix of kinds |
| `JSON_OBJECT` | `Member`, `Get`, `Find`, `KeyAt` | members, **in the order they were written** |

Every `As…` returns an `Optional`, empty when the value is another kind; each `…Or( d )` gives `d` instead.

**Numbers.** An integer literal that fits in `int64` is `JSON_INT`; one with `.`, `e` or `E` is `JSON_FLOAT`. `AsFloat` reads either kind, and `AsInt` reads a float that holds a whole `int64` exactly (`3.0`, not `3.5`). An integer **outside** `int64` is a `JSON_FLOAT` that keeps its digits: `AsUInt( )` reads `18446744073709551615` exactly, and it is written back exactly as it was read. A float too big for `float64` (`1e400`) is `JSON_NUMBER_RANGE`. `1` and `1.0` are different values to `Equals`.

### Looking Things Up

| Call | Does |
|---|---|
| `Member( key )` | the member by reference, **added as null** when absent; runtime error 1 on anything but an object |
| `Get( key )` | `Optional( of JsonValue )`, a copy of the member |
| `Find( key )` | a `JsonValue ptr` into the tree, or `0`; no copy |
| `Has( key )` | whether the object has the member |
| `AtPointer( "/a/b/0" )`, `FindPointer` | an RFC 6901 JSON Pointer: `~1` is `/`, `~0` is `~`, `""` is the value itself |
| `Path( "a.b.0" )` | keys separated by dots, a number indexing an array, as `TomlValue.Path` |
| `Count( )`, `[ i ]`, `Item( i )`, `KeyAt( i )` | walk an array or an object by position (0-based); out of range is runtime error 6 |
| `Keys( )` | an object's keys, in order |

An object with more than eight members builds a key index on its first lookup, so `Find` stays fast on a large object.

### Building And Changing

`FromBool`, `FromInt`, `FromUInt`, `FromFloat`, `FromString`, `NewArray` and `NewObject` make values. `SetKey( key, v )` adds or replaces a member, `Push( v )` appends to an array, `RemoveKey( key )` and `RemoveAt( i )` delete, `Clear( )` empties. `SetKey` and `Push` answer `false` when the value is the wrong kind for them.

`Member( key )` returns a reference, so assigning through it needs parentheses, as for any byref result in FreeBASIC: `( doc.Member( "stars" ) ) = json.JsonValue.FromInt( 1201 )`. `SetKey` says the same thing without them.

A `JsonValue` is a plain value: copying an object copies the whole tree. `Equals` compares two trees, object members in any order.

## Writing

`v.ToJson( [opts] )` gives the text; `WriteFile( v, path [, opts] )` writes it and a line break as UTF-8, through `fs.WriteAtomic`, so the old file stays whole until the new one is complete.

| `WriteOptions` field | Default | Does |
|---|---|---|
| `Indent` | `0` | `0` is compact, with no whitespace at all; `N` puts each element on its own line, `N` spaces per level |
| `SortKeys` | `false` | members by key instead of in insertion order |
| `EscapeNonAscii` | `false` | every character past U+007F as a `\u` escape (a surrogate pair past U+FFFF) |
| `EscapeHtml` | `false` | `<`, `>` and `&` as `\u` escapes too, for JSON inside HTML |

Floats are written as the shortest text that reads back as the same `float64`, with `.0` added when it would otherwise read as an integer, so a value survives `Parse( v.ToJson( ) )` with its kind. `NaN` and the infinities have no JSON spelling: `ToJson` of one is runtime error 1. `json.Quote( s )` gives the JSON string literal of `s` on its own, for code that writes JSON by hand.

## A Type Of Your Own

A type with a `derive fields` line (see [VisitFields](Visitfields)) maps to a JSON object.

| Call | Returns |
|---|---|
| `Encode( x [, naming] )` | `JsonResult`: the fields as an object |
| `EncodeText( x [, indent [, naming]] )` | `JsonResultText`: the same, as text |
| `Decode( v, x [, naming [, strict]] )` | `JsonResultBool`: the object `v` read into `x` |
| `DecodeText( text, x [, naming [, strict]] )` | `JsonResultBool`: `Parse`, then `Decode`; a parse error comes back as it is |

```freebasic
#import "std/json"
#import "std/containers"

type Server
    derive fields
    as ustring Host = "localhost"
    as int32 Port = 8080
end type

type AppConfig
    derive fields
    as ustring AppName
    as Server Main
    as containers.Array( of int32 ) RetryDelays
end type

dim as AppConfig c
c.AppName = "demo"
c.RetryDelays.Push( 1 ) : c.RetryDelays.Push( 5 )

'' Out: the fields as JSON text, the keys in camelCase.
dim as json.JsonResultText t = json.EncodeText( c, 0, json.JSON_NAMES_CAMEL )
if t.IsOk( ) then print t.Value( )

'' In: a member that is absent keeps the field's value.
dim as AppConfig back
dim as json.JsonResultBool d = json.DecodeText( "{""appName"": ""live"", ""main"": {""port"": 443}}", back, json.JSON_NAMES_CAMEL )
if d.IsOk( ) then print back.AppName; " "; back.Main.Host; ":"; back.Main.Port

d = json.DecodeText( "{""main"": {""port"": ""443""}}", back, json.JSON_NAMES_CAMEL )
if d.IsOk( ) = false then print d.Failure( ).Message( )
```

```text
{"appName":"demo","main":{"host":"localhost","port":8080},"retryDelays":[1,5]}
live localhost: 443
value of the wrong kind: main.port: expected an integer
```

- **The mapping.** A field is a member. A nested `derive fields` type is an object and a `containers.Array` an array. Integers, floats, booleans and strings map to their JSON kinds; a `uint64` past `int64` keeps every digit. `chrono.DateTime`, `LocalDate`, `LocalTime` and `TimeSpan` are their ISO 8601 text (`"2026-12-12T09:30:00-03:30"`, `"2026-12-12"`, `"09:30:00"`, `"PT1H30M"`). A `JsonValue` field is copied as it is, null included. An enum, a pointer or a fixed-size array field has no mapping and is an error where `Encode` or `Decode` is instantiated.
- **The keys** are the declared names (`JSON_NAMES_AS_DECLARED`), their snake_case form (`JSON_NAMES_SNAKE`: `GoalWeightKg` is `goal_weight_kg`) or their camelCase form (`JSON_NAMES_CAMEL`: `goalWeightKg`, and `HTTPPort` is `httpPort`). `SnakeName( s )` and `CamelName( s )` give them.
- **Decoding** leaves a field whose member is absent **or null** as it was, so a fresh value keeps its initializers. A float field reads an integer; an integer field reads a float only when it is a whole number. An array replaces the field's contents. A value of the wrong kind is `JSON_WRONG_KIND` and a number outside the field's type `JSON_NUMBER_RANGE`, each with the member's path (`fasts[1].uid`); decoding stops at the first. With `strict`, a member that no field names is `JSON_UNKNOWN_KEY`.
- **Encoding** fails only for a float field holding `NaN` or an infinity: `JSON_NOT_REPRESENTABLE`, with the field's path.

## Errors

Every failure is a `JsonError`: `Code( )`, `Line( )` and `Column( )` (1-based, the column counted in characters; 0 when there is no position), `Offset( )` (the 0-based UTF-16 index into the text), `Detail( )` and `Message( )`, for example `line 1, column 18: duplicate key: 'name'`. For `JSON_INVALID_UTF8` the line and column are 0 and `Offset( )` is the byte (`byte 2: invalid UTF-8`). For `JSON_IO`, `OsCode( )` is the [Filesystem](Category-Filesystem) error code. `JsonErrorMessage( code )` gives a code's text.

| Code | Means |
|---|---|
| `JSON_SYNTAX` | the text is not JSON; `Detail( )` says what was expected |
| `JSON_UNEXPECTED_END` | the text ends inside a value |
| `JSON_INVALID_ESCAPE` | a bad backslash escape in a string |
| `JSON_INVALID_UTF8` | `ParseBytes` / `ParseFile`: bytes that are not UTF-8 |
| `JSON_LONE_SURROGATE` | an unpaired UTF-16 surrogate, escaped or raw |
| `JSON_DUPLICATE_KEY` | an object names one member twice |
| `JSON_TOO_DEEP` | nested deeper than `MaxDepth` |
| `JSON_NUMBER_RANGE` | a float beyond `float64`; when decoding, a number outside its field's type |
| `JSON_TRAILING_DATA` | more than whitespace after the value |
| `JSON_IO` | reading or writing a file failed |
| `JSON_WRONG_KIND` | `Decode`: a value of another kind than its field |
| `JSON_UNKNOWN_KEY` | `Decode` with `strict`: a member no field names |
| `JSON_NOT_REPRESENTABLE` | `Encode`: `NaN` or an infinity |

## Not Here

A streaming reader and writer (`JsonReader`, `JsonWriter`) for documents too big to hold as a tree, and conversion to and from `config.TomlValue`.

## See Also

- [Config](Category-Config) — TOML and INI, and the same `derive fields` mapping for TOML
- [VisitFields](Visitfields) — what `derive fields` gives a type
- [Result](Category-Result) — `JsonResult` and its kin
- [Vendor Packages](Vendor-Packages) — `vendor/cJSON`, the C library
