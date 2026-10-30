jsbeeb also comes as a desktop application, built with Electron. Packages for Debian/Ubuntu (`.deb`), Fedora/RHEL (`.rpm`) and a Windows installer are attached to each [GitHub release](https://github.com/mattgodbolt/jsbeeb/releases); the readme's [Running as a Desktop Application](https://github.com/mattgodbolt/jsbeeb#running-as-a-desktop-application) section says how to build your own.

It is the same emulator as the website, without the top bar: its menus do that job instead. The top bar's More menu has no counterpart, so there is no way to start or join a shared session, or to reach the Econet file server dialog.

## Starting it with a disc

```
jsbeeb [--noboot] [disc1] [disc2]
```

* `disc1` is a disc image to put in drive 0, and `disc2` one for drive 1.
* With a disc for drive 0 it boots it (SHIFT-BREAK), unless you give `--noboot`.
* `jsbeeb --help` lists these.

## What it remembers

The app remembers the settings you change and the discs and tape you load from its menus or the media window's list, and starts with them next time. Discs given on the command line take the place of the remembered ones.

## Menus

* **File**: **Load disc 0...** and **Load disc 1...** (`.ssd`, `.dsd` or a ZIP of one), **Discs and Tapes...** (the media window), **Load Tape from File...** (`.uef` or a ZIP of one), and Quit.
* **Edit**: Paste, which types the clipboard into the BBC.
* **View**: reload, the developer tools (for the [[Debugger console]]), zoom and full screen.
* **Machine**: **Settings...**, **Save State...** (Ctrl+S), **Load State...** (Ctrl+O), **Rewind...**, **Pause and Show Debugger**, **Resume**, **Soft Reset** and **Hard Reset**. See [[Save states and rewind]]. Unlike Alt-S, **Pause and Show Debugger** only ever stops, and **Resume** leaves the debugger's panels open.
* **Debug**: **Enter or Leave the Debugger** (Alt-S), **Show or Hide the Debug Panels** (Alt-D), and every panel of the website's Debug menu, in the same groups, ticked while open. See [[Debugger]].
* **Help**: the help, the About box, and a link to the project on GitHub.

The Alt shortcuts work as they do on the website (Alt-S for the debugger, Alt-M for the media window and so on); Help lists them.
