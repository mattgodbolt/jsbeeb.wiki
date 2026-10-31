Poking at jsbeeb from the browser's JavaScript console: the names it puts on `window` for you, and scripting breakpoints and hooks on the CPU. Back to the [[Debugger]] overview; the [[Breakpoints panel|Debugger breakpoints and watches]] covers what can be done without typing any JavaScript.

The console surface
-------------------

jsbeeb puts a small set of names on `window` for use from the browser's JavaScript console. This is a deliberate, supported surface (kept in `src/web/console-surface.js`, and this list is its contract):

* `processor` - the 6502 itself. Registers as `processor.a`, `x`, `y`, `s`, `pc`; memory via `readmem`/`writemem` (and `peekmem`); `breakpoints`, the debug hooks, `dumpTrace()` and `disassembler`, described below.
* `video` - the video ULA and CRTC internals.
* `soundChip` - the sound chip internals.
* `go()` - resume emulation, leaving the debugger if it is open.
* `stop(debug)` - pause emulation, as Alt-P does (`g` then resumes and `n` runs one frame); `stop(true)` drops into the debugger at the current PC instead.
* `whoWrote(address)` - stop in the debugger and find what last wrote the byte at `address`, as [Who wrote this?](Debugger#who-wrote-this-byte) does from the memory panel, showing the answer in a notice. It returns a promise of `{ write, searched, stoppedBy }`: `write` is `{ pc, cycle, value }` (`pc` null for an edit in the memory panel) or null if nothing wrote it in the `searched` cycles back, and `stoppedBy` names what the search could not go back past, if anything; or `{ refusal }` saying why it could not search; or null if a later search ended it.
* `hd(start, end)` - print a hex dump of memory from `start` up to (not including) `end`, e.g. `hd(0x400, 0x500)`. It reads with `peekmem`, so dumping the I/O area changes nothing and hits no read breakpoint; hardware it can't read without side effects shows as &FF.
* `m7dump()` - print the MODE 7 screen RAM (&7C00-&7FE7) as text.
* `benchmarkCpu(cycles)` / `benchmarkVideo(cycles)` - run the CPU or video emulation flat out for `cycles` cycles (default ten million) and print how long it took and the virtual MHz achieved.
* `profileCpu(cycles)` / `profileVideo(cycles)` - the same, wrapped in `console.profile()` so the browser's profiler captures the run.

The benchmark and profile calls run a moment after you call them, rather than straight away, which keeps Firefox's console happy; their results turn up in the console, not as a return value.

Advanced
--------

To script breakpoints, or to instrument memory reads and writes, bring up the JavaScript console. You can do this from the browser's menu, or by pressing the hotkey associated with it (`ctrl-shift-J` in Chrome). While the emulator is running jsbeeb takes every keypress for the BBC, `ctrl-shift-J`, `ctrl-shift-I` and `F12` (BREAK) included, so pause it first (Alt-S or Alt-P): once it is paused the keys go to the browser as usual. In the [[Desktop app]] the developer tools are on the View menu.

In the JavaScript console, most interaction is via the `processor` object. It has `readmem` and `writemem` functions which read and write the BBC memory map.
```javascript
processor.readmem(0x2b99)
255
processor.writemem(0x2b99,0)
undefined
```

`readmem` is a read by the CPU: it runs the `debugRead` hooks below, and reading a hardware register in the I/O area can change it (reading a VIA's data register clears its interrupt flags, for example). `processor.peekmem(addr)` reads the same memory map without either; hardware it can't read without side effects shows as &FF.

### Breakpoints

`processor.breakpoints` is the same model the Breakpoints panel shows, so anything set here shows there, and the other way round.

```javascript
processor.breakpoints.add({kind: "write", start: 0xfe40})
```
sets a breakpoint and returns its id. The rest of what one can say:

```javascript
processor.breakpoints.add({
    kind: "execute", start: 0x8000, end: 0x80ff, bank: 12,
    condition: "A = &0D AND ?&70 <> 0", hitCount: 3, action: "log", label: "my loop",
})
```

* `kind` is `"execute"`, `"read"`, `"write"` or `"access"` (read or write), each with a `start` and optionally an `end`.
* The special stops are kinds with no address: `"brk"`, `"undocumented"`, `"irq"`, `"nmi"` and `"vsync"`, and `"line"` with a `line: 100` for a raster line.
* `bank`, `condition`, `hitCount`, `action` (`"stop"` or `"log"`), `enabled` and `label` are all optional, and mean what they do in the panel; a `label` is the name the panel shows.

`list()`, `get(id)`, `update(id, changes)`, `remove(id)`, `clear()` and `resetHits()` manage them; `add` and `update` throw, saying why, if they can't make sense of what you gave them. `onHit(listener)` calls `listener(hit)` with each hit that stops or logs (its `id`, `kind`, `address`, `pc`, `value`, `old` and so on), and returns a function that stops it. A `log` breakpoint prints each hit to the console.

The raw hooks below remain for anything a condition can't say.

### Debug hooks

There are `processor.debugInstruction`, `processor.debugRead`, `processor.debugWrite` and `processor.debugInterrupt` hooks. To add a hook you supply a function which is run on every instruction, read, write or interrupt respectively. It may then choose to stop the emulation, or simply print something out. You `add` the function to the relevant debug hook, and if it returns `true`, the machine stops in the debugger.

The functions get:

| Hook | Arguments |
|---|---|
| `debugInstruction` | the program counter and the opcode about to run |
| `debugRead` | the address and the value read |
| `debugWrite` | the address and the value about to be written |
| `debugInterrupt` | `"irq"` or `"nmi"`, and the address the interrupt will return to; it runs as the CPU takes it, with `processor.pc` already at the handler |

The CPU registers are available as `processor.a` and so on.

A very simple example to stop on any instruction executing at $e00 with an accumulator of 12:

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
or `processor.debugInstruction.clear()` removes every handler on that hook. Bear in mind that any hook at all sends the CPU down its slower path, so take them off when you're done.

### Tracing and disassembling

`processor.dumpTrace()` prints the last 256 instructions with the A, X and Y registers (`processor.dumpTrace(20)` prints the last 20). Instructions are only recorded while a debug hook is attached (a breakpoint counts) or `processor.forceTracing` is `true`; the rest of the time the CPU runs on a faster path that keeps no history, so set `processor.forceTracing = true` before running the code you want to trace.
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

As the console is a full JavaScript REPL, new variables and functions can be declared and used to work with the jsbeeb objects. This counts how often each instruction executes, without stopping the machine:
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
