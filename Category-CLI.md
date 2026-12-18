[Home](Home) › [All Categories](Categories) › **CLI**

# CLI: Command-Line Argument Parsing

The `std/cli` module turns a program's arguments into typed values. You declare the flags, options, positionals and commands once; the parser checks the command line against that declaration, converts each value, and writes `--help` from the same description.

```freebasic
#import "std/cli"

dim p as cli.Parser = cli.Parser( "pack", "Pack files into an archive." )
p.AddFlag( "verbose", "v", "Print each file" ).AsCount( )
p.AddOption( "level", "l", "N", "Compression level" ).AsInt( 6 ).Range( 0, 9 )
p.AddPositional( "files", "Files to pack" ).Many( ).Required( )

dim a as cli.Args = p.ParseOrExit( )
print a.GetInt( "level" ), a.GetCount( "verbose" ), a.GetList( "files" ).Count( )
```

`pack -vv -l3 a.txt b.txt` prints `3`, `2` and `2`. `pack --help` prints:

```text
Usage: pack [OPTIONS] <files>...

Pack files into an archive.

Arguments:
  <files>...  Files to pack

Options:
  -v, --verbose    Print each file
  -l, --level <N>  Compression level [range: 0..9] [default: 6]
  -h, --help       Print help
```

## Syntax accepted

The syntax is GNU's, on Windows, Linux and macOS alike.

| Form | Meaning |
|---|---|
| `--name`, `--name=value`, `--name value` | long; `--name value` only for an option, which takes a value |
| `-v`, `-vvv`, `-abc` | short flags, bundled |
| `-l6`, `-l 6`, `-l=6`, `-vl6` | short option and its value, also at the end of a bundle |
| `--no-name` | `FALSE`, for a flag declared `Negatable( )` |
| `--` | every later word is positional; what the positionals cannot hold goes to `Rest( )` |
| `-` | a positional (stdin, by convention) |
| `-5`, `-1.5` | a positional, unless some short name is a digit |

Options and positionals may be mixed in any order. An option's value is the next word whatever it looks like, so `--offset -5` works. **Not accepted:** an abbreviation of a long name (it would break the day a longer name is added), `@file` response files, and `/flag`.

## Declaring

| Parser method | Declares |
|---|---|
| `Parser( name, about )` | the program; an empty name is the executable's base name |
| `AddFlag( long, short, help )` | a flag: `Bool`, or a counter with `.AsCount( )` |
| `AddOption( long, short, valueName, help )` | an option: `String`, or `.AsInt` / `.AsFloat` / `.AsChoice` |
| `AddPositional( name, help )` | the next positional, in declaration order |
| `AddCommand( name, about )` | a command, returned as a `Parser` of its own; commands nest |
| `SetVersion( v )` | adds `--version` |
| `SetEpilog( text )` | a last paragraph for `--help` |
| `SetWidth( n )` | help width; 0 means `$COLUMNS`, else 80 |

`long` or `short` may be `""`, but not both. `--help` is always declared, and so is `-h` unless the program takes `-h` itself.

Each `Add` returns the new `Spec` by reference. Chain its modifiers in the same statement, because the next `Add` on that parser may move it:

| Spec method | Effect |
|---|---|
| `AsBool( )`, `AsCount( )` | a flag's type (`Bool` is the default) |
| `AsString( )`, `AsInt( [default] )`, `AsFloat( [default] )`, `AsChoice( "a\|b\|c" )` | an option's or positional's type (`String` is the default) |
| `Required( )` | must be given (options and positionals) |
| `Many( )` | an option that may repeat; a last positional that takes every remaining word |
| `Default( text )` | the value when not given, written as it would be typed |
| `Range( lo, hi )` | inclusive bounds for `Int` and `Float` |
| `Negatable( )` | a `Bool` flag also takes `--no-name` |
| `Hidden( )` | left out of `--help` |
| `Env( "VAR" )` | taken from that variable when not on the command line |

A value comes from the command line first, then from its `Env` variable, then from its `Default`.

A parser with commands takes no positionals: its first word that is not an option names the command, and every word after it belongs to that command. Options of the outer parser go before the command's name.

