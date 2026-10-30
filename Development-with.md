# JSBeeb within your development environment

_jsbeeb_ can be efficiently included in your build cycle as follows.  This shows a example using _BeebAsm_, but any build script that can output an `.ssd` file can be made to work.

## Windows example setup

Setup a local installation of _jsbeeb_ with a clone of the repo (e.g. to `C:\workspace\bbc\jsbeeb`), install its dependencies with [Node.js](https://nodejs.org/), and then run its development server.
```
C:\workspace\bbc> cd jsbeeb
C:\workspace\bbc\jsbeeb> npm install
C:\workspace\bbc\jsbeeb> npm start
...
  ➜  Local:   http://localhost:5173/
```
Test that jsbeeb is running - launch `http://localhost:5173`.

_jsbeeb_ can load a disc image from its local `public\discs` folder, e.g. `C:\workspace\bbc\jsbeeb\public\discs`, with the parameter `disc1=image.ssd` and will boot from that disc with the `autoboot` parameter.

So if working with beebasm then you can use a `.cmd` file like this to build MYAPP, and copy the output to the jsbeeb folder.
```
..\beebasm-1.09\beebasm -i source.asm -do MYAPP.ssd -boot MYAPP
..\beebasm-1.09\beebasm.exe  -vc -i source.asm -v > build_output.asm

copy MYAPP.ssd C:\workspace\bbc\jsbeeb\public\discs
```

Then run MYAPP as follows:
`http://localhost:5173/?keyLayout=natural&disc1=MYAPP.ssd&autoboot`
Just refresh the page after each build to test the application.

## Without a local copy of jsbeeb

`disc1=` also takes a full URL, so the copy of jsbeeb at [bbc.xania.org](https://bbc.xania.org/) can load a disc from any web server that sends an `Access-Control-Allow-Origin` header (the browser refuses it otherwise). A disc committed to a public GitHub repo loads with `disc1=github:OWNER/REPO/PATH`; see [[URL parameters]].

You can also drop the `.ssd` on the jsbeeb page, or open it from the media window (**Media** on the top bar), but a link is quicker to repeat after every build.

## Debugging it

To see your own names in jsbeeb's [[Debugger]], have BeebAsm write its label dump (`-d` with `-labels <file>`), then drop it on a debugger panel or give it in the URL with `labels=`. See [[Debugger labels and symbols]].
