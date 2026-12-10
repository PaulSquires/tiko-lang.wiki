[Home](Home) › **Compiler Option: -profile**

# Compiler Option: -profile

> **In tiko:** for linux-x86_64 and linux-arm64 only; every other target is `TKO0181`. Each procedure of the program calls glibc's `mcount` on entry, keeps its frame pointer and is not inlined, so gprof's call counts are exact; the link takes `gcrt1.o`, which writes `gmon.out` when the program ends, and keeps the symbol table that gprof names procedures from, as [`-g`](Compiler-Option-G) does. `__FB_PROFILE__` is `1`. tiko's runtime is not built for profiling: its routines are sampled but have no call-graph lines. It is not allowed in `#cmdline` (`TKO0178`), and it is part of the module and unit cache keys, so nothing compiled without it is reused. `-profgen` (fbc's own call-counting profiler) is not available. A worked example is in [Debugging](Debugging#profiling-on-linux).

Enable function profiling for gmon/gprof

Syntax

`-profile`

Description

The `-profile` compiler option enables profiling code generation for gmon/gprof. After running an executable compiled with this option, a gmon.out file will be created in the program directory, allowing use of GPROF for analysis of the program's execution.

See also

- [Compiler Option: -profgen](Compiler-Option-Profgen)
- [Debugging](Debugging#profiling-on-linux)
- [Using the Command Line](Quick-Start#compile-a-program)

---

*Reproduced from the [FreeBASIC Wiki Manual](https://www.freebasic.net/wiki/) under the [GNU Free Documentation License 1.3](https://www.gnu.org/licenses/fdl-1.3.html) — with no Invariant Sections, no Front-Cover Texts and no Back-Cover Texts. Copyright © the FreeBASIC project and wiki contributors. See [License](License).*
