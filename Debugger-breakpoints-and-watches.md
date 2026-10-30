Ways to make the machine stop where you want it, or tell you it went past. Back to the [[Debugger]] overview.

## Breakpoints in the disassembly

Click in the margin of the disassembly, or press `t` on the highlighted instruction, to set or clear a breakpoint there. A red dot shows wherever one would stop (a hollow ring for a disabled one), including one pinned to a sideways bank while that bank is shown. With the disassembly showing a sideways bank (see [[Debugger code and memory]]), a new one is pinned to that bank.

The margin only sets and clears plain breakpoints. One with a condition, a hit count or logging is left alone, for the Breakpoints panel to change.

## The Breakpoints panel

The **Breakpoints** panel (Debug menu, or *breakpoints* under the disassembly) lists every breakpoint the CPU has, however it was set: from the margin, the panel, a watch or the console.

To add one, type into the box at the bottom an address, a range (`&3000-&7FFF`), a name, or a SHEILA register (`SysVIA.ORB`), and press Enter. The button before the box says what kind it adds; click it to go round them:

| Kind | Shown as | Acts |
|---|---|---|
| Execute | `X` | before the CPU runs an instruction there |
| Read | `R` | after an instruction reads there (fetching instructions counts) |
| Write | `W` | after an instruction writes there |
| Read or write | `RW` | after either |

Each row then has, left to right:

* a dot to enable or disable it
* its kind
* where it is: click the address to show it in the disassembly (for execute) or memory panel, followed by its name if it has one, and "(from watch)" if a watch set it
* for one in &8000 to &BFFF, **any ROM** or **ROM n**: click to pin it to the bank paged in now, so it only acts while that bank is paged in, or to unpin it
* its condition, "always" until you click it and type one (see below)
* its hits so far, as "2 of 5" when it has a hit count; click to set the count, and it acts on that hit and every one after
* **stop** or **log**: click to switch. Logging prints each hit to the browser's console, as `Breakpoint 3: write $00 (was $ff) to $fe40 at pc $e5a3, hit 1`, and runs on
* × to remove it

The breakpoint that last stopped the machine is highlighted. Anything the panel won't take turns red, with the reason in its tooltip.

Your breakpoints are remembered between visits (watches' are not; the watch sets them). One pinned to a bank this machine doesn't have is kept for when you come back on one that does. They can also be set from the browser's console; see `processor.breakpoints` on [[Debugger console]].

## Special stops

Some things worth stopping on don't live at an address. The **Stop on…** menu beside the add box offers them:

| Stop | Shown as | Acts |
|---|---|---|
| BRK | `BRK` | before the CPU runs any BRK |
| Undocumented opcode | `UND` | before the CPU runs an opcode its makers left undocumented, which usually means the program has wandered off somewhere it shouldn't |
| IRQ | `IRQ` | as the CPU takes an IRQ, stopping at the handler's first instruction |
| NMI | `NMI` | the same for an NMI |
| Vsync | `VS` | before the first instruction in vsync |
| Raster line | `LN` | before the first instruction on a TV line, counted from vsync: type the line number in the add box first, then pick this |

A raster line's number can be changed in its row afterwards. For IRQ and NMI, the hit's PC (in a condition or the log) is where the interrupt will return to.

They take a condition, hit count and stop or log like any other breakpoint, so "stop when the system VIA's vsync flag is set" is an IRQ stop with the condition `?&FE4D AND 2`.

Below a line, the same menu has a few common stops, which are ordinary breakpoints with a sensible name on:

| Preset | Is |
|---|---|
| Code in I/O | execute, &FC00 to &FEFF: no well behaved program runs code there, so this catches a crash the moment it happens |
| ROMSEL write | write to ROMSEL, paging a sideways bank |
| ACCCON write | write to ACCCON, paging shadow and other RAM (Master only) |
| Disc command | write of a command to the disc controller |
| Sound write | a system VIA write that strobes the sound chip (a write to port B with the condition `(value AND 15) = 0`) |

Each is offered only on machines that have the register, and none on the Atom.

## Conditions

A condition can use these names:

| Name | Means |
|---|---|
| `A` `X` `Y` `S` `P` | the registers |
| `PC` | the instruction making the access (for an IRQ or NMI, the return address) |
| `C` `Z` `I` `D` `V` `N` | the flags, 1 or 0 |
| `value` | the byte read or written, or the opcode for an execute breakpoint |
| `old` | the byte a write replaces (for a read, the byte read) |
| `?addr` | the byte at `addr`, read without side effects |

Names are case-insensitive. Numbers are decimal, or hex marked `&`, `$` or `0x`. BBC BASIC's operators and C's both work, so pick whichever your fingers prefer:

| BBC BASIC | C | |
|---|---|---|
| `=` `<>` | `==` `!=` | equal, not equal |
| `<` `<=` `>` `>=` | the same | comparisons |
| `AND` `OR` `EOR` | `&` `\|` `^` | bitwise |
| | `&&` `\|\|` | logical and, or |
| `NOT` | `!` | logical not |
| `+` `-` | the same | arithmetic, and `-` to negate |

True is -1 as in BASIC, but `NOT` is logical, and comparisons bind tighter than `AND`, so testing a bit takes brackets: `(A AND 8) = 8`. A condition that doesn't parse says which column it gave up at.

## Watches

The **Watches** panel keeps an eye on addresses and shows their values as the machine runs. Add a watch by typing a name or address into its box (it starts as one byte in decimal), or right-click an address in the disassembly or memory panel and pick how to show it. Click a watch's format to change it:

| Format | Shows |
|---|---|
| `dec` / `hex` | one byte |
| `dec16` / `hex16` | two bytes, little-endian |
| `dec32` / `hex32` | four bytes, little-endian |

A watch can stop the machine too. Its **brk** control, beside its format, offers off, "on change", or a condition: a comparison and a value, such as `42`, `!= $20` or `> &7f`. A bare value means `=`; `==`, `<>`, `<`, `<=`, `>` and `>=` also work. What follows the comparison can be anything a [condition](#conditions) can say, so `> ?&70` stops when the watch overtakes the byte at &70. When a CPU write changes the watched value, and makes it match the condition if there is one, the machine stops after that instruction with the watch highlighted.

On a hardware register every CPU write to it stops (testing the condition against the byte written), but changes the device makes itself never do. A write to ROM never stops it, as nothing changes.

A watch's break is one of the CPU's breakpoints, so it shows in the Breakpoints panel too, marked "(from watch)", and is set and cleared from the watch. Disable it or switch it to log there, and the watch stops breaking.

Watches last until the page is reloaded.

## Tight loops

When the machine stops in a tight loop waiting on something, a line under the debugger toolbar says where the loop is and which addresses it polls (`SysVIA.IFR ($fe4d)`, say), with a button to open the panel of each device it polls. A delay loop, or one doing real work, shows nothing.

## Rewind

The rewind panel's thumbnails and previews run past breakpoints and watches, so they always show a whole frame. See [[Save states and rewind]].
