## Browser Window
---

Displays the main Kancolle game client.

![](https://github.com/andanteyk/ElectronicObserver/wiki/media/browser.png)

Each feature can be activated using the toolbar icon.  
The menu has many of the same functions (with names) and is the last icon on the toolbar.  

* ***Screenshot***  
Captures the Kancolle game screen and saves it to a file.  
The screenshots will be saved to the folder specified in the [settings](Config).  
The size of screenshots should be independent of your zoom level and native game resolution.  
* ***Zoom***  
Sets magnification of the game area.  
Minimum is 10%, maximum is 1000%。  
* ***Mute***  
Mutes all sound from the main Kancolle game.
* ***Refresh***  
Refreshes the game page. Use in case of error cat or other unusual situation.  
Repeated use may cause a burden on the servers and is not suggested.  
* ***Go To Login Page***  
Navigates the browser to the log-in page specified in the [settings](Config).
* ***Go to...***  
Navigates the browser to a specific page. Enter the URL in the dialog box and hit OK.  
This tool is not intended to browse pages other than those belonging to the Kancolle game. Beware of any side-effects.
* ***Apply Style Sheet***  
The stylesheet is intended to remove unneeded whitespace and header from the Kancolle game page. Some circumstances may prevent its proper usage.  
In such a case, please uncheck the item on the menu and refresh the page, where it will be displayed as if a normal browser.  
* ***Set Region Cookie***  
The region cookie fools DMM.com into believing you are accessing the service from within Japan, and can be used to bypass the region locking on Kancolle. If you are getting "this service is not available in your area" messages, please clear your cache, set the region cookie, set your language to Japanese, and try again.
* ***Alignment***  
Sets the alignment of the toolbar.  
If set to invisible, the toolbar can be made to reappear by right clicking the window (if Kancolle is not loaded), or clicking the whitespace outside of the game (if Kancolle is loaded).

### Notes

* This browser uses the Internet Explorer internal engine. This may cause some pages to display improperly, but has no effect on Kancolle's normal operation.  
The registry can be used to change the browser version, but this is currently not necessary.  
* Some situations may cause bugs or unintended effects on the game. To confirm these, please try using another browser or [connecting through a proxy](Install).  
* The browser window runs as its own process.  
To control Kancolle game volume, set it for the `EOBrowser.exe` process, not the `ElectronicObserver.exe` process (which is the volume of notifications).  
