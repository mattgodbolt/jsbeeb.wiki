jsbeeb features a simple debugger.

Bring up the debugger with Alt-S (⌥S on a Mac), the pause button on the top bar, or Debug > Enter the debugger. This stops the machine and opens the debugger's panels. Alt-S again resumes and closes them; `g` or the play button resumes and leaves them open, following the machine as it runs. Alt-D (or Debug > Show the debug panels) shows or hides the panels without stopping or starting the machine.

The debugger is a set of floating panels: a toolbar with the run and step buttons, the disassembly, memory, the registers (with the stack and a cycle count). Each can be opened and closed from the Debug menu, moved and resized, and jsbeeb remembers where you put them. The Debug menu lists every panel in three groups, each in alphabetical order: CPU (the debugger's own panels, breakpoints and watches), Hardware (the disc surface and the decoded device panels) and Software (BASIC). The System VIA panel shows the system VIA's registers by name along with the keyboard matrix. The User VIA panel shows port A as the printer's data, port B's user port lines lit while high (each tooltip says whether the VIA drives or reads it), the PCR with CA1 and CA2 as the printer's acknowledge and strobe and CB1 and CB2 on the user port, the ACR, IFR and IER as named bits, and the timers in cycles. The 6845 CRTC panel shows the CRTC's registers by meaning (timing, interlace, cursor, and the screen start and cursor as BBC addresses with the IC32 wrap) and its live character, scanline, row and address counters. The Sound chip panel (B and Master) shows the SN76489's registers decoded: each tone's frequency, nearest note and volume, the noise's mode and rate, and the latched register; its mute toggles silence a channel in what you hear without changing the emulated chip, and closing the panel lifts them. The Video ULA panel (not on the Atom) shows the control register decoded (cursor segments, character clock, characters per line, teletext, flash) and the palette as the mode's logical colours, each with its swatch, name and the palette entries it selects; `mixed` marks a colour whose entries disagree, and the `entries` link in its heading switches to all sixteen entries as written. With a VideoNuLA fitted it also shows NuLA's colours, flash flags and direct palette mode. The Disc controller panel shows the 8271 (B and Atom) or 1770 (Master, or a B fitted with one) decoded: the command and its parameters by meaning, the status and result bits, the controller's phase, the drive lines, and the drive, side and track under the head. Its "commands" and "state changes" toggles log what the controller does into the panel (the `logFdcCommands` and `logFdcStateChanges` URL flags turn them on at load), and "show the head on the disc" opens the disc surface zoomed in on the head. The Paging and ROMs panel (not on the Atom) shows ROMSEL, on a Master ACCCON's bits, and each sideways socket with its ROM's title, sideways RAM or empty, the paged bank lit; click a socket to see that bank from &8000 in the disassembly (while stopped) or the memory panel. Alt-S and Alt-D show and hide them with the other debug panels.

The registers panel also shows a stopwatch, counting cycles since its reset button was pressed (a snapshot load or the rewind panel blanks it until the next reset), and where the beam is: the TV line and the cycle within the frame, counted from the start of vsync, and on machines with a 6845 its character row, scanline and column. A box in its title bar runs the machine to the start of that TV line; asking for the line the beam is on now runs to it in the next frame.

Keys belong to the panel that offers them, and work only while the machine is stopped; while it runs, every key goes to the BBC. If two open panels offer the same key, the one clicked last gets it. Help's *Paused or debugging* tab lists every key the debugger's windows answer, made from the same tables the windows use.

In the debugger:
* `g` - resume normal running
* `n` - single step to the next instruction
* `m` - step "over", that is, single step but don't follow JSRs; on a branch back to an earlier instruction, run until the loop exits
* `o` - step "out", that is, run until the current subroutine or interrupt handler returns (RTS or RTI)
* `v` - run to the start of the next vsync (also the VSync button on the toolbar)
* `N` - advance the CPU by one clock cycle. An instruction only runs once enough presses have added up its cycles, so most presses do nothing. Straight after a breakpoint, though, it runs out the rest of the time slice the breakpoint interrupted, which can be tens of thousands of instructions ([#1062](https://github.com/mattgodbolt/jsbeeb/issues/1062)). Use `n` to step.

In the disassembly:
* `c` - run to the highlighted instruction
* `j` / `k` - move the highlight down / up one instruction
* `b` - go "back" in the disassembler stack. Clicking the blue highlighted addresses takes you to the destination of JSR etc. 'b' pops back to where you were disassembling before.
* `t` - toggle a breakpoint on the highlighted instruction (you can also click in the margin)

In the memory view:
* `u` / `i` - move forward / back one row; `U` / `I` move it eight rows

`m`, `o` and `c` run the machine until they get where they are going, however long that takes; if it takes more than a fiftieth of a second the machine is shown running, so you can type to it. A dialog or switching tabs only delays them. A breakpoint or watch, Alt-S, a pause, a reset, loading a state or opening the rewind panel ends them.

The disassembly and memory panels show as many lines as fit: drag a panel taller or shorter to see more or fewer. The program counter, or the instruction you moved to, sits in the middle of the disassembly. Widen the disassembly to see more of long names; a name still cut short shows in full when you hover over it. Widen the memory panel to show 16, 32 or more bytes a row, each row starting on a multiple of its width; going to an address outlines its byte within its row. While stopped in the debugger, click the screen to open the memory panel at the byte drawn there, in the RAM it is drawn from (the cursor is a crosshair while this works): on a Master showing its shadow screen, the panel switches to shadow RAM. The mouse wheel scrolls both the disassembly and the memory view. Clicking an address that an instruction reads or writes shows it in the memory view. The "Go to" box in the disassembly's and memory's title bars goes to an address, typed in hex (`1900`, `$1900`, `&1900` or `0x1900`) or as a name the debugger shows. While the machine is stopped, values that changed since it last stopped are highlighted, in memory, the registers and the device panels; while it runs, the panels mark what changed since the previous frame.

While stopped in the debugger, click a byte in the memory panel to edit it: type two hex digits, then Tab to write it and move to the next byte (Shift-Tab, the one before), Enter to write it and finish, or Escape to leave it as it was. A byte left unchanged is not written. The write is the CPU's own, so writing a hardware register has its usual effects, and a ROM byte keeps its value, as on the machine. The memory panel's Save button saves a range to a file: From and To (inclusive) take an address or a name, as Go to does, and start as the rows on show.

The memory and disassembly panels each have a picker after the title choosing which bank they show where the paging has a choice: "paged" (as the CPU sees it now), any sideways bank, and on a Master ANDY at &8000 to &8FFF, or main or shadow RAM at &3000 to &7FFF. Go to sets the same thing with a bank-qualified address, as `4:8000` or `` 8000`4 `` for bank 4, with `s`, `m` and `n` for shadow, main and ANDY; names work too (`4:entry`). A plain Go to keeps the panel's view.

An operand that addresses a hardware register in SHEILA (&FE00 to &FEFF) keeps its address and is followed by the register's name, as in `STA $fe40 ; SysVIA.ORB`, for the machine's model and fittings.

Where jsbeeb has names for the code that's loaded, the disassembly shows them for the addresses it knows, and a line under the disassembly and memory panels credits where the names came from. The names come from the symbol sets in [beeb-meta-data](https://github.com/mattgodbolt/beeb-meta-data), published at `https://bbc.xania.org/meta/symbols/`; a set is used when the bytes in memory match it. There are sets for the BBC B's MOS 1.20 (UK, US and German), BBC BASIC II, DFS 2.26, Acorn's network filing systems and a number of games, but none yet for the Master's MOS or its BASIC.

You can add your own names from a label file, by dropping it on any debugger panel or the watch panel, or with `labels=<url>` in the URL (the URL must allow cross-site requests). jsbeeb reads three formats:

* BeebAsm: the `-d` or `-dd` dump written with `-labels <file>`, as `[{'start':6400L,...}]`.
* VICE: `save_labels` output, `al C:1900 .start` (cc65's `-Ln` output, `al 001900 .start`, works too).
* b-em: `name=$1900`, with `&1900`, bare hex, or `F:8000` for ROM bank F.

A line under the disassembly lists the loaded files, each with a menu tying its names for &8000 to &BFFF to one sideways bank (they then show only while that bank is paged in) and a × to forget it; `labels.N=<url>` ties a URL's file to bank N. A file's names win over the symbol sets'. Dropping a file with the same name again replaces it, keeping its bank, which suits re-dropping after each build. Dropped files last until the page is reloaded; the URL is the way to keep one.

CPU breakpoints can be toggled by clicking in the margin of the disassembly; a dot shows wherever one would stop, including one pinned to a sideways bank while that bank is shown. The **Breakpoints** panel (Debug menu, or *breakpoints* under the disassembly) lists every breakpoint, however it was set, to enable, edit, show or remove. Add one by address, range (`&3000-&7FFF`), label or SHEILA register (`SysVIA.ORB`), as an execute, read, write or access (read or write) breakpoint; reads include fetching instructions. Each can carry a condition, a hit count (it acts on that hit and every one after), a sideways bank, and an action: stop, or log the hit and run on. Breakpoints are remembered between visits.

A condition can use the registers `A X Y S P`, `PC` (the instruction making the access), the flags `C Z I D V N` (1 or 0), `value` (the byte read or written, or the opcode for an execute breakpoint), `old` (the byte a write replaces) and `?addr` to read memory. BBC BASIC's `= <> AND OR EOR NOT` and C's `== != && || ! & | ^` both work, with numbers in decimal or hex marked `&`, `$` or `0x`. True is -1 as in BASIC, but `NOT` is logical, and comparisons bind tighter than `AND`, so testing a bit takes brackets: `(A AND 8) = 8`.

When the machine stops in a tight loop waiting on something, a line under the debugger toolbar says where the loop is and which addresses it polls (`SysVIA.IFR ($fe4d)`, say), with a button to open the panel of each device it polls. A delay loop, or one doing real work, shows nothing.

A watch can stop the machine too: its **brk** control, beside its format, offers off, "on change", or a condition such as `42`, `!= $20` or `> &7f` (a bare value means `=`; `==`, `<`, `<=`, `>` and `>=` also work; numbers are decimal unless marked hex with `$`, `&` or `0x`). When a CPU write changes the watched value, and makes it match the condition if there is one, the machine stops after that instruction with the watch highlighted. On a hardware register every CPU write to it stops (testing the condition against the byte written), but changes the device makes itself never do. A watch's break is one of the CPU's breakpoints, so it shows in the Breakpoints panel too, and is set and cleared from the watch.

The rewind panel's thumbnails and previews run past breakpoints and watches, so they always show a whole frame.

The console surface
-------------------

jsbeeb puts a small set of names on `window` for use from the browser's JavaScript console. This is a deliberate, supported surface (kept in `src/web/console-surface.js`):

* `processor` - the 6502 itself. Registers as `processor.a`, `x`, `y`, `s`, `pc`; memory via `readmem`/`writemem` (and `peekmem`); the debug hooks, `dumpTrace()` and `disassembler` described below.
* `video` - the video ULA and CRTC internals.
* `soundChip` - the sound chip internals.
* `go()` - resume emulation, leaving the debugger if it is open.
* `stop(debug)` - pause emulation, as Alt-P does (`g` then resumes and `n` runs one frame); `stop(true)` drops into the debugger at the current PC instead.
* `hd(start, end)` - print a hex dump of memory from `start` up to (not including) `end`, e.g. `hd(0x400, 0x500)`. It reads with `readmem`, so see the note below before dumping the I/O area (&FC00-&FEFF).
* `m7dump()` - print the MODE 7 screen RAM (&7C00-&7FE7) as text.
* `benchmarkCpu(cycles)` / `benchmarkVideo(cycles)` - run the CPU or video emulation flat out for `cycles` cycles (default ten million) and report the achieved virtual MHz.
* `profileCpu(cycles)` / `profileVideo(cycles)` - the same, wrapped in `console.profile()` so the browser's profiler captures the run.

Advanced
--------

To script breakpoints, or to instrument memory reads and writes, bring up the Javascript console. You can do this from the browser's menu, or by pressing the hotkey associated with it (`ctrl-shift-J` in Chrome). While the emulator is running jsbeeb takes every keypress for the BBC, `ctrl-shift-J`, `ctrl-shift-I` and `F12` (BREAK) included, so pause it first (Alt-S or Alt-P): once it is paused the keys go to the browser as usual.

In the Javascript console, most interaction is via the `processor` object. It has `readmem` and `writemem` functions which read and write the BBC memory map.
```javascript
processor.readmem(0x2b99)
255
processor.writemem(0x2b99,0)
undefined
```

`readmem` is a read by the CPU: it runs the `debugRead` hooks below, and reading a hardware register in the I/O area can change it (reading a VIA's data register clears its interrupt flags, for example). `processor.peekmem(addr)` reads the same memory map without either; hardware it can't read without side effects shows as &FF.

`processor.breakpoints` is the same model the Breakpoints panel shows. `processor.breakpoints.add({kind: "write", start: 0xfe40})` sets a breakpoint and returns its id; `add({kind: "execute", start: 0x8000, end: 0x80ff, bank: 12, condition: "A = &0D AND ?&70 <> 0", hitCount: 3, action: "log"})` shows the rest of what one can say. `list()`, `get(id)`, `update(id, changes)`, `remove(id)`, `clear()` and `resetHits()` manage them, and a `log` breakpoint prints each hit to the console. The raw hooks below remain for anything a condition can't say.

For that, there are `processor.debugInstruction`, `processor.debugRead` and `processor.debugWrite` hooks. To add a hook you supply a function which is run on every instruction, or read, or write respectively. It may then choose to stop the emulation on a breakpoint, or simply just print something out. You `add` the function to the relevant debug hook, and if it returns `true`, a breakpoint is entered.

The instruction hook gets the program counter and the opcode about to run, the read hook gets the address (and the value read, except that zero page and stack reads pass 0 there for now: [#1399](https://github.com/mattgodbolt/jsbeeb/issues/1399)), and the write hook gets the address and the value to be written. The CPU registers are available as `processor.a` etc.

A very simple example to breakpoint on any instruction executing at $e00 with an accumulator of 12 (will break due to the `return true`)

```javascript
processor.debugInstruction.add((pc) => pc === 0xe00 && processor.a === 12);
```

Or how about instrumenting every write to MODE 7 memory?
```javascript
processor.debugWrite.add((addr, val) => {
    if (addr >= 0x7c00 && addr < 0x8000)
        console.log(`Wrote ${val} to screen RAM at pc=${processor.pc.toString(16)}`);
});
```

`add` returns the handler with a `remove` attached, so to take a single hook off again:
```javascript
const hook = processor.debugInstruction.add((pc) => pc === 0xe00);
// later...
hook.remove();
```
or `processor.debugInstruction.clear()` removes every handler on that hook.

Also of use is a debug function on the processor `processor.dumpTrace()` which prints the last 256 instructions with the A, X and Y registers (`processor.dumpTrace(20)` prints the last 20). Instructions are only recorded while a debug hook is attached (a breakpoint counts) or `processor.forceTracing` is `true`; the rest of the time the CPU runs on a faster path that keeps no history, so set `processor.forceTracing = true` before running the code you want to trace.
```javascript
processor.dumpTrace()
26be EOR ($86),Y ; $ 04 01 05
26c0 STA ($86),Y ; $ 04 01 05
26c2 DEY             04 01 04
26c3 BPL $26b9       04 01 04
26b9 LDA $2058,Y     2c 01 04
...
```

The disassembler is available too: `processor.disassembler.disassemble(addr, true)` returns an array whose first two elements are the instruction text at `addr` and the address of the next instruction. Without the `true` the text comes back as the debugger's HTML.

As the console is a full JavaScript REPL, new variables and functions can be declared and used to work with the jsbeeb objects. This counts how often each instruction executes, without breaking into the debugger:
```javascript
const counts = new Uint32Array(65536);
processor.debugInstruction.add((pc) => { counts[pc]++; });
```
After the code you are interested in has run for a while, print the hot instructions in a range:
```javascript
for (let addr = 0x2600; addr < 0x2b00; ++addr) {
    if (!counts[addr]) continue;
    const [dis] = processor.disassembler.disassemble(addr, true);
    console.log(addr.toString(16).padStart(4, "0"), dis, counts[addr]);
}
```
