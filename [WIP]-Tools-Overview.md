> [Inventory Manager](https://github.com/HafisCZ/sf-tools/wiki/%5BWIP%5D-Tools-Overview#inventory-manager)   | 
  [Dungeon Simulator](https://github.com/HafisCZ/sf-tools/wiki/%5BWIP%5D-Tools-Overview#dungeon-simulator)   |
----
This page contains start guides for the different SFTools in the [index](https://sftools.mar21.eu/index.html).

----

<br>

----
## Inventory Manager
> _**Uses the latest uploaded [capture](https://github.com/HafisCZ/sf-tools/wiki/1.-How-to-create-a-HAR-file) of your chars to enable quick and detailed item comparison and induced changes upon your `toons = (char+companions)`. Includes a blacksmith resource manager.**_

#### Character selection
You are prompted to choose one of **your** chars, if you haven't uploaded any yet: Start [here](https://github.com/HafisCZ/sf-tools/wiki/1.-How-to-create-a-HAR-file)!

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
> _**Uses the latest uploaded [capture](https://github.com/HafisCZ/sf-tools/wiki/1.-How-to-create-a-HAR-file) of your chars / copied captures or manual input to enable simulation of dungeon fights.**_

> HINT: HOVER OVER SOME OF THE FIELDS FOR INPUT TIPS

### Character Input

#### Mode 1: Load own char from latest capture
Click the top-left button `Poll saved characters`. You are prompted to choose one of **your** chars, if you haven't uploaded any yet: Start [here](https://github.com/HafisCZ/sf-tools/wiki/1.-How-to-create-a-HAR-file)!

#### Mode 2: Copy char from stats module
Go to the Statistics module and copy the desired char by right-clicking it's name in a table. If it's your own char from an earlier timestamp you can still get your companions copied if you check the `Load inventory & companions` box in the `Files` tab.


#### Mode 3: Fill the fields manually
Field `Crit` refers to the weapon enchantment: `Sword of Vengeance: Crit. hit = + 5% damage`;<br>
Field `Shadow of the Cowboy` refers to the glove enchantment by the same name (aka Reaction Score);


Click on the pictures of the companions to switch to them so you can input their data if needed.

### Configuration
#### Computation Variables
Fields near `Simulate` button: on the right input the number of threads (up to number of processor cores for best performance); on the left place the number of simulated fights per thread ( precision increases with number of iterations at the cost of increased computation times)
#### Dungeon Enemy
Select the dungeon from the top drop down list -> Select the floor from the bottom drop down list

Tip 1: Once you click on the field you can use the keyboard to search either by name or number of the dungeon/floor.<br>
Tip 2:** Solo dungeons **are in **black**. **Companion** aided **dungeons** are highlighted in <i style="text-shadow:5px 5px 8px rgb(107,79,187);">purple</i>.
### Execution
Just click `Simulate` and wait for the calculations to finish. On long calculations the UI will fade in an out.

### Results
The results are presented in graph form.

The vertical axis represents the remaining boss HP at the end of the fight in percentage.

The horizontal axis represents the simulated fights ordered from lower to higher final boss HP.

{::options parse_block_html="true" /}

<i class="fab fa-gitlab" style="color:rgb(107,79,187); font-size:.85em" aria-hidden="true"></i>&nbsp;&nbsp;
The webcast I want to announce - [Register here][webcast-link]!
&nbsp;&nbsp;<i class="fab fa-gitlab" style="color:rgb(107,79,187); font-size:.85em" aria-hidden="true"></i>
{: .alert .alert-webcast}
____