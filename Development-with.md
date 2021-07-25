# JSBeeb as a Development Environment

JSBeeb can included in the build cycle effectively as follows.

## Windows example setup

Setup a local installation of jsbeeb with a clone of the repo (e.g. to `C:\workspace\bbc\jsbeeb`), and then run a local webserver.
```
C:\workspace\bbc> cd jsbeeb
C:\workspace\bbc\jsbeeb> python -m htt.Server
Serving HTTP on :: port 8000 (http://[::]:8000/) ...
```
Test that jsbeeb is running - launch `http://localhost:8000`.

jsbeeb will load a disc image from the local folder - e.g. `C:\workspace\BBC\jsbeeb\discs` with the parameter `disc1=xxxxx.ssd` and will boot from that disc with the `autoboot` parameter 

So if working with beebasm then you can use cmd file like this to build MYAPP, and copy the output to the jsbeeb folder.
```
..\beebasm-1.09\beebasm -i source.asm -do MYAPP.ssd -boot MYAPP
..\beebasm-1.09\beebasm.exe  -vc -i source.asm -v > build_output.asm

copy MYAPP.ssd C:\workspace\BBC\jsbeeb\discs
```

Then run MYAPP as follows:
`http://localhost:8000/?&about&keyLayout=natural&disc1=MYAPP.ssd&autoboot`
Just refresh the page after each build to test the application.


