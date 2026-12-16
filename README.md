# darling-libedit

## Upstream URL

https://github.com/apple-oss-distributions/libedit/tree/libedit-65

The tree is Apple's `libedit` (NetBSD libedit 3.0, `libedit-20121213-3.0.tar.gz`),
now at Apple's newest release, `libedit-65`.  `CMakeLists.txt`, `inputrc` and
`darling/` are Darling's own; everything else is Apple's, unmodified.

`libedit-55` was the revision this tree used to carry, and `libedit-55` -> `libedit-65`
is Apple's whole delta: `parse__string()` takes a length, so an instring or outstring
longer than `EL_BUFSIZ` is refused with `ERANGE` and reported as "instring too long"/"outstring too long" instead of overrunning the buffer (`src/parse.c`,
`src/parse.h`, `src/map.c`, `src/readline.c`), with Apple's two regression tests
(`tests/rdar152680481.c`, `tests/rdar152680778.c`).

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
