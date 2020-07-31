_Implicit options have to be overridden by local options. Global or shared options will not affect them._

|Header|Implicit options|
|:-:|:--|
|`ID`|`expr player.ID`<br>`difference off`<br>`statistics off`|
|`Identifier`|`expr player.Identifier`<br>`difference off`<br>`statistics off`|
|`Guild ID`|`expr player.Group ? player.Group.ID : ''`<br>`difference off`<br>`statistics off`|
|`Guild Identifier`|`expr player.Group ? player.Group.Identifier : ''`<br>`difference off`<br>`statistics off`|
|`Guild Rank`|`expr player.Group ? player.Group.Rank : ''`<br>`difference off`<br>`statistics off`|
|`Role`|`expr player.Group ? player.Group.Role : 0`<br>`flip on`<br>`format player.Group ? GroupRoles[player.Group.Role] : ''`<br>`difference off`<br>`statistics off`|
|`Level`|`expr player.Level`|
|`Guild`|`expr player.Group ? player.Group.Name : ''`<br>`difference off`<br>`statistics off`|
|`Strength`|`expr player.Strength.Total`|
|`Dexterity`|`expr player.Dexterity.Total`|
|`Intelligence`|`expr player.Intelligence.Total`|
|`Constitution`|`expr player.Constitution.Total`|
|`Luck`|`expr player.Luck.Total`|