Ways to make the machine stop where you want it, or tell you it went past. Back to the [[Debugger]] overview.

## Breakpoints in the disassembly

CPU breakpoints can be toggled by clicking in the margin of the disassembly, or with `t` on the highlighted instruction. A dot shows wherever one would stop, including one pinned to a sideways bank while that bank is shown.

## The Breakpoints panel

The **Breakpoints** panel (Debug menu, or *breakpoints* under the disassembly) lists every breakpoint, however it was set, to enable, edit, show or remove.

Add one by address, range (`&3000-&7FFF`), label or SHEILA register (`SysVIA.ORB`), as an execute, read, write or access (read or write) breakpoint; reads include fetching instructions.

Each can carry:

* a condition (see below)
* a hit count: it acts on that hit and every one after
* a sideways bank
* an action: stop, or log the hit and run on

Breakpoints are remembered between visits. They can also be set from the browser's console; see `processor.breakpoints` on [[Debugger console]].

## Special stops

Some things worth stopping on don't live at an address. The **Stop on…** menu beside the add field offers them:

* any `BRK`
* an undocumented opcode, which usually means the program has wandered somewhere it shouldn't
* IRQ or NMI entry, stopping at the handler's first instruction (the hit's PC is where the interrupt will return to)
* the start of vsync
* the start of a TV line: type the line number in the add field first

They take a condition, hit count and stop or log like any other breakpoint, so "stop when the system VIA's vsync flag is set" is an IRQ stop with the condition `?&FE4D AND 2`.

The same menu has a few common register stops, which are ordinary breakpoints with a sensible name on: code running in the I/O area (&FC00 to &FEFF, where no well behaved program executes, so this catches a crash the moment it happens), writes to ROMSEL or (on a Master) ACCCON, disc controller commands, and sound chip writes. Each is offered only on machines that have the register.

## Conditions

A condition can use these names:

| Name | Means |
|---|---|
| `A` `X` `Y` `S` `P` | the registers |
| `PC` | the instruction making the access |
| `C` `Z` `I` `D` `V` `N` | the flags, 1 or 0 |
| `value` | the byte read or written, or the opcode for an execute breakpoint |
| `old` | the byte a write replaces |
| `?addr` | the byte at `addr`, read without side effects |

Numbers are decimal, or hex marked `&`, `$` or `0x`. BBC BASIC's operators and C's both work, so pick whichever your fingers prefer:

| BBC BASIC | C | |
|---|---|---|
| `=` `<>` | `==` `!=` | equal, not equal |
| `<` `<=` `>` `>=` | the same | comparisons |
| `AND` `OR` `EOR` | `&` `\|` `^` | bitwise |
| | `&&` `\|\|` | logical and, or |
| `NOT` | `!` | logical not |
| `+` `-` | the same | arithmetic |

True is -1 as in BASIC, but `NOT` is logical, and comparisons bind tighter than `AND`, so testing a bit takes brackets: `(A AND 8) = 8`.

## Watches

The Watches panel keeps an eye on addresses and shows their values as the machine runs. Add a watch by typing a name or address into its box, or right-click an address in the disassembly or memory panel and pick how to show it: one, two or four bytes (little-endian), in decimal or hex.

A watch can stop the machine too: its **brk** control, beside its format, offers off, "on change", or a condition such as `42`, `!= $20` or `> &7f` (a bare value means `=`; `==`, `<`, `<=`, `>` and `>=` also work; numbers are decimal unless marked hex with `$`, `&` or `0x`). When a CPU write changes the watched value, and makes it match the condition if there is one, the machine stops after that instruction with the watch highlighted.

On a hardware register every CPU write to it stops (testing the condition against the byte written), but changes the device makes itself never do.

A watch's break is one of the CPU's breakpoints, so it shows in the Breakpoints panel too, and is set and cleared from the watch.

## Tight loops

When the machine stops in a tight loop waiting on something, a line under the debugger toolbar says where the loop is and which addresses it polls (`SysVIA.IFR ($fe4d)`, say), with a button to open the panel of each device it polls. A delay loop, or one doing real work, shows nothing.

## Rewind

The rewind panel's thumbnails and previews run past breakpoints and watches, so they always show a whole frame. See [[Save states and rewind]].
