## Managing your database:

### Slots
It's a complete separate container of files. Only the default slot (0) appears in the polls of the rest of the tools.
Add "?slot=`<number of slot>`" to the end of  url to access a the slot.

### Profiles
It filters your database according to your specified expressions ( top right to edit ) and hides the unwanted clutter files.
Add "?profile=`<Profile ID>`" to the end of  url to change to that profile. Can be appended after the slot modifier to the url no problem.
You can find the `Profile ID` bellow the profile name within parenthesis.

e.g. `https://sftools.mar21.eu/stats?slot=1&profile=dce1`

### Actions
Under `⚙️ Settings` tab you will find Actions textbox. You can specify operations you want done to your files or player/group captures upon upload. Such as tagging, removing certain players/groups, etc. via expressions.

### Files Tab

**Normal Version:**
You can manage whole files i.e. the data that was uploaded together in a file/endpoint fetch.

**Advanced Version:**
Manage each player/group individually with the help of filters.