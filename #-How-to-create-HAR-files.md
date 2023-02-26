> <img src="https://www.mozilla.org/media/protocol/img/logos/firefox/browser/logo.eb1324e44442.svg" width="20"> &nbsp;  _**Firefox is heavily recommended, other browsers will dump useless stuff an truncate data way sooner!**_  &nbsp;   <img src="https://www.mozilla.org/media/protocol/img/logos/firefox/browser/logo.eb1324e44442.svg" width="20"> 

> :warning: &nbsp; **_Try and keep the number of captures per file reasonable (~100)_**  &nbsp; :warning:
----

<br>

----
 1. Go to the game world where you want to gather the data
----
 2. Press `F12` and click on the **Network** tab
![Network tab](https://sftools.mar21.eu/res/tut0.png)

----
 3. Go to the **character selection screen** and select the character you want to capture 🡆 :warning: If you skip this step you'll be missing from the gathered data ! :warning:

 1: Logged in?  ⟶ Log out !             |  2: Select the character
:-------------------------:|:-------------------------:
![Char select](https://sftools.mar21.eu/res/tutorial/LOGOUT.jpg)  |  ![Char select](https://sftools.mar21.eu/res/tutorial/LOGIN.jpg)

----
4. Click on guilds and players that you want to collect. Keep in mind that you need to go through all members of the guild (only clicking on guild is not enough) 
----
5. Click on `Save all as HAR` from right click context menu (over a network log entrie)<br>

![Save All as HAR](https://sftools.mar21.eu/res/tut1.png)

----
6. Import the file to the database:


Module &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Instructions | Guide
:-------------------------:|:-------------------------:|:-------------------------:
[Statistics](https://sftools.mar21.eu/stats.html) | Navigate over to the **Files** tab.(top bar)<br>Click `Import from File` (top right).<br>Choose your file. |  ![Import](https://i.imgur.com/hLysHfX.png)
[Pet Simulator](https://sftools.mar21.eu/pets.html)<br>&<br>[Dungeon&nbsp;Simulator](https://sftools.mar21.eu/dungeons.html) | Click `Poll saved characters` (top-left).<br>Char list and import buttons should appear.<br>Choose `HAR` import. Choose your file.   |  ![Import Sim](https://i.imgur.com/1BkDKtv.png)


> :warning: &nbsp; **_DON'T SHARE THE HAR FILE WITH NO ONE IT CONTAINS SENSITIVE DATA_**  &nbsp; :warning:<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&nbsp; ⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇⬇<br>
Instead, you can export a JSON with all the relevant data in [Statistics](https://sftools.mar21.eu/stats.html) (search bellow where you import it in the image above) and share it safely.


----
7. Good captures appear in the Files tab of [Statistics](https://sftools.mar21.eu/stats.html) module as follows:<br>

> **Simple View**: correct timestamp of the capture, non-zero number of players and (if own char is captured) a proper server version (≠ **?** ).<br>![Legend](https://i.imgur.com/0P61ZUA.png)

> **Advanced view**: a complete list of the captured players in the file (with filter set to latest timestamp)<br>![Legend](https://i.imgur.com/3RSz7ss.png)
----