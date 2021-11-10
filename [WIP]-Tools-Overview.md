> [Inventory Manager](https://github.com/HafisCZ/sf-tools/wiki/%5BWIP%5D-Tools-Overview#inventory-manager)   | 
  [Dungeon Simulator](https://github.com/HafisCZ/sf-tools/wiki/%5BWIP%5D-Tools-Overview#dungeon-simulator)   |
----
This page contains start guides for the different SFTools in the [index](https://sftools.mar21.eu/index.html).

----

<br>

----
## Inventory Manager
> _**Uses the latest uploaded [capture](https://github.com/HafisCZ/sf-tools/wiki/%23-How-to-create-a-HAR-file) of your chars to enable quick and detailed item comparison and induced changes upon your `toons = (char+companions)`. <br> Includes a blacksmith resource manager.**_

#### Character selection
You are prompted to choose one of **your** chars, if you haven't uploaded any yet: Start [here](https://github.com/HafisCZ/sf-tools/wiki/%23-How-to-create-a-HAR-file)!

If you choose the wrong char click `Go Back` button to get back to this screen.

### Inventory Tab

#### 0 - Toon Selection
Switch between toons by clicking on their pictures. A pink frame surrounds the currently selected toon.

#### 1 - Equiped Items Area
List of current equipped items on the selected toon. 

<img src="https://imgur.com/MsxiW0U.gif" width="20" height="25"> Right Click Item : displays the details for that item. Repeat to revert.

<img src="https://imgur.com/xWSfNXF.gif" width="20" height="25"> Left Click Item : **selects that item** and filters the items in the Alternative Items Area leaving only items of the same type that can replace it directly. Repeat or select another to revert.

#### 2 - Alternative Items Area
By default all items not equipped in the currently selected toon are listed. <br> **Selecting an item** in the Equiped Items Area **narrows that list** down to suitable replacements. In that case you can **flip** any **item card by clicking it**, displaying the effects of swapping it with the equipped one. You can **flip all item cards** by clicking the top-right `Flip All` **button**. 

**Options:** Ignore gems and/or upgrades from the item comparison cards by checking the respective boxes on the top left of the page.

#### 3 - Overview Area
This area shows a summary of the **stats and numbers** of the currently selected toon. Doesn't change when you are doing comparisons.

### Resources Tab


![](https://ResourceManagerSummary.png)

----

<br>

----
## Dungeon Simulator
> _**Test your chances against a dungeon boss! :fire:**_

### Character Input

#### Mode 1: Load <u>own</u> char and companions from <u>_latest capture_</u> 👈 [RECOMMENDED]
Click the top-left button `Poll saved characters`. You are prompted to choose one of **your** chars, if you haven't uploaded any yet: **Start [here](https://github.com/HafisCZ/sf-tools/wiki/%23-How-to-create-a-HAR-file) or better yet [here](https://github.com/HafisCZ/sf-tools/wiki/%23-How-to-use-Endpoint)**!

:warning: Following modes preclude the option to choose from `Currently open dungeons` and by extension to sim `All` open dungeons

#### Mode 2: Copy char from [stats module](https://sftools.mar21.eu/stats.html)
![copychar](https://i.imgur.com/G6n4Bec.png)

Go to the [Statistics](https://sftools.mar21.eu/stats.html) module and copy the desired char by right-clicking it's name in a table:
1. `Copy` populates the actual char but not its companions
2. `Copy with companions` Populates also the companions for your chars only. :warning: Check the `Load inventory & companions` box in the `Files` tab beforehand.

Note: `1.` is good to analyze foreign chars and `2.` to check your chances at an early timestamp. Otherwise use [Mode 1](https://github.com/HafisCZ/sf-tools/wiki/%5BWIP%5D-Tools-Overview#mode-1-load-own-char-and-companions-from-latest-capture--recommended).


#### Mode 3: Fill the fields manually [Not recommended]
The fields are editable so that it's easy **to analyze the impact of certain changes** on the chars. Initial populating by [Mode 1](https://github.com/HafisCZ/sf-tools/wiki/%5BWIP%5D-Tools-Overview#mode-1-load-own-char-and-companions-from-latest-capture--recommended) is recommended.

Field `Crit` refers to the weapon [enchantment/witch scroll](https://forum-int.sfgame.net/showpost.php?p=40328&postcount=7) `Sword of Vengeance` -> +5% damage on critical hits;<br>
Field `Shadow of the Cowboy` refers to the glove [enchantment/witch scroll](https://forum-int.sfgame.net/showpost.php?p=40328&postcount=7) by the same name (aka Reaction Score); <br>
Fields `Item Min`and `Item Max` refer to raw weapon damages.

Click on a companion box under `Player` (with the pictures) to switch to them so you can input their data if needed.

### Configuration
#### Computation Variables
![sdfsd](https://i.imgur.com/cEdXc18.png)
<br> On the left input the number of threads (up to number of processor cores for best performance);
<br> On the right place the number of simulated fights per each of those threads 
<br> The total iterations count per dungeon will be _\<number of threads\>_ \* _\<number of iterations per thread\>_
<br> Precision increases with number of iterations at the cost of increased computation times


#### Dungeon Enemy
##### Full list of dungeon enemies
Under `Enemy` -> Select the dungeon from the top drop down list -> Select the floor from the bottom drop down list

<u>Tip 1</u>: Once you click on the field you can do a <u>keyboard search</u> either by <u>name or number</u> of the dungeon/floor. 
<br> To search <u>Shadow Dungeons</u> by number: <u>add 100</u> to it's light equivalent </u> (e.g. "101" = 1<sup>st</sup> dungeon of shadow world -> Desecrated Catacombs )

<u>Tip 2</u>: **Solo dungeons** are in **black**. <u>Companion aided</u> dungeons are highlighted in <u>purple</u>

##### Current Dungeon Enemies
If you use [Mode 1](https://github.com/HafisCZ/sf-tools/wiki/%5BWIP%5D-Tools-Overview#mode-1-load-own-char-and-companions-from-latest-capture--recommended) you can use this drop-list to choose from the dungeons that you can fight in-game. Keyboard search still works.

### Execution and Results
Click `Simulate` to simulate the selected dungeon enemy. <br>
The results are presented in graph form.<br>
The vertical axis represents the remaining boss HP at the end of the fight in percentage.<br>
The horizontal axis represents the simulated fights ordered from lower to higher final boss HP.


Click `All` to simulate all currently open dungeon enemies.<br>
The results present the list of open dungeons ordered by highest win chance in %.

![DungList](https://i.imgur.com/jmb1r8L.png)

Note: On long calculations the UI will fade in an out. Just wait for them to finish ( you can leave it in the background).



____