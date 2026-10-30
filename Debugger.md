jsbeeb features a simple debugger. It has picked up a fair few panels since that sentence was first written, so this page is now the way in, and the details live on the pages below.

## Contents

* [[Debugger code and memory]] - the disassembly, memory and registers panels: stepping, going to an address, editing bytes, sideways banks, the stopwatch and the beam
* [[Debugger breakpoints and watches]] - the Breakpoints panel, conditions, watches that stop the machine, and tight loops
* [[Debugger device panels]] - the VIAs, CRTC, sound chip, video ULA, disc controller, paging and ROMs decoded, the disc surface, and BASIC
* [[Debugger labels and symbols]] - where the names in the disassembly come from, and adding your own from a label file
* [[Debugger console]] - the names jsbeeb puts on `window` for the browser's JavaScript console, and scripting breakpoints and debug hooks from there

## Getting in and out

Bring up the debugger with Alt-S (⌥S on a Mac), the pause button on the top bar, or Debug > Enter the debugger. This stops the machine and opens the debugger's panels. Alt-S again resumes and closes them; `g` or the play button resumes and leaves them open, following the machine as it runs. Alt-D (or Debug > Show the debug panels) shows or hides the panels without stopping or starting the machine.

Alt-P is a plain pause, without the debugger: `g` resumes from there and `n` runs one frame.

## The panels and the Debug menu

The debugger is a set of floating panels: a toolbar with the run and step buttons, the disassembly, memory, and the registers (with the stack and a cycle count), plus as many of the others as you care to open. Each can be opened and closed from the Debug menu, moved and resized, and jsbeeb remembers where you put them. Alt-S and Alt-D show and hide them all together.

The Debug menu lists every panel in three groups, each in alphabetical order:

* CPU: the debugger's own panels (toolbar, [disassembly, memory and registers](Debugger-code-and-memory)), [Breakpoints](Debugger-breakpoints-and-watches#the-breakpoints-panel) and [Watches](Debugger-breakpoints-and-watches#watches).
* Hardware: the disc surface and the decoded device panels, on [[Debugger device panels]].
* Software: [BASIC](Debugger-device-panels#basic).

While the machine is stopped, values that changed since it last stopped are highlighted, in memory, the registers and the device panels; while it runs, the panels mark what changed since the previous frame.

## Keys

Keys belong to the panel that offers them, and work only while the machine is stopped; while it runs, every key goes to the BBC. If two open panels offer the same key, the one clicked last gets it. Help's *Paused or debugging* tab lists every key the debugger's windows answer, made from the same tables the windows use.

In the debugger:

| Key | Does |
|---|---|
| `g` | resume normal running |
| `n` | single step to the next instruction |
| `m` | step "over", that is, single step but don't follow JSRs; on a branch back to an earlier instruction, run until the loop exits |
| `o` | step "out", that is, run until the current subroutine or interrupt handler returns (RTS or RTI) |
| `v` | run to the start of the next vsync (also the VSync button on the toolbar) |
| `N` | advance the CPU by one clock cycle (see below) |

In the disassembly:

| Key | Does |
|---|---|
| `c` | run to the highlighted instruction |
| `j` / `k` | move the highlight down / up one instruction |
| `b` | go "back" in the disassembler stack. Clicking the blue highlighted addresses takes you to the destination of JSR etc. `b` pops back to where you were disassembling before. |
| `t` | toggle a breakpoint on the highlighted instruction (you can also click in the margin) |

In the memory view:

| Key | Does |
|---|---|
| `u` / `i` | move forward / back one row |
| `U` / `I` | move forward / back eight rows |

In the BASIC panel:

| Key | Does |
|---|---|
| `s` | run to BASIC's next statement |

`N` is rather more literal than it looks. An instruction only runs once enough presses have added up its cycles, so most presses do nothing. Straight after a breakpoint, though, it runs out the rest of the time slice the breakpoint interrupted, which can be tens of thousands of instructions ([#1062](https://github.com/mattgodbolt/jsbeeb/issues/1062)). Use `n` to step.

`m`, `o` and `c` run the machine until they get where they are going, however long that takes; if it takes more than a fiftieth of a second the machine is shown running, so you can type to it. A dialog or switching tabs only delays them. A breakpoint or watch, Alt-S, a pause, a reset, loading a state or opening the rewind panel ends them.

## Looking for something that used to be here?

This page used to hold everything in one long scroll. Old links to its two sections still land here, so:

### The console surface

`processor`, `video`, `soundChip`, `go()`, `stop()`, `hd()`, `m7dump()` and the benchmark and profile calls are on [Debugger console](Debugger-console#the-console-surface).

### Advanced

Scripting breakpoints, the `debugInstruction`, `debugRead` and `debugWrite` hooks, `dumpTrace()` and the disassembler from the JavaScript console are on [Debugger console](Debugger-console#advanced).
