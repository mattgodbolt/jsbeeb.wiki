Welcome to the jsbeeb wiki!

See the readme for current information [https://github.com/mattgodbolt/jsbeeb#readme](https://github.com/mattgodbolt/jsbeeb#readme)

jsbeeb - Javascript BBC Micro emulator
A BBC Micro emulator in Javascript. Runs on recent versions of Chrome, Edge, Firefox and Safari. Emulates a 32K BBC B (with sideways RAM, and with the US or German MOS), a 128K BBC Master and an Acorn Atom. Play it at [https://bbc.xania.org/](https://bbc.xania.org/).

The BBC had a somewhat different-looking keyboard to a modern PC; the readme's [Keyboard Mappings](https://github.com/mattgodbolt/jsbeeb#keyboard-mappings) and [Keyboard Layouts](https://github.com/mattgodbolt/jsbeeb#keyboard-layouts) sections cover how it maps, and Help in the More menu has a summary.

## Pages

* [[URL parameters]] - everything the page's address can ask for
* [[Save states and rewind]]
* [[Shared sessions]] - several people at the keyboard of one BBC, from their own browsers
* [[Debugger]] - the built-in debugger and the browser console
  * [[Debugger code and memory]] - disassembly, memory and registers
  * [[Debugger breakpoints and watches]]
  * [[Debugger device panels]] - the chips decoded, and BASIC
  * [[Debugger labels and symbols]]
  * [[Debugger console]] - scripting it all from the browser's JavaScript console
* [[Desktop app]] - the Electron version
* [[Cloud saves HOWTO]] - keeping a game's saves on a disc in Google Drive or the browser
* [[Loading a BASIC file in]]
* [[Development with]] - testing your own discs in jsbeeb as you build them

## Getting set up to run locally
You need [Node.js](https://nodejs.org/). Then:

```
$ git clone https://github.com/mattgodbolt/jsbeeb.git
$ cd jsbeeb
$ npm install
$ npm start
```
Then visit `http://localhost:5173/` and off you go.
