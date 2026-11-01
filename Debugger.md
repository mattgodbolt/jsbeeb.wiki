jsbeeb has a debugger built in. It started out as a simple one, and has since picked up rather a lot of panels, so this page is the way in and the details live on the pages below.

## Contents

* [[Debugger code and memory]] - the disassembly, memory and registers panels: going to an address, editing bytes, sideways banks, the stopwatch and the beam
* [[Debugger breakpoints and watches]] - the Breakpoints panel, conditions, special stops, watches that stop the machine, and tight loops
* [[Debugger device panels]] - the VIAs, CRTC, sound chip, video ULA, disc controller, paging and ROMs decoded, the disc surface, and BASIC
* [[Debugger labels and symbols]] - where the names in the disassembly come from, and adding your own from a label file
* [[Debugger console]] - the names jsbeeb puts on `window` for the browser's JavaScript console, and scripting breakpoints and debug hooks from there

## Getting in and out

| To | Do |
|---|---|
| stop in the debugger | Alt-S (⌥S on a Mac), the pause button on the top bar, or Debug > Enter the debugger |
| resume and put the panels away | Alt-S again, or Debug > Leave the debugger |
| resume and keep the panels open | `g`, or the play button (on the top bar or the debugger toolbar) |
| show or hide the panels, leaving the machine be | Alt-D, or Debug > Show the debug panels |
| pause without the debugger | Alt-P; then `g` resumes and `n` runs one frame |

Entering the debugger opens the panels you had open last time, or the toolbar, disassembly, registers and memory if this is your first go. The toolbar always comes along, as it has the buttons. While the on-screen keyboard is showing, entering the debugger opens nothing, so as not to bury it; the Debug menu and Alt-D still work.

The desktop app has the same Debug menu; see [[Desktop app]].

## The panels and the Debug menu

The debugger is a set of floating panels. Each can be opened and closed from the Debug menu (ticked while open), moved and resized, and jsbeeb remembers where you put them. The menu lists them in three groups, each in alphabetical order:

