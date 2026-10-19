jsbeeb features a simple debugger.

Bring up the debugger with Alt-S (⌥S on a Mac) or the pause button on the top bar; Alt-S again leaves it and resumes.

Once in the debugger the following keys are active:
* `g` - resume normal running
* `n` - single step to the next instruction
* `m` - step "over" that is, single step but don't follow JSRs
* `o` - step "out" that is, run until an RTS
* `j` / `k` - scroll up and down in the disassembler view
* `u` / `i` - scroll up and down in the memory view. Hold shift to scroll faster
* `b` - go "back" in the disassembler stack. clicking the blue highlighted addresses takes you to the destination of JSR etc. 'b' pops back to where you were disassembling before.
* `t` - toggle breakpoint on the current instruction (also you can click in the margin)

CPU breakpoints can be toggled by clicking in the margin of the disassembly. Memory watches and more sophisticated breakpoints are also supported, but require some JavaScript.

The console surface
-------------------

jsbeeb puts a small set of names on `window` for use from the browser's JavaScript console. This is a deliberate, supported surface (kept in `src/web/console-surface.js`):

* `processor` - the 6502 itself. Registers as `processor.a`, `x`, `y`, `s`, `pc`; memory via `readmem`/`writemem`; the debug hooks, `dumpTrace()` and `disassembler` described below.
* `video` - the video ULA and CRTC internals.
* `soundChip` - the sound chip internals.
* `go()` - resume emulation, leaving the debugger if it is open.
* `stop(debug)` - pause emulation, as Alt-P does (`g` then resumes and `n` runs one frame); `stop(true)` drops into the debugger at the current PC instead.
* `hd(start, end)` - print a hex dump of memory from `start` up to (not including) `end`, e.g. `hd(0x400, 0x500)`.
* `m7dump()` - print the MODE 7 screen RAM (&7C00-&7FE7) as text.
* `benchmarkCpu(cycles)` / `benchmarkVideo(cycles)` - run the CPU or video emulation flat out for `cycles` cycles (default ten million) and report the achieved virtual MHz.
* `profileCpu(cycles)` / `profileVideo(cycles)` - the same, wrapped in `console.profile()` so the browser's profiler captures the run.

Advanced
--------

To set conditional breakpoints, or to instrument memory reads and writes, bring up the Javascript console. You can do this from the Chrome/Firefox menu, or by pressing the hotkey associated with it. In Chrome it's `ctrl-shift-J` but note you must already be in the debugger (`ctrl-HOME`) else jsbeeb will interpret the `ctrl-shift-J` as a BBC keypress.

In the Javascript console, most interaction is via the `processor` object. It has `readmem` and `writemem` functions which read and write the BBC memory map.
```javascript
processor.readmem(0x2b99)
255
processor.writemem(0x2b99,0)
undefined
```

To set breakpoints, there are `processor.debugInstruction`, `processor.debugRead` and `processor.debugWrite` hooks. To add a hook you supply a function which is run on every instruction, or read, or write respectively. It may then choose to stop the emulation on a breakpoint, or simply just print something out. You `add` the function to the relevant debug hook, and if it returns `true`, a breakpoint is entered.

The instruction hook gets the program counter as a parameter, the read gets the address, and the write gets the address and value to be written. The CPU registers are available as `processor.a` etc.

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

Also of use is a debug function on the processor `processor.dumpTrace()` which prints the last 256 instructions with the A, X and Y registers.
```javascript
processor.dumpTrace()
26be EOR ($86),Y ; $ 04 01 05
26c0 STA ($86),Y ; $ 04 01 05
26c2 DEY             04 01 04
26c3 BPL $26b9       04 01 04
26b9 LDA $2058,Y     2c 01 04
...
```

The disassembler is available too: `processor.disassembler.disassemble(addr, true)` returns a two-element array of the instruction text at `addr` and the address of the next instruction.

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