**A declaration that cannot be right is runtime error 1**, raised the first time the code runs: a name used twice, a short name longer than one character, a type set twice, `Required` together with `Default`, a `Default` its own type rejects, `Negatable` on a counter, a required positional after an optional one, or positionals and commands on one parser.

## Parsing

| Call | Returns |
|---|---|
| `p.Parse( )` | a `CliResult` for `os.Args( )` without the program name |
| `p.ParseArgs( argv )` | a `CliResult` for an `Array( of ustring )` |
| `p.ParseOrExit( )` | the `Args`; or prints and exits |

`CliResult` is `Result( of Args, CliError )`. `ParseOrExit` does what a command-line tool is expected to do: `--help` prints the help of the command it was given to, `--version` prints the name and version, and both exit with code 0; a mistake prints the message, the usage line and a pointer to `--help` on stderr, and exits with code 2:

```text
error: unknown option '--levl' (did you mean '--level'?)

Usage: pack [OPTIONS] <files>...

For more information, try 'pack --help'.
```

When `--help` or `--version` is given, parsing stops there: a missing required argument is not reported.

## Reading the result

| Args method | Returns |
|---|---|
| `GetBool( name )`, `GetCount( name )` | a flag |
| `GetString( name )`, `GetInt( name )`, `GetFloat( name )` | a single value (`GetString` also reads a `Choice`) |
| `GetList( name )` | every value of a `Many` spec, in order |
| `Has( name )` | whether it was given on the command line or by its variable, rather than defaulted |
| `CommandName( )` | the command given, or `""` |
| `SubArgs( )` | that command's own `Args` |
| `Rest( )` | the words after `--` that no positional took |

The name is the long name, the short letter when there is no long name, or the positional's name. Values were checked while parsing, so reading one never fails on bad input. **Asking for a name that was never declared, or reading it as the wrong type, is runtime error 1**, and so is `GetString`/`GetInt`/`GetFloat` on a `Many` spec. An optional value that was not given and has no default reads as `FALSE`, `0` or `""`; `Has` tells it apart.

```freebasic
#import "std/cli"

dim p as cli.Parser = cli.Parser( "tool" )
p.AddFlag( "quiet", "q", "Say less" )
dim byref as cli.Parser build = p.AddCommand( "build", "Compile the project" )
build.AddOption( "jobs", "j", "N", "Parallel jobs" ).AsInt( 4 ).Env( "TOOL_JOBS" )
build.AddPositional( "target", "What to build" )

dim a as cli.Args = p.ParseOrExit( )
select case a.CommandName( )
case "build"
    print "jobs:"; a.SubArgs( ).GetInt( "jobs" ); " target: "; a.SubArgs( ).GetString( "target" )
case ""
    print p.Help( )
end select
```

## Errors

`ParseArgs` fails with a `CliError`: `Code( )`, `Subject( )` (the option or `<positional>` concerned), `Value( )` (the word as given), `Detail( )`, `Suggestion( )` (the nearest real name within two edits, or `""`), `CommandPath( )` (`"pack"`, or `"git remote add"` for a command) and `Message( )`.

| Code | When |
|---|---|
| `CLI_UNKNOWN_OPTION` | an option nobody declared; may carry a suggestion |
| `CLI_MISSING_VALUE` | an option at the end of the line, with no value |
| `CLI_INVALID_VALUE` | not an integer, not a number, not one of the choices |
| `CLI_OUT_OF_RANGE` | outside `Range( lo, hi )` |
| `CLI_MISSING_REQUIRED` | a `Required` option or positional not given |
| `CLI_UNEXPECTED_POSITIONAL` | more positionals than were declared |
| `CLI_UNKNOWN_COMMAND` | a command nobody declared; may carry a suggestion |
| `CLI_DUPLICATE` | an option without `Many( )` given twice |
| `CLI_UNEXPECTED_VALUE` | a value for a flag: `--verbose=1` |

`cli.CliErrorMessage( code )` is the code's short text. A flag given twice is not an error: the last one wins, so `--color --no-color` is `FALSE`.

## See Also

- [OS](Category-OS) — `os.Args( )`, the raw arguments, and environment variables
- [Process](Category-Process) — starting other programs with an argument vector
- [Result](Category-Result) — the `Result` that `ParseArgs` returns
- [Operating System Functions](Category-Operating-System-Functions) — the built-in `COMMAND`