| Group | Panels |
|---|---|
| CPU | [Breakpoints](Debugger-breakpoints-and-watches#the-breakpoints-panel), Debugger toolbar, [Disassembly, Memory, Registers](Debugger-code-and-memory), [Watches](Debugger-breakpoints-and-watches#watches) |
| Hardware | 6845 CRTC, Disc controller, Disc surface, Paging and ROMs, Sound chip, System VIA, User VIA, Video ULA: see [[Debugger device panels]] |
| Software | [BASIC](Debugger-device-panels#basic) |

The Atom gets the CPU group, the Disc controller and the Disc surface; the rest are BBC chips it never had.

Alt-S and Alt-D show and hide every panel at once, except Watches and Disc surface, which stay as you left them. That way a watch can keep an eye on things while you play.

While the machine is stopped, values that changed since it last stopped are highlighted in memory, the registers and the device panels; while it runs, the panels mark what changed since the previous frame.

The toolbar has Run, Stop, Back, Back over, Back out, Run back, Step, Step over, Step out, Run to cursor and VSync buttons, which do what the keys below do. When the machine stops in a tight loop, a line under the toolbar says so; see [tight loops](Debugger-breakpoints-and-watches#tight-loops).

## Keys

While the machine runs, every key goes to the BBC. Once it is stopped (paused or in the debugger), the panels' keys work, each while its panel is open. If two open panels offer the same key, the one in front gets it. Each panel lists its keys along its bottom, and Help's *Paused or debugging* tab lists the lot, made from the same tables the panels use.

In the debugger (the toolbar's keys):

| Key | Does |
|---|---|
| `g` | resume running |
| `G` | run back to the previous breakpoint or watch hit (see [stepping back](#stepping-back)) |
| `n` | step one instruction |
| `N` | advance the CPU by one clock cycle (see below) |
| `p` | step back one instruction (see [stepping back](#stepping-back)) |
| `P` | step back "over": to before the JSR (or the instruction an interrupt came after) that the instruction before returned from; otherwise as `p` |
| `m` | step "over": don't follow a JSR; on a branch back to an earlier instruction, run until the loop exits |
| `o` | step "out": run until the current subroutine or interrupt handler returns (RTS or RTI) |
| `O` | step back "out": to the JSR or BRK that entered the current routine, or for an interrupt handler the instruction the interrupt came after |
| `v` | run to the start of the next vsync |

In the disassembly:

| Key | Does |
|---|---|
| `c` | run to the highlighted instruction |
| `j` / `k` | move the highlight down / up one instruction |
| `b` | go "back": after clicking a blue jump target (the destination of a JSR and the like), `b` returns to where you were |
| `t` | set or clear a breakpoint on the highlighted instruction (clicking in the margin does the same) |

In the memory panel:

| Key | Does |
|---|---|
| `u` / `i` | forward / back one row |
| `U` / `I` | forward / back eight rows |

In the BASIC panel (in the debugger, while BASIC is running):

| Key | Does |
|---|---|
| `s` | run to BASIC's next statement |

In a plain pause:

| Key | Does |
|---|---|
| `g` | resume |
| `n` | run one frame |

The disassembly's and memory's keys work in a plain pause too, and `c` from a pause drops into the debugger first.

`N` is rather more literal than it looks. An instruction only runs once enough presses have added up its cycles, so most presses do nothing. Straight after a breakpoint, though, it runs out the rest of the time slice the breakpoint interrupted, which can be tens of thousands of instructions ([#1062](https://github.com/mattgodbolt/jsbeeb/issues/1062)). Use `n` to step.

`m`, `o`, `c`, `v`, BASIC's `s` and the run-to boxes run the machine until they get where they are going, however long that takes. If it takes more than a fiftieth of a second the machine is shown running, so you can type to it while you wait. A dialog or switching tabs only delays them. A breakpoint or watch, Alt-S, a pause, a reset, loading a state or opening the rewind panel ends them.

## Stepping back

`p`, `P`, `O` and `G` take the machine back as if it had stopped there, with every panel showing the machine as it was. jsbeeb keeps a snapshot of the machine every frame (the last few) and every second (the last thirty, the same ones the rewind panel shows), and a log of what went into the machine since the oldest of them: keys, BREAK, the joystick FIRE buttons, a soft reset, bytes edited in the memory panel, and what the machine read from the analogue port, the touchscreen and the Master's clock. A step back puts the machine back to the newest snapshot from before where it is going and runs it forward to there, putting each of those back where it went in. It checks the run arrives at exactly the machine it started from, and if it does not, leaves the machine where it was and says so.

From a frame snapshot a step back takes a few milliseconds; one that has to go back to a once-a-second snapshot takes a few hundred.

Stepping back forgets what came after where it lands, a byte edited there included, and the rewind panel's snapshots from after it: carry on from there and the machine makes a new future, with whatever you do now.

The buttons are greyed, with the reason in their tooltip, and `p` says why, when a step back cannot be done:

- There is nothing to go back to yet: just after the page starts, a reset, loading a state, rewinding, or joining a shared session, until the machine has run for a frame.
- Something went in that cannot be put back: a disc or tape being changed, a write to a disc, the cassette motor (on the Atom, PLAY) starting or stopping, a write to the Master's CMOS or the Atom's MMC card, keys typed in by a paste or an autotype, a `patch` or BASIC program from the URL going in, or a shared session starting or ending.
- The machine is in a shared session, where stepping back would leave everyone else behind; Econet is fitted; or the cassette motor is running.

What the host holds when you step back (keys, joystick FIRE, BREAK) stays held where the machine lands. `P` looks back up to two seconds for the call it is to land on.

`O` lands on the latest JSR, BRK or instruction an interrupt came after whose stack is shallower than everywhere since, so one `n` from there enters the routine again. `G` lands where a run forward would have stopped at the newest breakpoint or watch hit before now: before an execute breakpoint's instruction, after the instruction that made a watched access, or at the start of the handler for an IRQ or NMI breakpoint; `g` from there runs on without stopping at the same breakpoint again. A breakpoint's hit count is not applied backwards, and breakpoints set only to log are left out. Both look back through the whole history if need be, which can take a few seconds; the page keeps going meanwhile, and stepping or running the machine ends the search. When they find nothing, they say how far back they looked and what stopped them.

## Who wrote this byte?

While the machine is stopped, right-click a byte in the memory panel (or an address in the disassembly) and pick **Who wrote this?**. jsbeeb replays the same history step back uses, newest stretch first, watching for writes to that byte, and stops at the first stretch with one: the last write in it is the answer. A notice gives the instruction that wrote it, the value, the cycle (as the Registers panel counts them) and how long ago, with a **Step back to it** button that lands on that instruction, about to run, as long as the machine has not moved on since the search (otherwise search again). A byte last written by an edit in the memory panel says so.

It looks for the byte as the CPU pages it now: on a Master, a write that went to shadow RAM is not one to the main RAM at the same address, and the other way round. A device register counts any write to its address; ROM, which a write leaves alone, is refused straight away.

When nothing wrote the byte, the notice says how far back it looked: as far as the history goes (about thirty seconds), or up to something no replay can cross, which it names, as step back does. A search that goes back a long way takes a few seconds; the page keeps going meanwhile, and stepping or running the machine ends the search.

On a machine with a second processor, only the BBC's own memory is searched: a write the parasite made to its own memory is not found.

## Looking for something that used to be here?

This page used to hold everything in one long scroll. Old links to its two sections still land here, so:

### The console surface

`processor`, `video`, `soundChip`, `go()`, `stop()`, `whoWrote()`, `hd()`, `m7dump()` and the benchmark and profile calls are on [Debugger console](Debugger-console#the-console-surface).

### Advanced

Scripting breakpoints, the `debugInstruction`, `debugRead`, `debugWrite` and `debugInterrupt` hooks, `dumpTrace()` and the disassembler from the JavaScript console are on [Debugger console](Debugger-console#advanced).
