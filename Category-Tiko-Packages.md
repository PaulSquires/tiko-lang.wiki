[Home](Home) › [All Categories](Categories) › [tiko build](Category-Tiko-Build) › **Packages from the index**

# Packages from the index

A package someone else published comes from the **index**, the public list at
[index.tiko-lang.net](https://index.tiko-lang.net/). `tiko add` writes it into `tiko.toml`, the first build
fetches it into the **package store**, and `tiko.lock` pins the exact version and content hash of
everything the program uses. Every later build, on any machine, gets the same bytes.

```
tiko search toml
tiko add paulsquires/toml
```

```
paulsquires/toml  1.0.0  TOML 1.0 documents: parse a string or a file, read values by dotted path (tomlc17, prebuilt)
note: paulsquires/toml 1.0.0 ships prebuilt native libraries (linux-x86_64, macos-arm64, windows-x86_64; licences: MIT): tiko fetches the build target's and checks its hash, but cannot check what it does
added toml = { pkg = "paulsquires/toml", version = "1.0" }
```

```freebasic
#import "toml/toml"

dim as ustring text = "title = ""demo""" & chr( 10 ) & "[server]" & chr( 10 ) & "port = 8080"
dim as toml.Doc d
if toml.Parse( text, d ) then
    dim as ustring title
    dim as int64 port
    toml.GetString( d, "title", title )
    toml.GetInt64( d, "server.port", port )
    print title; " on port"; port
else
    print "bad TOML: " & d.errmsg
end if
toml.Free( d )
```

```
tiko run main.tiko
demo on port 8080
```

The [Packages and Modules Tutorial](Packages-and-Modules-Tutorial#12-packages-from-the-index) walks
through this step by step; the book's
[Modules and Packages](https://tiko-lang.net/book/ch15-modules-packages.html#packages-from-the-index)
chapter explains it. This page is the reference.

## The commands

| Command | Does |
|---|---|
| `tiko search <words>` | lists the index's packages with every word in the name, the description or a keyword |
| `tiko add owner/name[@version]` | adds an index dependency to `tiko.toml` (the newest usable version unless one is given), resolves, writes `tiko.lock` and fetches |
| `tiko add --url <url>` | adds a `url` dependency, with the hash it computes |
| `tiko add --git <url> --tag <tag>` | adds a `git` dependency, with the commit and hash it resolves |
| `tiko remove <name>` | removes a dependency and resolves again |
| `tiko update [<name>]` | raises the requirement of `<name>`, or of every index dependency, to the newest version in the index within its major version, then resolves; `--major` crosses majors. It **edits `tiko.toml`** |
| `tiko fetch` | makes the store hold everything `tiko.lock` names; writes the lock if there is none. `--verify` re-hashes what is already there |
| `tiko tree` | shows the locked packages, their versions and their prebuilt targets; `--why owner/name` shows the chains that pull one in |
| `tiko vendor` | copies everything `tiko.lock` names into `vendor/` in the project, which becomes the project's own store ([below](#vendoring)) |
| `tiko new --lib [--natives] <name>` | makes a package ready to publish ([below](#publishing)) |
| `tiko publish` | checks and publishes a tagged version, or yanks one ([below](#publishing)) |

```
tiko add     owner/name[@version] [--as <local name>] [--dev]
tiko add     --url <url> [--as <name>]   |   --git <url> --tag <tag> [--as <name>]
tiko remove  <name>
tiko update  [<name>] [--major]
tiko fetch   [--verify]
tiko tree    [--why owner/name]
tiko search  <words>
tiko vendor
tiko new     --lib [--natives] <name>
tiko publish --check [--open-pr] [--tag <tag>]
tiko publish --yank <version> | --unyank <version> [--open-pr] [--package owner/name]
```

`--as` names the dependency differently in this project (`--as money2`). `--dev` adds it to
`[dev-dependencies]`. Every package command takes `--manifest <path>` as `tiko build` does.

### Options every build takes

These work on `tiko build`, `run`, `check`, `test`, `doc`, `metadata`, a plain `tiko main.tiko` with a
manifest, and the package commands:

| Option | Means |
|---|---|
| `--offline` | no network: everything must already be in the store, or `TKO1361` names `tiko fetch` |
| `--locked` | `tiko.lock` must already match `tiko.toml`; tiko fails (`TKO1362`) instead of changing it |
| `--index <url>` | another index: `https://…` or `file:<dir>` (also `TIKO_INDEX`) |

A build server uses `--offline --locked` after a `tiko fetch`, or with a [vendored](#vendoring)
project.

## Dependencies

```toml
[dependencies]
toml    = { pkg = "paulsquires/toml", version = "1.0" }              # from the index
money2  = { pkg = "acme/money", version = "2.0.1" }                  # imported as money2/...
pdfgen  = { url = "https://example.org/pdfgen-0.9.tar.gz", hash = "sha256-tree1:9f2c…" }
scratch = { git = "https://codeberg.org/jo/scratch", tag = "v0.1.0" } # or rev = "<commit>"
mylib   = { path = "../mylib" }

[dev-dependencies]            # tiko test only
testkit = { pkg = "acme/testkit", version = "0.3" }
```

- **The name on the left is the import root.** `#import "toml/toml"` is the module `toml` of the
  dependency called `toml` here, whatever the package calls itself.
- **`version` is a minimum within a compatibility class**, Cargo's caret rule:

  | Written | Means |
  |---|---|
  | `"1"`, `"1.2"`, `"1.2.3"` | at least that, below 2.0.0 |
  | `"0.3"` | at least 0.3.0, below 0.4.0 |
  | `"0.0.3"` | 0.0.3 only |
  | `"=1.2.3"` | exactly 1.2.3: an application's own `tiko.toml` only, never a published package's |

  There are no ranges, no `*` and no `latest`. A pre-release (`1.3.0-beta`) is chosen only when the
  requirement names a pre-release of the same version. `pkg` without `version` is `TKO1360`.
- **One version per package per program.** When two packages need the same third one, tiko takes the
  highest of their minimums: the lowest version that satisfies everyone (minimal version selection).
  It never takes a newer version just because one exists. Two requirements in different major
  versions are `TKO1363`, naming both requirers.
- **A version needs a new enough tiko.** Each version records the oldest tiko that builds it. tiko
  skips versions it is too old for and takes the newest it can build; if that leaves nothing, the
  error is `TKO1370`.
- **A published package depends on index packages only** (`TKO1374`): `url`, `git` and `path` are for
  your own project and the path packages inside it.

## `tiko.lock`

The first build after a change resolves and writes `tiko.lock` beside `tiko.toml`. **Commit it.**

```toml
# Written by tiko: the index, url and git dependencies of this package, pinned.
# Commit it with the manifest.
version = 1

[[root]]
from = "app"
name = "toml"
spec = "pkg+paulsquires/toml@1.0"
id = "paulsquires/toml"

[[package]]
id = "paulsquires/toml"
kind = "index"
index = "https://index.tiko-lang.net/"
version = "1.0.0"
source = "https://github.com/PaulSquires/tiko-toml/archive/refs/tags/v1.0.0.tar.gz"
tree = "sha256-tree1:04b900d8…"
deps = []
natives = ["linux-x86_64=https://…/toml-1.0.0-linux-x86_64.tar.gz#sha256-tree1:a5371a0d…", "macos-arm64=…", "windows-x86_64=…"]
```

- **Every package the program uses is in it**, dependencies of dependencies included. Path
  dependencies are not: they are already on disk.
- **It does not depend on the machine.** Every target's prebuilt libraries are listed, and a
  relative `file:` index stays relative, so the same project writes the same lock on Windows, Linux
  and macOS.
- **It is stale** when the dependencies in the manifests no longer match its `[[root]]` entries.
  A build then resolves again and rewrites it, unless `--locked` was given (`TKO1362`).
- **A lock tiko cannot read** is `TKO1369`.

## The package store

Every fetched package is unpacked once into a store shared by every project on the machine:

| Host | Store |
|---|---|
| Windows | `%LOCALAPPDATA%\tiko\pkg` |
| Linux, macOS | `$XDG_CACHE_HOME/tiko/pkg`, or `~/.cache/tiko/pkg` |
| any | `TIKO_PKGSTORE`, when it is set |

```
paulsquires/toml/1.0.0/                       the package, as its archive holds it
paulsquires/toml/1.0.0.tree                   its verified hash: written last, so present means complete
paulsquires/toml/1.0.0.native-windows-x86_64  that target's prebuilt files and their hash
_url/<hash>/                                  url dependencies
_git/<host>/<path>/<commit>/                  git dependencies
```

- **Nothing is used before its hash is checked.** The hash, `sha256-tree1`, covers every file's
  bytes and path, so the same files hash the same from a tar, a git checkout or a Windows directory.
  A mismatch is `TKO1364`.
- **An archive may not escape.** Links, devices, absolute paths, `..`, two names that differ only in
  case, and paths over 200 characters are refused (`TKO1367`).
- **One build writes at a time.** A second waits for the store's lock, up to five minutes.
- **If the store cannot be made**, `TKO1368` warns and the project's `out/pkgstore` is used.
- **Downloads** use tiko's own HTTPS client, with certificates always checked. Where TLS is not
  available, or with `TIKO_FETCH=curl` (for a proxy), tiko runs `curl` instead. A failed download is
  `TKO1365`, and a `git` dependency with no `git` on `PATH` is `TKO1366`.

## Prebuilt libraries

A package that wraps a C library ships it built, one archive per target, as assets of its own
GitHub release. The index lists each with its hash, as it does the source. `tiko add` says so once
(the `note:` above), and `tiko tree` marks the package `[native: …]`.

- **Only the build target's archive is fetched.** `-target linux-x86_64` on Windows fetches the
  Linux one. A package with nothing for the target is `TKO1376`, which lists what it does ship.
- **The archive holds only `lib/`**, named the way `#foreignlib` looks for a library:
  `lib/<name>_<os>_<arch>.a`, `.so` or `.dylib`, and on Windows `lib/<name>.dll` beside
  `lib/<name>_windows_x86_64.a`. It is unpacked into the package's own directory in the store.
- **`link static` and `link dynamic`** work as for a [vendor package](Vendor-Packages): the package's
  `[vendor.<module>] links` says which it offers, and a shared library is copied beside the
  program (`toml.dll`, `toml_linux_x86_64.so`, `toml_macos_arm64.dylib`).
- **What is and is not checked.** The hash proves you have the bytes the index recorded, and the
  index's CI links a program against them on Windows and Linux. Nothing proves what a library does. The index requires
  the C library's licence (`native-licenses`).

The targets shipped today are `windows-x86_64`, `linux-x86_64` and `macos-arm64`.

## Vendoring

```
tiko vendor
```

```
vendored 1 package into vendor
```

`tiko vendor` copies every package `tiko.lock` names into `vendor/` in the project, in the store's
layout, with **every** target's prebuilt libraries, and writes `vendor/tiko-vendor.toml`. A project
whose `vendor/` holds that file uses it as its store, before the user's. Commit `vendor/`, and a
checkout builds with no network and an empty store:

```
tiko build --offline --locked
```

`tiko.lock` is not changed by vendoring, so it stays the same on every machine. Run `tiko vendor`
again after `tiko add` or `tiko update`; delete `vendor/` to go back to the shared store.

This `vendor/` is the project's. The toolchain's own C libraries, `#import "vendor/sqlite3"`, are
another thing: see [Vendor Packages](Vendor-Packages).

## Yanked versions

A published version never changes and is never deleted. When one turns out to be broken, its owner
**yanks** it. A yanked version:

- is skipped by every new resolve: `tiko add`, `tiko update`, a new dependency. A requirement of
  `"1.0.0"` gets 1.0.1 when 1.0.0 is yanked;
- still builds for a project whose `tiko.lock` already names it, so nobody's build breaks
  overnight. A build does not ask the index; `tiko fetch`, `tiko tree` and `tiko update` warn
  (`TKO1372`), and `tiko update` moves the project off it.

## The mirror

The index keeps its own copy of every published source and prebuilt archive, as releases of
[PaulSquires/tiko-packages](https://github.com/PaulSquires/tiko-packages/releases). When a package's
own download fails, or gives the wrong bytes, tiko fetches the index's copy. The hash in `tiko.lock`
still decides what is accepted, so a repository that is deleted or a tag that is moved cannot break
or change a build.

## Publishing

### 1. Make the package

```
tiko new --lib greet
```

```
created greet/: tiko.toml, greet/greet.tiko, t/greet_test.tiko
next: set 'repository' and 'description' in greet/tiko.toml, then 'tiko test' in greet/
```

```toml
[package]
name = "greet"
version = "0.1.0"
description = "TODO: one line on what greet does"
license = "MIT"
repository = "https://github.com/YOUR-GITHUB-LOGIN/greet"
keywords = []
tiko = "0.2.1"

[dependencies]
```

What the index requires of `[package]`:

| Key | |
|---|---|
| `name` | lowercase letters, digits and `_`, starting with a letter; not a keyword, and not `std`, `sys`, `vendor`, `fbx`, `main` or `tiko…`. Your package is `<your GitHub login>/<name>` |
| `version` | SemVer, above every version already published, and the same as the tag |
| `description`, `license` | one line; an SPDX licence |
| `repository` | where the source is: its tag archive is what gets hashed |
| `tiko` | the oldest tiko that builds it |
| `keywords` | for `tiko search` (optional) |
| `exclude` | paths left out of the package and its hash (optional) |
| `natives`, `native-licenses` | the targets it ships prebuilt libraries for, and their licences (SPDX) |

`--natives` adds a C library to the package: `csrc/` for its sources, `csrc/build-natives.sh`, which
builds them for one target into `lib/`, `[vendor.<name>] links = ["static", "dynamic"]`, and a GitHub
workflow, `.github/workflows/natives.yml`, that builds all three targets on each `v*` tag and
attaches `<name>-<version>-<target>.tar.gz` to the release. `lib/` is excluded and never committed.

### 2. Tag it and open the pull request

```
git tag v1.0.0
git push origin v1.0.0
tiko publish --check --open-pr
```

`tiko publish --check` runs every check the index's CI will, in one pass, and reports every problem
(`TKO1375`, one each):

- the manifest's fields, above;
- dependencies on index packages only;
- a version above every published one;
- the tag's archive identical to the working tree;
- every module compiling as a dependency, and, with prebuilt libraries, every target's archive
  present and the program linking.

`--open-pr` then writes the index entry and opens the pull request with `gh`. `--tag` names a tag
other than `v<version>`.

### 3. The index merges it

The index's CI checks the entry again on Windows and Linux: the owner is the pull request's author,
the archives hash as the entry says, and the package compiles (and links, when it has prebuilt
libraries).

- **A new version** of a package already in the index merges itself once CI passes.
- **A new package** waits for a person to review it.

Once it is merged, the index's site is rebuilt, `tiko search` finds the package, and the mirror
copies its archives.

### Yanking

```
tiko publish --yank 1.0.0 --open-pr
tiko publish --unyank 1.0.0 --open-pr
```

Run it from the package's directory, or name the package with `--package owner/name`. The pull
request changes one line of the entry and merges itself once CI passes. `--write <dir>` edits a
checkout of the index instead of opening a pull request.

## Environment

| Variable | Does |
|---|---|
| `TIKO_INDEX` | the index, as `--index` gives it; `https://index.tiko-lang.net/` by default |
| `TIKO_PKGSTORE` | the package store's directory |
| `TIKO_FETCH=curl` | download through `curl`, for a proxy |

## Diagnostics

| Code | |
|---|---|
| `TKO1360` | a dependency written wrongly: the kinds are `path`, `pkg` + `version`, `url` + `hash`, `git` + `tag` or `rev` |
| `TKO1361` | a package not in the store, with `--offline`; run `tiko fetch` |
| `TKO1362` | `tiko.lock` out of date, with `--locked` |
| `TKO1363` | one package required in two major versions, or from two git commits: one version per program |
| `TKO1364` | a download's content hash does not match the lock or the index |
| `TKO1365` | a download failed (origin and mirror) |
| `TKO1366` | a `git` dependency, with no `git` on `PATH` |
| `TKO1367` | an archive with an unsafe path, a link, or too much in it |
| `TKO1368` | (warning) the package store cannot be made; `out/pkgstore` is used |
| `TKO1369` | `tiko.lock` cannot be read |
| `TKO1370` | no version matches the requirement, or none builds with this tiko |
| `TKO1371` | a package that is not in the index |
| `TKO1372` | (warning) the locked version is yanked |
| `TKO1373` | a `tiko.toml` edit `tiko add`, `remove` or `update` refuses: a name already there, one that is not, a value spread over lines |
| `TKO1374` | a published package that depends on something other than index packages |
| `TKO1375` | a `tiko publish` check that failed |
| `TKO1376` | a package with no prebuilt library for the build target |

Every message is in [Compiler Error Messages](Compiler-Error-Messages).

## Not yet

- Prebuilt libraries for `linux-arm64`.
- Packages owned by a GitHub organisation.
- Security advisories and `tiko audit`.
- Cleaning the store: delete its directory; nothing removes old versions by itself.

---

[Home](Home) · [Feature Index](Feature-Index)
