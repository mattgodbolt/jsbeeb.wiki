A game that saves to disc (Elite's commanders, say) can save to a second disc that keeps its changes, while the game itself stays in drive 0. That disc can live on your Google Drive (so you need a Google account) or in this browser.

To do so:

* First, create a new disc in drive 1.
  * Click `Media` on the top bar, and aim at drive 1 with the `Into` control (or open the window with Alt-Shift-M, which aims it there).
  * For Google Drive, click `Connect Google Drive` at the foot of the window. You'll need to log in with your Google credentials: don't worry, jsbeeb won't see these credentials, only Google. jsbeeb gets a token back that allows it to just read and write the files it makes on your Google Drive.
  * Click `New blank disc…`, type a name (e.g. "Elite"), pick `on Google Drive` or `in this browser`, and click `Create`.
  * Hooray! You now have a new...blank...formatted disc in drive 1. Anything you save to that disc will persist. Google Drive discs go in a folder called "jsbeeb disc images"; discs kept in this browser are only in this browser.
* Now load your game into drive 0. For Elite, you should be OK already (as it's the default), but otherwise pick the game you want from the list with the window aimed at drive 0.
  * The URL names the disc in drive 1, e.g. `https://bbc.xania.org/?disc2=gd:1AbCblahblahblah/Elite.ssd`, or `disc2=local:Elite.ssd` for one kept in this browser, and has a `disc1=` for the game if you picked one.
  * Bookmark this URL for ease of coming back to this point! Next time the media window also lists your saved discs, so you can pick yours into drive 1 from there.
* Boot up your game (shift F12) - and when asked, load and save your data to drive 1
  * In Elite, for example, press the `@` BBC button (which is the backtick \` key above the `Tab` key in the default Physical keyboard layout).
  * When asked save to drive 1.
  * Once saved (I suggest you try this shortly after starting), test all works...
    * Use your bookmarked URL from before and load commander at startup, and ensure you can load your file from drive 1 ok.
    * Signing in to Google Drive needs a click, so a bookmark naming a Google Drive disc can't load it straight away. Open the media window and click `Connect Google Drive`, and the disc goes into drive 1.

`Save to Google Drive…` in a drive's `Save` menu in the media window copies whatever disc is in that drive to Google Drive, as a disc that keeps its changes there.
