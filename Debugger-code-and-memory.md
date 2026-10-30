The debugger's own panels: the disassembly, the memory view and the registers. Getting into the debugger, and the keys for stepping, are on the [[Debugger]] overview.

## Sizing the views

The disassembly and memory panels show as many lines as fit: drag a panel taller or shorter to see more or fewer. The program counter, or the instruction you moved to, sits in the middle of the disassembly. Widen the disassembly to see more of long names; a name still cut short shows in full when you hover over it. Widen the memory panel to show 16, 32 or more bytes a row, each row starting on a multiple of its width.

The mouse wheel scrolls both the disassembly and the memory view.

## Going to an address

The "Go to" box in the disassembly's and memory's title bars goes to an address, typed in hex (`1900`, `$1900`, `&1900` or `0x1900`) or as a name the debugger shows (see [[Debugger labels and symbols]]). In the memory panel, going to an address outlines its byte within its row.

Clicking an address that an instruction reads or writes shows it in the memory view. Clicking the blue highlighted addresses in the disassembly takes you to the destination of a JSR and the like, and `b` comes back again.

Right-click an address in either panel for a menu that adds a watch on it; see [[Debugger breakpoints and watches]].

## Clicking the screen

While stopped in the debugger, click the screen to open the memory panel at the byte drawn there, in the RAM it is drawn from (the cursor is a crosshair while this works). On a Master showing its shadow screen, the panel switches to shadow RAM.

## Editing and saving memory

While stopped in the debugger, click a byte in the memory panel to edit it: type two hex digits, then Tab to write it and move to the next byte (Shift-Tab, the one before), Enter to write it and finish, or Escape to leave it as it was. A byte left unchanged is not written.

The write is the CPU's own, so writing a hardware register has its usual effects, and a ROM byte keeps its value, as on the machine. No cheating, then.

The memory panel's Save button saves a range to a file: From and To (inclusive) take an address or a name, as Go to does, and start as the rows on show.

## Sideways banks and shadow RAM

The memory and disassembly panels each have a picker after the title choosing which bank they show where the paging has a choice: "paged" (as the CPU sees it now), any sideways bank, and on a Master ANDY at &8000 to &8FFF, or main or shadow RAM at &3000 to &7FFF.

Go to sets the same thing with a bank-qualified address, as `4:8000` or `` 8000`4 `` for bank 4, with `s`, `m` and `n` for shadow, main and ANDY; names work too (`4:entry`). A plain Go to keeps the panel's view.

The [[Paging and ROMs panel|Debugger device panels]] can also take you to a bank: click a socket there.

## Hardware registers in the disassembly

An operand that addresses a hardware register in SHEILA (&FE00 to &FEFF) keeps its address and is followed by the register's name, as in `STA $fe40 ; SysVIA.ORB`, for the machine's model and fittings.

## The registers panel

Alongside the registers, the stack and a cycle count, the registers panel shows a stopwatch, counting cycles since its reset button was pressed (a snapshot load or the rewind panel blanks it until the next reset).

It also shows where the beam is: the TV line and the cycle within the frame, counted from the start of vsync, and on machines with a 6845 its character row, scanline and column. A box in its title bar runs the machine to the start of that TV line; asking for the line the beam is on now runs to it in the next frame.
