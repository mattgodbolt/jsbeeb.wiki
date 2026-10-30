Everything jsbeeb can be told from its address, e.g. `https://bbc.xania.org/?model=Master&disc1=sth:Acornsoft/Elite.zip&autoboot`. The readme's [URL Parameters](https://github.com/mattgodbolt/jsbeeb#url-parameters) section has the longer explanations of some of these; this page lists them all.

How they are read:

* Parameters go after the `?`, separated by `&`. Anything after a `#` is read the same way.
* An on/off parameter is on when it is there at all (`&autoboot`), and off when it is missing or says `=false`.
* The page keeps its address up to date: loading a disc, or changing a setting in the Settings dialog or on the top bar, changes the URL, so copying or bookmarking it gets you back to the same machine. A file opened from your computer is never put in the URL.
* The keyboard layout, the display mode, the sound output, the speaker amount and the two afterglow settings are also remembered by the browser, and used when the URL doesn't give them. The other settings are only kept in the URL.

## The machine

* `model=X` - which machine. The names are:
  * `B-DFS1.2` - BBC B with 8271 and DFS 1.2 (the default)
  * `B` or `B-DFS0.9` - BBC B with 8271 and DFS 0.9
  * `B1770` - BBC B with 1770 and DFS; `B1770A` - the same with ADFS
  * `B-stock` - BBC B with no disc system
  * `B-US` - BBC B with the US MOS; `B-German` - with the German MOS
  * `Master` - BBC Master 128 with DFS; `MasterADFS` - with ADFS; `MasterANFS` - with ANFS
  * `Atom` - Acorn Atom with MMC; `Atom-Tape`, `Atom-Tape-FP` (with floating point) and `Atom-DOS`
  * The older `MasterTurbo`, `BMusic5000` and `BTeletext` still work: they mean `Master&coProcessor`, `B-DFS1.2&hasMusic5000` and `B-DFS1.2&hasTeletextAdaptor`.

  Names are case-insensitive. With no `model`, a site whose hostname starts `master` starts as a Master and one starting `atom` as an Atom.
* `coProcessor` - fit a second processor: the 6502 Second Processor (3MHz) on a B, the 65C102 Turbo (4MHz) on a Master.
* `tubeCpuMultiplier=X` - run the second processor `X` times as fast as the real one. Fractions are fine.
* `hasMusic5000` - fit a Music 5000 synthesiser.
* `hasTeletextAdaptor` - fit a teletext adaptor.
* `hasEconet` - fit Econet, with a file server. `stationId=N` sets this machine's station number (101 if not given).
* `hasVideoNula` - fit a VideoNuLA (4096-colour palette).
* `rom=X` - load the URL or path `X` as an extra ROM, in the highest sideways bank the machine leaves free. Give it more than once for more ROMs. A URL on another site must allow cross-site requests, `github:OWNER/REPO/PATH` loads one from a public GitHub repo, and a ZIP is searched for a `.rom` file.
* `rom.N=X` - load ROM `X`, as for `rom`, into sideways bank `N` (0 to 15, or A to F), e.g. `model=Master&rom.7=github:mattgodbolt/xmos/original.rom`. A bank holding sideways RAM takes it as RAM; one already holding a ROM stops the boot with an error saying what is there. The readme has the details.
* `cpuMultiplier=X` - run the CPU `X` times as fast as the rest of the machine. May be below one.
* `mouseJoystickEnabled` - the mouse's position over the screen is an analogue joystick (channels 0 and 1).
* `microphoneChannel=N` - feed the microphone into analogue channel `N` (0 to 3).
* `speechOutput` - speak what the machine sends to the RS-423 port (`*FX3,1` sends it there), using the browser's speech.

## Discs and tapes

* `disc1=X` - load disc `X` into drive 0. `disc=X` is an older spelling of the same thing.
* `disc2=X` - load disc `X` into drive 1.
* `tape=X` - load tape `X` into the cassette deck.
* `mmc=X` - load an MMC/SD card image (a ZIP) for the Atom.
* `drive0Tracks=40`, `80` or `auto` - set drive 0's 40/80 track switch; `drive1Tracks` the same for drive 1. `auto`, the default, follows whatever disc is loaded. The readme explains the choices.

A disc or tape `X` can be:

