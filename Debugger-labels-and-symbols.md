Addresses are all very well, but `JSR OSWRCH` reads rather better than `JSR $ffee`. Back to the [[Debugger]] overview.

## Symbol sets

Where jsbeeb has names for the code that's loaded, the disassembly shows them for the addresses it knows, and a line under the disassembly and memory panels credits where the names came from (hover over a set's name for its licence).

The names come from the symbol sets in [beeb-meta-data](https://github.com/mattgodbolt/beeb-meta-data), published at `https://bbc.xania.org/meta/symbols/`; a set is used when the bytes in memory match it. There are sets for the BBC B's MOS 0.10 and 1.20 (UK, US and German), BBC BASIC II, DFS 2.26, Acorn's network filing systems, LISP 4.06, XMOS and around a hundred games ([the full list](https://github.com/mattgodbolt/beeb-meta-data/tree/main/symbols/sets)), but none yet for the Master's MOS or its BASIC.

Any name the debugger shows can be typed into Go to, the Breakpoints panel or the Watches panel in place of an address.

## Label files

You can add your own names from a label file, by dropping it on any of the debug panels (the debugger's own, Breakpoints, BASIC or a device panel; not the disc surface) or on the Watches panel, or with `labels=<url>` in the URL (a URL on another site must allow cross-site requests). jsbeeb reads three formats:

| Assembler | Format |
|---|---|
| BeebAsm | the `-d` or `-dd` dump, written to a file with `-labels <file>`, as `[{'start':6400L,...}]` |
| VICE | `save_labels` output, `al C:1900 .start` (cc65's `-Ln` output, `al 001900 .start`, works too) |
| b-em | `name=$1900`, with `&1900`, bare hex, or `F:8000` for ROM bank F |

A toast says how many names it found, or what it didn't like about the file.

A line under the disassembly lists the loaded files, each with a menu tying its names for &8000 to &BFFF to one sideways bank (they then show only while that bank is paged in) and a × to forget it; `labels.N=<url>` in the URL ties a file to bank N (0 to 15, or A to F), and `labels` can be given more than once.

A file's names win over the symbol sets'. Dropping a file with the same name again replaces it, keeping its bank, which suits re-dropping after each build (see [[Development with]] for a build loop to drop it into). Dropped files last until the page is reloaded; the URL is the way to keep one.
