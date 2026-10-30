The Debug menu's Hardware and Software groups: panels that show the machine's chips by what their registers mean, rather than as a row of hex bytes you then look up in the Advanced User Guide. Back to the [[Debugger]] overview.

Like the debugger's other panels, each is opened from the Debug menu, can be moved and resized, and shows and hides with Alt-S and Alt-D. While the machine is stopped, values that changed since it last stopped are highlighted; while it runs, the panels mark what changed since the previous frame.

## System VIA

The System VIA panel shows the system VIA's registers by name along with the keyboard matrix.

## User VIA

The User VIA panel shows:

* port A as the printer's data
* port B's user port lines, lit while high (each tooltip says whether the VIA drives or reads it)
* the PCR, with CA1 and CA2 as the printer's acknowledge and strobe and CB1 and CB2 on the user port
* the ACR, IFR and IER as named bits
* the timers, in cycles

## 6845 CRTC

The 6845 CRTC panel shows the CRTC's registers by meaning (timing, interlace, cursor, and the screen start and cursor as BBC addresses with the IC32 wrap) and its live character, scanline, row and address counters.

## Sound chip

The Sound chip panel (B and Master) shows the SN76489's registers decoded: each tone's frequency, nearest note and volume, the noise's mode and rate, and the latched register.

Its mute toggles silence a channel in what you hear without changing the emulated chip, and closing the panel lifts them. Handy for working out which channel is making that noise.

## Video ULA

The Video ULA panel (not on the Atom) shows the control register decoded (cursor segments, character clock, characters per line, teletext, flash) and the palette as the mode's logical colours, each with its swatch, name and the palette entries it selects. `mixed` marks a colour whose entries disagree, and the `entries` link in its heading switches to all sixteen entries as written.

With a VideoNuLA fitted it also shows NuLA's colours, flash flags and direct palette mode.

## Disc controller

The Disc controller panel shows the 8271 (B and Atom) or 1770 (Master, or a B fitted with one) decoded: the command and its parameters by meaning, the status and result bits, the controller's phase, the drive lines, and the drive, side and track under the head.

"Show the head on the disc" opens the [disc surface](#disc-surface) zoomed in on the head.

### Logging

The panel keeps a log of what the controller gets up to, with three toggles: **commands** spells out each command and its result (`read data, drive 0: track 3, sector 0, 8 × 256 bytes`, then `done: ok`), with the raw bytes alongside in a dimmer colour for those who think in hex; **state changes** follows the controller from state to state; and **drives** logs the motors, the head stepping, and the head hitting its end stop (the clang you may remember from real drives). Warnings, when the emulation sees a program do something odd to the controller, always show.

The toggles are remembered, so to log a boot, switch them on and press Break. The **filter** box shows only the lines that match, and **copy** puts them on the clipboard, which is the way to get a big log out for a proper grep.

## Disc surface

The Disc surface panel draws one side of one drive's disc as the physical platter, coloured either by raw pulse density or by what the decoder makes of each word, with the head drawn where it sits.

**Report** lists what is odd about the side shown: bad CRCs, sectors whose header claims another track, short or long tracks, odd sector counts and tracks with no sectors at all. Click a line to zoom to it. The drive bay in the media window has its own Report button that opens the same list, and under each drive it says whether the image reads as 40 or 80 track and why, plus anything peculiar about an HFE file.

## Paging and ROMs

The Paging and ROMs panel (not on the Atom) shows ROMSEL, on a Master ACCCON's bits, and each sideways socket with its ROM's title, sideways RAM or empty, the paged bank lit.

Click a socket to see that bank from &8000 in the disassembly (while stopped) or the memory panel; more on banks in [[Debugger code and memory]].

## BASIC

The BASIC panel, the one panel in the Software group, shows BBC BASIC as it runs a program, while BASIC is the language:

* PAGE, TOP, LOMEM and HIMEM
* the line being run, listed as `LIST` would, with the running statement highlighted
* the resident integers `@%` (in hex) and `A%` to `Z%`
* the variables, arrays among them
* the procedures and functions BASIC has found so far

Its "Run to line" box runs the machine until BASIC reaches that line, whether at its first statement or by arriving from elsewhere, as when a procedure defined on it is called. Step (or `s` while stopped in the debugger) runs to the program's next statement.

When something else is the language the panel says so and stays out of the way. With a second processor fitted, BASIC runs over there, and the panel says it cannot read that memory.
