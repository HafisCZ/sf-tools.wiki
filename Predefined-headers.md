Creating a header with a reserved name will use all default options unless there is a `expr` option set.

_The default options can be overwritten by local options, but will not be affected by shared or category-shared options._

|Header|Default options|
|:-:|:--|
|`ID`|`expr player.ID`<br>`difference off`<br>`statistics off`|
|`Identifier`|`expr player.Identifier`<br>`difference off`<br>`statistics off`|
|`Guild ID`|`expr player.Group.ID \|\| ''`<br>`difference off`<br>`statistics off`|
|`Guild Identifier`|`expr player.Group.Identifier \|\| ''`<br>`difference off`<br>`statistics off`|
|`Guild Rank`|`expr player.Group.Rank \|\| ''`<br>`difference off`<br>`statistics off`|
|`Role`|`expr player.Group.Role \|\| 0`<br>`flip on`<br>`format GroupRoles[player.Group.Role] \|\| ''`<br>`difference off`<br>`statistics off`|
|`Level`|`expr player.Level`|
|`Guild`|`expr player.Group.Name \|\| ''`<br>`difference off`<br>`statistics off`|
|`Strength`|`expr player.Strength.Total`|
|`Dexterity`|`expr player.Dexterity.Total`|
|`Intelligence`|`expr player.Intelligence.Total`|
|`Constitution`|`expr player.Constitution.Total`|
|`Luck`|`expr player.Luck.Total`|
|`Attribute`|`expr player.Primary.Total`|