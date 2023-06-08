Endpoint is a method of capture that retrieves the information directly from the game server to SFTools which makes it very fast and convenient.

# Drawbacks
The capture is restricted to your own char (including your guild info) and its guildmates. This is to keep SFTools Playa approved. If you want to "spy" someone from a different guild you must use the traditional [HAR capture method](https://github.com/HafisCZ/sf-tools/wiki/%23-How-to-create-a-HAR-file) !

# How to do it?
1. Start the Import

Module &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Instructions | Guide
:-------------------------:|:-------------------------:|:-------------------------:
[Statistics](https://sftools.mar21.eu/stats.html) | Navigate over to the **Files** tab. (top bar)<br>Click `Import from Game` (top right). |  ![Import](https://i.imgur.com/VZSVnnr.png)
[Others](https://sftools.mar21.eu/index.html)| Click `Poll saved characters` (top-left).<br>Char list and import buttons should appear.<br>Choose `Endpoint` import.  |  ![Import Sim](https://i.imgur.com/2bcKwKN.png)

2. A login prompt should appear.

SFAccount | Local Char
:-------------------------|:------------------------- |
1.&nbsp;Login using your `SFAccount ingame credentials`<br>2.&nbsp;The list of chars in the SFAccount is shown<br>3.&nbsp;Choose one!| Username: `<character nick>@<server url terminator>`<br> Password: &nbsp;`<ingame character password>` <br>  e.g. "endpointEnjoyer\@s1.sfgame.com.pt" 
3. Choose one of the capture modes:<br><br>
m1:`Capture own character` only captures your char<br>
m2:`Capture own + selected characters` allows you to capture yourself and a specified selection among your friends and guildmates<br>
m3:`Capture own + guild characters` captures all your guild members (including yourself)<br>
m4:`Capture own + friend characters` captures your char and all chars in its ingame friendlist<br>
m5:`Capture own + top 50 HoF characters` captures your char and the top 50 honor ranked in Hall of Fame on that server<br>
Note: all modes contain own guild info too<br>
4. Click `Continue` to initiate capture
5. Wait for the loading (m1) and progress bar (m2+) to complete and do not login in the game meantime or it won't work
6. If no error message appears then all went well and a new file should appear at the top of the list
7. If an error appears try again **double checking credentials/connection/server maintenance** and make sure you did not login elsewhere during the process

Bonus Tip: For continued use it's convenient to **store the credentials**. In most browsers done by clicking the key that might appear in the right side of the address bar (url box) ) and saving the credentials.

# Troubleshooting
If the capture is taking too long, i.e. stops during one of the loading processes try checking the console for errors via `F12` -> `Console` Tab.<br>
If you find any error there make sure to report it in [#tools-help](https://discord.com/channels/551152314329858048/745018980858724401) channel.
