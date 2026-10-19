A shared session puts several people at the keyboard of one BBC Micro, each in their own browser. Everyone's keys go into the same machine and everyone sees it running. There is no sound or chat between you, so use a voice call alongside.

Sessions need a BBC Model B or Master, without a second processor.

## Hosting

* Pick **More > Shared session**, give a name if you like (blank gets you a random one), and click **Start hosting**.
* Your machine is shared as it is now, discs and all. The session pane opens with the link for the others; **Copy link** puts it on the clipboard.
* The session lasts as long as your page: reloading or closing it ends the session.

`?server=ROOM` in the URL hosts a session in a room called `ROOM`, rather than one with a made-up name.

## Joining

* Open the link the host sent. Or pick **More > Shared session**, paste the link (or just the room's name) under **Join**, and click **Join**.
* Your machine is replaced by the host's. If the host's model or machine settings differ from yours, your page reloads as the host's machine first. A page running a different version of jsbeeb is turned away; whoever is older should reload.
* Joining from the dialog keeps your own display, sound and keyboard settings, and any `KEY.` or `GP.` mappings in your URL.
* Your drives get copies of the host's discs, in place of whatever was in them. Writes in the session go to those copies, so nothing written in the session reaches your own discs.
* If the host goes, your machine carries on by itself.

`?client=ROOM` joins room `ROOM`, and `?name=NAME` sets your name for either.

## While it runs

Each person's keys go through their own keyboard layout. Only the host can press BREAK. Turbo (Alt-T) is off in a session.

The lights at the bottom of the page get one for each person in the session; hover over one to see how they're doing. Click them to open the session pane, which shows:

* the link to join, with **Copy link**
* who is in control (see below), with **Take control**
* a row per person: how it's going, the round trip to them, and how far behind they are
* **Save session report**, which downloads a log of the session as JSON. Nothing is sent anywhere unless you send it on; it holds everything typed in the session.

## Taking control

The machine in control puts everyone's keys in order, so its own keys go in straight away while everyone else's go over the network. At first that is the host. **Take control** hands it to you. The host can tick **Whoever presses a key takes control**, so that it moves to whoever is typing.

The host takes control back when it presses BREAK, and when the person in control leaves or goes quiet.

## What goes through the session

* Joysticks, gamepads, the mouse joystick and the accessibility switches aren't sent. Every machine's analogue inputs read the middle for the whole session.
* Anything that pauses the host (a dialog, the rewind strip, loading a state, the pause button) pauses everyone until it's done.
* The host's BREAK goes through the session like any key. **Reset > Hard reset** or a rewind on the host starts everyone afresh from the host's machine.
* Pasting on the host doesn't go through the session: each guest's machine drifts from the host's, notices, says it has desynced and is brought back in step from the host. A paste can do this more than once, and the second notice asks for a bug report ([#1407](https://github.com/mattgodbolt/jsbeeb/issues/1407)).
* Loading a state, the debugger and changing discs don't go through the session either.

## Connections

Each person connects straight to the host's browser, using WebRTC. If two browsers can't reach each other directly, joining fails with "couldn't connect directly". The host and each guest can see each other's public IP address.