* a name, e.g. `elite.ssd`, for one in jsbeeb's own `discs` or `tapes` folder
* `sth:PATH` - from the Stairway to Hell archive, e.g. `sth:Acornsoft/Elite.zip`
* `hfe:NAME` - from the HFE archive of flux captures
* `bitshifters:NAME` - from [Bitshifters](https://bitshifters.github.io/), e.g. `bitshifters:bs-paradroid.ssd`
* `github:OWNER/REPO/PATH` - a file committed to a public GitHub repo, from its default branch; `github:OWNER/REPO@REF/PATH` from a branch, tag or commit, and `@~latest` from the repo's latest release. A file attached to a release (rather than committed) won't load.
* `local:NAME` - a disc kept in this browser, made blank if there isn't one by that name yet
* `gd:ID/NAME` - a disc on your Google Drive; it loads once you've connected Google Drive in the media window
* an `http://` or `https://` URL, from a site that allows cross-site requests
* `data:` followed by a base64-encoded ZIP of the image, or `b64data:` followed by a base64-encoded `.ssd`

A ZIP is opened, and the image inside it used. The media window writes these for you, so the easiest way to get one is to load the disc from there and copy the URL.

## Starting up

* `autoboot` - press SHIFT-BREAK, to boot the disc in drive 0. If the media window's list says that disc needs another machine (a Master, say), jsbeeb switches to it first, unless the URL gives a `model`.
* `autochain` - type `*TAPE` then `CH.""`, to run a tape.
* `autorun` - type `*TAPE` then `*/`, to run a tape; with `loadBasic`, type `RUN` instead.
* `autotype=TEXT` - type `TEXT`, URI-encoded (`%0a` for RETURN), e.g. `autotype=PRINT"Hello"%0a`.
* `loadBasic=X` - fetch the BASIC program at URL or path `X` as text, and put it in memory as if it had been typed in. See [[Loading a BASIC file in]].
* `embedBasic=TEXT` - the same, with the program itself in the URL, URI-encoded.
* `patch=P` - poke bytes into memory, optionally once the PC reaches an address; see the readme's [Patches](https://github.com/mattgodbolt/jsbeeb#patches).
* `about` - open the About dialog.

## Keys and joysticks

* `keyLayout=physical`, `natural` or `gaming` - the keyboard layout; see the readme's [Keyboard Layouts](https://github.com/mattgodbolt/jsbeeb#keyboard-layouts).
* `KEY.HOSTKEY=BBCKEY` - make a key on your keyboard press a BBC key, e.g. `KEY.ENTER=COPY`. See the readme's [Remapping Keys](https://github.com/mattgodbolt/jsbeeb#remapping-keys) for the key names.
* `GP.CONTROL=BBCKEY` - make a gamepad control press a BBC key, e.g. `GP.FIRE=COPY`. See the readme's [Joystick Support](https://github.com/mattgodbolt/jsbeeb#joystick-support). The older `UP=`, `DOWN=`, `LEFT=`, `RIGHT=` and `FIRE=` (in capitals) mean the same as `GP.UP=` and so on.
* `touchkeys` - offer the on-screen BBC keyboard, which otherwise appears only on a touch screen or in a narrow window (never on the Atom, nor with `embed`).

## Picture and sound

* `displayMode=rgb`, `pal` or `xbr` - an RGB monitor (the default), a PAL television, or a smoothing upscaler.
* `palPersistenceMs=N` / `rgbPersistenceMs=N` - the PAL and RGB displays' afterglow, in milliseconds (0 to 500).
* `embed` - drop the margins around the screen and most of the top bar's menus, and make the page's background transparent, for putting jsbeeb in an iframe on another site.
* `sbLeft=URL` / `sbRight=URL` / `sbBottom=URL` - pictures to put left of, right of and below the monitor.
* `audioOutput=speaker`, `board` or `off` - hear the sound chip through the board's output stage and the internal speaker (the default), through the output stage alone, as at its line output, or unfiltered.
* `speakerAmount=X` - how much of the speaker's character to apply, from 0 to 1.
* `noseek` - silence the disc drive noises.
* `fasttape` - run as fast as possible while the cassette motor is on.

## Shared sessions

* `server=ROOM` - host a [[shared session|Shared sessions]] in room `ROOM`.
* `client=ROOM` - join the session in room `ROOM`.
* `name=NAME` - what the others in the session see you as.

## For testing and debugging

* `benchmark=WORKLOAD` - time the emulator on one of its benchmark workloads instead of starting as usual; see the readme's URL Parameters section and [docs/benchmarking.md](https://github.com/mattgodbolt/jsbeeb/blob/main/docs/benchmarking.md).
* `audioDebug` - show a chart of the sound's lead over the emulator, and log the moments the sound stalled.
* `audioLatencyMs=N` - how far the sound runs behind the emulator, in milliseconds (20 if not given).
* `audiofilterfreq=HZ` / `audiofilterq=Q` - the board's output filter; `audiofilterfreq=0` turns the whole output path off.
* `videoCyclesBatch=N` - batch up `N` video cycles before running the video emulation. Anything above 0 is less accurate.
* `frameSkip=N` - put only one frame in `N` on the screen.
* `fakeVideo` - run without the video chip, to measure the rest of the machine.
* `glEnabled=false` - draw with a plain 2D canvas instead of WebGL.
* `lowLatency=false` - don't ask the browser for a low-latency canvas.
* `labels=URL` - names for the debugger from a BeebAsm, VICE or b-em label file, given more than once for more files; `labels.N=URL` ties a file's names to sideways bank `N`. See [[Debugger labels and symbols]].
