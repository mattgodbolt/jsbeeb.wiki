jsbeeb can save the whole machine to a file and pick it up again later, and keeps the last half a minute or so of play to rewind into.

## Save states

**State > Save state** on the top bar downloads the machine as it is now, as a file called something like `jsbeeb-BBC B with 8271 (DFS 1.2)-2026-10-19T12-00-00-000Z.json.gz`.

To load one, use **State > Load state**, or drop the file on the page. jsbeeb reads:

* its own states (`.json.gz`, or `.json`)
* B-em snapshots (`.snp`)
* BeebEm save states (`.uef`; a `.uef` that is a tape loads as a tape)

If the state is for a different model, or for a machine with (or without) a second processor, the page reloads as that machine and then restores the state.

What a state holds about the discs:

* The discs in both drives come back. A disc that came from somewhere jsbeeb can fetch again (the built-in discs, the archives, GitHub, a URL, Google Drive, this browser) is named and fetched again; a disc opened from a file on your computer is stored inside the state.
* Anything written to a disc since it was loaded is in the state, so a game's saves come back with it.
* If a fetched disc has changed since the state was saved, the state won't restore over it, because the writes in the state would land on the wrong disc. Discs that keep their own changes (in this browser or on Google Drive) are the exception.

A state doesn't hold the tape or where it had got to. jsbeeb's own states don't hold the ROMs either: they restore onto the machine's own. A BeebEm state taken with a second processor loads without it.

## Rewind

While the machine runs, jsbeeb takes a snapshot about once a second of emulated time and keeps the last 30. Press Alt-W, or pick **State > Rewind**, to see them as a strip of pictures. The machine is held still while the strip is open.

* Left and Right arrows move between them, and the screen shows each one. Clicking a picture does the same.
* Enter carries on from the one you're on.
* Escape, or Close, goes back to where you were before opening it.

**Reset > Hard reset** forgets the snapshots.
