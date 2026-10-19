For a quick go, copy your program and paste it into the "Paste here" box on the top bar: jsbeeb types it into the BBC for you. To stop it part way, click the BBC's screen and press Escape.

To share a program as a link, this is a possible solution to doing some BBC BASIC development:

* Visit github gists (https://gist.github.com/) and make a new one, putting your BBC BASIC commands in, say "foo.bas". I made one [here](https://gist.github.com/mattgodbolt/fc8d6f3d6e5e015dce399013719c8341).
* Click the "Raw" link of the file you made to get `https://gist.githubusercontent.com/mattgodbolt/fc8d6f3d6e5e015dce399013719c8341/raw/bd5cb4314bfc3ee4330783ecf82cb329a36b915c/foo.bas`
* Copy that raw URL
* paste it after `https://bbc.xania.org/?loadBasic=`, e.g. https://bbc.xania.org/?loadBasic=https://gist.githubusercontent.com/mattgodbolt/fc8d6f3d6e5e015dce399013719c8341/raw/bd5cb4314bfc3ee4330783ecf82cb329a36b915c/foo.bas
* To make it auto run add `&autorun` https://bbc.xania.org/?loadBasic=https://gist.githubusercontent.com/mattgodbolt/fc8d6f3d6e5e015dce399013719c8341/raw/bd5cb4314bfc3ee4330783ecf82cb329a36b915c/foo.bas&autorun 

Unfortunately if you make a change you'll need to recreate the link, as the gist raw link is permanent.

Any other URL works as well as a gist's, as long as its server sends an `Access-Control-Allow-Origin` header. For a short program, `embedBasic=` takes the program itself, URI-encoded, instead of a URL. See [[URL parameters]].

[Owlet](https://bbcmic.ro/), linked from jsbeeb's More menu, is an online BBC BASIC editor.
