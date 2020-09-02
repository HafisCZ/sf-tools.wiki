Creating a header with a reserved name will use all default options unless there is a `expr` option set.

_The default options can be overwritten by local options, but will not be affected by shared or category-shared options._

# Public
|Header|Default options|
|:-:|:--|
|`Name`|`expr player.Name`<br>`difference off`<br>`statistics off`|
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
|`Strength Size`|`expr player.Strength.PotionSize`|
|`Dexterity Size`|`expr player.Dexterity.PotionSize`|
|`Intelligence Size`|`expr player.Intelligence.PotionSize`|
|`Constitution Size`|`expr player.Constitution.PotionSize`|
|`Luck Size`|`expr player.Luck.PotionSize`|
|`Attribute Size`|`expr player.Primary.PotionSize`|
|`Strength Pet`|`expr player.Strength.Pet`<br>`width 110`|
|`Dexterity Pet`|`expr player.Dexterity.Pet`<br>`width 110`|
|`Intelligence Pet`|`expr player.Intelligence.Pet`<br>`width 110`|
|`Constitution Pet`|`expr player.Constitution.Pet`<br>`width 110`|
|`Luck Pet`|`expr player.Luck.Pet`<br>`width 110`|
|`Base Cost`|`expr player.Primary.NextCost`<br>`format fnumber(this)`|
|`Strength Cost`|`expr player.Strength.NextCost`<br>`format fnumber(this)`|
|`Dexterity Cost`|`expr player.Dexterity.NextCost`<br>`format fnumber(this)`|
|`Intelligence Cost`|`expr player.Intelligence.NextCost`<br>`format fnumber(this)`|
|`Constitution Cost`|`expr player.Constitution.NextCost`<br>`format fnumber(this)`|
|`Luck Cost`|`expr player.Luck.NextCost`<br>`format fnumber(this)`|
|`Base Total Cost`|`expr player.Primary.TotalCost`<br>`format fnumber(this)`|
|`Strength Total Cost`|`expr player.Strength.TotalCost`<br>`format fnumber(this)`|
|`Dexterity Total Cost`|`expr player.Dexterity.TotalCost`<br>`format fnumber(this)`|
|`Intelligence Total Cost`|`expr player.Intelligence.TotalCost`<br>`format fnumber(this)`|
|`Constitution Total Cost`|`expr player.Constitution.TotalCost`<br>`format fnumber(this)`|
|`Luck Total Cost`|`expr player.Luck.TotalCost`<br>`format fnumber(this)`|
|`Attribute Pet`|`expr player.Primary.Pet`<br>`width 110`|
|`Strength Equipment`|`expr player.Strength.Equipment`<br>`width 110`|
|`Dexterity Equipment`|`expr player.Dexterity.Equipment`<br>`width 110`|
|`Intelligence Equipment`|`expr player.Intelligence.Equipment`<br>`width 110`|
|`Constitution Equipment`|`expr player.Constitution.Equipment`<br>`width 110`|
|`Luck Equipment`|`expr player.Luck.Equipment`<br>`width 110`|
|`Attribute Equipment`|`expr player.Primary.Equipment`<br>`width 110`|
|`Strength Items`|`expr player.Strength.Items`<br>`width 110`|
|`Dexterity Items`|`expr player.Dexterity.Items`<br>`width 110`|
|`Intelligence Items`|`expr player.Intelligence.Items`<br>`width 110`|
|`Constitution Items`|`expr player.Constitution.Items`<br>`width 110`|
|`Luck Items`|`expr player.Luck.Items`<br>`width 110`|
|`Attribute Items`|`expr player.Primary.Items`<br>`width 110`|
|`Strength Base Items`|`expr player.Strength.ItemsBase`<br>`width 110`|
|`Dexterity Base Items`|`expr player.Dexterity.ItemsBase`<br>`width 110`|
|`Intelligence Base Items`|`expr player.Intelligence.ItemsBase`<br>`width 110`|
|`Constitution Base Items`|`expr player.Constitution.ItemsBase`<br>`width 110`|
|`Luck Base Items`|`expr player.Luck.ItemsBase`<br>`width 110`|
|`Attribute Base Items`|`expr player.Primary.ItemsBase`<br>`width 110`|
|`Strength Upgrades`|`expr player.Strength.Upgrades`<br>`width 110`|
|`Dexterity Upgrades`|`expr player.Dexterity.Upgrades`<br>`width 110`|
|`Intelligence Upgrades`|`expr player.Intelligence.Upgrades`<br>`width 110`|
|`Constitution Upgrades`|`expr player.Constitution.Upgrades`<br>`width 110`|
|`Luck Upgrades`|`expr player.Luck.Upgrades`<br>`width 110`|
|`Attribute Upgrades`|`expr player.Primary.Upgrades`<br>`width 110`|
|`Strength Gems`|`expr player.Strength.Gems`<br>`width 110`|
|`Dexterity Gems`|`expr player.Dexterity.Gems`<br>`width 110`|
|`Intelligence Gems`|`expr player.Intelligence.Gems`<br>`width 110`|
|`Constitution Gems`|`expr player.Constitution.Gems`<br>`width 110`|
|`Luck Gems`|`expr player.Luck.Gems`<br>`width 110`|
|`Attribute Gems`|`expr player.Primary.Gems`<br>`width 110`|
|`Strength Potion`|`expr player.Strength.Potion`<br>`width 110`|
|`Dexterity Potion`|`expr player.Dexterity.Potion`<br>`width 110`|
|`Intelligence Potion`|`expr player.Intelligence.Potion`<br>`width 110`|
|`Constitution Potion`|`expr player.Constitution.Potion`<br>`width 110`|
|`Luck Potion`|`expr player.Luck.Potion`<br>`width 110`|
|`Attribute Potion`|`expr player.Primary.Potion`<br>`width 110`|
|`Strength Pet Bonus`|`expr player.Strength.PetBonus`|
|`Dexterity Pet Bonus`|`expr player.Dexterity.PetBonus`|
|`Intelligence Pet Bonus`|`expr player.Intelligence.PetBonus`|
|`Constitution Pet Bonus`|`expr player.Constitution.PetBonus`|
|`Luck Pet Bonus`|`expr player.Luck.PetBonus`|
|`Attribute Pet Bonus`|`expr player.Primary.PetBonus`|
|`Strength Class`|`expr player.Strength.Class`<br>`width 110`|
|`Dexterity Class`|`expr player.Dexterity.Class`<br>`width 110`|
|`Intelligence Class`|`expr player.Intelligence.Class`<br>`width 110`|
|`Constitution Class`|`expr player.Constitution.Class`<br>`width 110`|
|`Luck Class`|`expr player.Luck.Class`<br>`width 110`|
|`Attribute Class`|`expr player.Primary.Class`<br>`width 110`|
|`Strength Bonus`|`expr player.Strength.Bonus`<br>`alias Str Bonus`|
|`Dexterity Bonus`|`expr player.Dexterity.Bonus`<br>`alias Dex Bonus`|
|`Intelligence Bonus`|`expr player.Intelligence.Bonus`<br>`alias Int Bonus`|
|`Constitution Bonus`|`expr player.Constitution.Bonus`<br>`alias Con Bonus`|
|`Luck Bonus`|`expr player.Luck.Bonus`<br>`alias Lck Bonus`|
|`Bonus`|`expr player.Primary.Bonus`|
|`Base Strength`|`expr player.Strength.Base`|
|`Base Dexterity`|`expr player.Dexterity.Base`|
|`Base Intelligence`|`expr player.Intelligence.Base`|
|`Base Constitution`|`expr player.Constitution.Base`|
|`Base Luck`|`expr player.Luck.Base`|
|`Base`|`expr player.Primary.Base`|
|`Honor`|`expr player.Honor`|
|`Life Potion`|`expr player.Potions.Life == 25`<br>`format this ? 'Yes' : 'No'`|
|`Runes`|`expr player.Runes.Runes`<br>`` format `e${ this }` ``<br>`width 100`|
|`Action Index`|`expr player.Action.Index`<br>`difference off`<br>`statistics off`|
|`Status`|`expr player.Action.Status`<br>`format PlayerActions[max(0, this)]`<br>`difference off`<br>`statistics off`|
|`Action Finish`|`expr player.Action.Finish`<br>`format this < 0 ? '' : datetime(this)`<br>`difference off`<br>`statistics off`|
|`Health`|`expr player.Health`<br>`width 120`|
|`Armor`|`expr player.Armor`|
|`Damage Min`|`expr player.Damage.Min`|
|`Damage Max`|`expr player.Damage.Max`|
|`Damage Avg`|`expr player.Damage.Avg`|
|`Damage Min 2`|`expr player.Damage2.Min`|
|`Damage Max 2`|`expr player.Damage2.Max`|
|`Damage Avg 2`|`expr player.Damage2.Avg`|
|`Space`|`expr 5 + player.Fortress.Treasury`|
|`Mirror`|`expr player.Mirror ? 13 : player.MirrorPieces`|
|`Equipment`|`expr each(Items, Attributes[0] > 0 ? this.getItemLevel() : 0)`<br>`width 130`|
|`Tower`|`expr player.Dungeons.Tower`|
|`Raids`|`expr player.Dungeons.Raid`|
|`Portal`|`expr player.Dungeons.Player`|
|`Guild Portal`|`expr player.Dungeons.Group`<br>`width 130`|
|`Dungeon`|`expr player.Dungeons.Normal.Total`|
|`Shadow Dungeon`|`expr player.Dungeons.Shadow.Total`|
|`Dungeon Unlocked`|`expr player.Dungeons.Normal.Unlocked`|
|`Shadow Unlocked`|`expr player.Dungeons.Shadow.Unlocked`|
|`Fortress`|`expr player.Fortress.Fortress`|
|`Upgrades`|`expr player.Fortress.Upgrades`|
|`Warriors`|`expr player.Fortress.Warriors`|
|`Archers`|`expr player.Fortress.Archers`|
|`Mages`|`expr player.Fortress.Mages`|
|`Warrior Count`|`expr player.Fortress.Barracks * 3`|
|`Archer Count`|`expr player.Fortress.ArcheryGuild * 2`|
|`Mage Count`|`expr player.Fortress.MageTower`|
|`Gem Mine`|`expr player.Fortress.GemMine`|
|`Fortress Honor`|`expr player.Fortress.Honor`<br>`width 150`|
|`Wall`|`expr player.Fortress.Wall`|
|`Fortifications`|`expr player.Fortress.Fortifications`|
|`Quarters`|`expr player.Fortress.LaborerQuarters`|
|`Woodcutter`|`expr player.Fortress.WoodcutterGuild`|
|`Quarry`|`expr player.Fortress.Quarry`|
|`Academy`|`expr player.Fortress.Academy`|
|`Archery Guild`|`expr player.Fortress.ArcheryGuild`|
|`Barracks`|`expr player.Fortress.Barracks`|
|`Mage Tower`|`expr player.Fortress.MageTower`|
|`Treasury`|`expr player.Fortress.Treasury`|
|`Smithy`|`expr player.Fortress.Smithy`|
|`Raid Wood`|`expr player.Fortress.RaidWood`|
|`Raid Stone`|`expr player.Fortress.RaidStone`|
|`Shadow`|`expr player.Pets.Shadow`|
|`Light`|`expr player.Pets.Light`|
|`Earth`|`expr player.Pets.Earth`|
|`Fire`|`expr player.Pets.Fire`|
|`Water`|`expr player.Pets.Water`|
|`Rune Gold`|`expr player.Runes.Gold`|
|`Rune XP`|`expr player.Runes.XP`|
|`Rune Chance`|`expr player.Runes.Chance`<br>`width 130`|
|`Rune Quality`|`expr player.Runes.Quality`<br>`width 130`|
|`Rune Health`|`expr player.Runes.Health`<br>`width 130`|
|`Rune Damage`|`expr player.Runes.Damage`<br>`width 130`|
|`Rune Damage 2`|`expr player.Runes.Damage2`<br>`width 130`|
|`Rune Resist`|`expr player.Runes.Resistance`<br>`width 130`|
|`Fire Resist`|`expr player.Runes.ResistanceFire`<br>`width 130`|
|`Cold Resist`|`expr player.Runes.ResistanceCold`<br>`width 130`|
|`Lightning Resist`|`expr player.Runes.ResistanceLightning`<br>`width 160`|
|`Fire Damage`|`expr player.Runes.DamageFire`<br>`width 130`|
|`Cold Damage`|`expr player.Runes.DamageCold`<br>`width 130`|
|`Lightning Damage`|`expr player.Runes.DamageLightning`<br>`width 160`|
|`Fire Damage 2`|`expr player.Runes.Damage2Fire`<br>`width 130`|
|`Cold Damage 2`|`expr player.Runes.Damage2Cold`<br>`width 130`|
|`Lightning Damage 2`|`expr player.Runes.Damage2Lightning`<br>`width 160`|
|`Class`|`expr player.Class`<br>`format Classes[this]`<br>`difference off`<br>`flip on`<br>`statistics off`|
|`Rank`|`expr player.Rank`<br>`flip on`|
|`Mount`|`expr player.Mount`<br>`format this ? (MountSizes[this] + '%') : ''`<br>`difference off`|
|`Awards`|`expr player.Achievements.Owned`|
|`Album`|`expr trunc(10000 * player.Book / @scrapbook) / 100`<br>`format fixed(this, 2) + '%'`<br>`width 130`<br>`decimal on`|
|`Album Items`|`expr player.Book`<br>`width 130`|
|`Fortress Rank`|`expr player.Fortress.Rank`<br>`flip on`<br>`width 130`|
|`Building`|`expr player.Fortress.Upgrade.Building`<br>`width 180`<br>`format FortressBuildings[this]` || ''`<br>`difference off`<br>`statistics off`|
|`Building Finish`|`expr player.Fortress.Upgrade.Finish`<br>`format this < 0 ? '' : datetime(this)`<br>`difference off`<br>`statistics off`|
|`Last Active`|`expr player.LastOnline`<br>`format datetime(this)`<br>`difference off`<br>`statistics off`|
|`Inactive Time`|`expr player.Timestamp - player.LastOnline`<br>`format duration(this)`<br>`flip on`<br>`difference off`<br>`statistics off`|
|`Timestamp`|`expr player.Timestamp`<br>`format datetime(this)`<br>`difference off`<br>`statistics off`|
|`Guild Joined`|`expr player.Group.Joined`<br>`format this ? datetime(this) : ''`<br>`difference off`<br>`statistics off`|
|`Gladiator`|`expr player.Fortress.Gladiator`<br>`format { 0: '', 1: '1+', 5: '5+', 10: '10+', 15: '15' }[this]`|
|`1 Catacombs`|`expr max(0, player.Dungeons.Normal[0] - 2)`|
|`2 Mines`|`expr max(0, player.Dungeons.Normal[1] - 2)`|
|`3 Ruins`|`expr max(0, player.Dungeons.Normal[2] - 2)`|
|`4 Grotto`|`expr max(0, player.Dungeons.Normal[3] - 2)`|
|`5 Altar`|`expr max(0, player.Dungeons.Normal[4] - 2)`|
|`6 Tree`|`expr max(0, player.Dungeons.Normal[5] - 2)`|
|`7 Magma`|`expr max(0, player.Dungeons.Normal[6] - 2)`|
|`8 Temple`|`expr max(0, player.Dungeons.Normal[7] - 2)`|
|`9 Pyramid`|`expr max(0, player.Dungeons.Normal[8] - 2)`|
|`10 Circus`|`expr max(0, player.Dungeons.Normal[9] - 2)`|
|`11 Fortress`|`expr max(0, player.Dungeons.Normal[10] - 2)`|
|`12 Hell`|`expr max(0, player.Dungeons.Normal[11] - 2)`|
|`13 Floor`|`expr max(0, player.Dungeons.Normal[12] - 2)`|
|`14 Easteros`|`expr max(0, player.Dungeons.Normal[13] - 2)`|
|`S1 Catacombs`|`expr max(0, player.Dungeons.Shadow[0] - 2)`|
|`S2 Mines`|`expr max(0, player.Dungeons.Shadow[1] - 2)`|
|`S3 Ruins`|`expr max(0, player.Dungeons.Shadow[2] - 2)`|
|`S4 Grotto`|`expr max(0, player.Dungeons.Shadow[3] - 2)`|
|`S5 Altar`|`expr max(0, player.Dungeons.Shadow[4] - 2)`|
|`S6 Tree`|`expr max(0, player.Dungeons.Shadow[5] - 2)`|
|`S7 Magma`|`expr max(0, player.Dungeons.Shadow[6] - 2)`|
|`S8 Temple`|`expr max(0, player.Dungeons.Shadow[7] - 2)`|
|`S9 Pyramid`|`expr max(0, player.Dungeons.Shadow[8] - 2)`|
|`S10 Circus`|`expr max(0, player.Dungeons.Shadow[9] - 2)`|
|`S11 Fortress`|`expr max(0, player.Dungeons.Shadow[10] - 2)`|
|`S12 Hell`|`expr max(0, player.Dungeons.Shadow[11] - 2)`|
|`S13 Floor`|`expr max(0, player.Dungeons.Shadow[12] - 2)`|
|`S14 Easteros`|`expr max(0, player.Dungeons.Shadow[13] - 2)`|
|`Achievements`|`expr player.Achievements.Owned`|
|`Pets Unlocked`|`expr player.Achievements[36].Owned`|
|`Grail Unlocked`|`expr player.Achievements[76].Owned`|
|`Hydra Dead`|`expr player.Achievements[63].Owned`|
|`XP`|`expr player.XP`<br>`format fnumber(this)`<br>`format difference on`<br>`statistics off`|
|`XP Required`|`expr player.XPNext`<br>`format fnumber(this)`<br>`format difference on`<br>`statistics off`|
|`XP Total`|`expr player.XPTotal`<br>`format fnumber(this)`<br>`format difference on`<br>`statistics off`|
|`Enchantments`|`expr each(Items, HasEnchantment)`|
|`Archeological Aura`|`expr player.Items.Head.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`Marios Beard`|`expr player.Items.Body.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`Shadow of the Cowboy`|`expr player.Items.Hand.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`36960 Feet Boots`|`expr player.Items.Feet.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`Unholy Acquisitiveness`|`expr player.Items.Neck.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`Thirsty Wanderer`|`expr player.Items.Belt.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`Grave Robbers Prayer`|`expr player.Items.Ring.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`Robber Baron Ritual`|`expr player.Items.Misc.HasEnchantment ? 1 : 0`<br>`difference off`<br>`statistics off`|
|`Sword of Vengeance`|`expr (player.Items.Wpn1.HasEnchantment ? 1 : 0) + (player.Items.Wpn2.HasEnchantment ? 1 : 0)`<br>`difference off`<br>`statistics off`|

# Guild Members
These headers are limited only to guild members and will return ? (`undefined`) when used with other players.
|Header|Default options|
|:-:|:--|
|`Knights`|`expr player.Fortress.Knights`|
|`Treasure`|`expr player.Group.Treasure`|
|`Instructor`|`expr player.Group.Instructor`<br>`width 100`|
|`Pet`|`expr player.Group.Pet`|
|`Guild Portal Floor`|`expr player.Group.Group.PortalFloor`|
|`Guild Portal Life`|`expr player.Group.Group.PortalLife`|
|`Guild Portal Percent`|`expr player.Group.Group.PortalPercent`|

# Private
These headers are limited only to own characters and will return ? (`undefined`) when used with other players.
|Header|Default options|
|:-:|:--|
|`Wood`|`expr player.Fortress.Wood`|
|`Stone`|`expr player.Fortress.Stone`|
|`Aura`|`expr player.Toilet.Aura`<br>`statistics off`|
|`Twister`|`expr player.Dungeons.Twister ? max(0, player.Dungeons.Twister - 2) : undefined`<br>`statistics off`|
|`Shrooms`|`expr player.Mushrooms.Current`<br>`statistics off`|
|`Shrooms Total`|`expr player.Mushrooms.Total`<br>`statistics off`|
|`Shrooms Free`|`expr player.Mushrooms.Free`<br>`statistics off`|
|`Shrooms Paid`|`expr player.Mushrooms.Paid`<br>`statistics off`|
|`Hourglass`|`expr player.Hourglass`<br>`statistics off`|
|`Own Dungeon`|`expr ? player.Dungeons.Extra.Normal.Total`<br>`statistics off`<br>`width 120`|
|`Youtube`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Youtube - 2) : undefined`<br>`statistics off`<br>`width 120`|
|`Own Shadow`|`expr player.Dungeons.Extra.Shadow.Total`<br>`statistics off`<br>`width 120`|
|`Own Dungeon Unlocked`|`expr player.Dungeons.Extra.Normal.Unlocked`<br>`statistics off`<br>`width 120`|
|`Own Shadow Unlocked`|`expr player.Dungeons.Extra.Shadow.Unlocked`<br>`statistics off`<br>`width 120`|
|`Potion Expire`|`expr player.Own ? min(map(filter(Potions, Size), Expire)) : undefined`<br>`format this ? datetime(this) : '?'`<br>`width 160`<br>`difference off`<br>`statistics off`|
|`Crystals`|`expr player.Crystals`<br>`statistics off`|
|`Metal`|`expr player.Metal`<br>`statistics off`|
|`15 Academy`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Normal[0] - 2) : undefined`|
|`16 Hemorridor`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Normal[1] - 2) : undefined`|
|`17 Nordic`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Normal[2] - 2) : undefined`|
|`18 Greek`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Normal[3] - 2) : undefined`|
|`S15 Academy`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Shadow[0] - 2) : undefined`|
|`S16 Hemorridor`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Shadow[1] - 2) : undefined`|
|`S17 Nordic`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Shadow[2] - 2) : undefined`|
|`S18 Greek`|`expr player.Dungeons.Extra ? max(0, player.Dungeons.Extra.Shadow[3] - 2) : undefined`|
|`Scrolls`|`expr player.Witch.Stage`|
|`Witch Items`|`expr player.Witch.Items`|
|`Witch Items Required`|`expr player.Witch.ItemsNext`|
|`Registered`|`expr player.Registered`<br>`format this ? datetime(this) : ''`<br>`width 160`<br>`difference off`<br>`statistics off`|
|`Heart of Darkness`|`expr player.Underworld.Heart`<br>`difference off`<br>`statistics off`|
|`Underworld Gate`|`expr player.Underworld.Gate`<br>`difference off`<br>`statistics off`|
|`Gold Pit`|`expr player.Underworld.GoldPit`<br>`difference off`<br>`statistics off`|
|`Extractor`|`expr player.Underworld.Extractor`<br>`difference off`<br>`statistics off`|
|`Goblin Pit`|`expr player.Underworld.GoblinPit`<br>`difference off`<br>`statistics off`|
|`Torture Chamber`|`expr player.Underworld.Torture`<br>`difference off`<br>`statistics off`|
|`Gladiator Trainer`|`expr player.Underworld.Gladiator`<br>`difference off`<br>`statistics off`|
|`Troll Block`|`expr player.Underworld.TrollBlock`<br>`difference off`<br>`statistics off`|
|`Time Machine`|`expr player.Underworld.TimeMachine`<br>`difference off`<br>`statistics off`|
|`Keeper`|`expr player.Underworld.Keeper`<br>`difference off`<br>`statistics off`|
|`Souls`|`expr player.Underworld.Souls`<br>`difference off`<br>`statistics off`|
|`Extractor Max`|`expr player.Underworld.ExtractorMax`<br>`difference off`<br>`statistics off`|
|`Max Souls`|`expr player.Underworld.MaxSouls`<br>`difference off`<br>`statistics off`|
|`Extractor Hourly`|`expr player.Underworld.ExtractorHourly`<br>`difference off`<br>`statistics off`|
|`Gold Pit Max`|`expr player.Underworld.GoldPitMax`<br>`format this ? fnumber(this) : undefined`<br>`difference off`<br>`statistics off`|
|`Gold Pit Hourly`|`expr player.Underworld.GoldPitHourly`<br>`format this ? fnumber(this) : undefined`<br>`difference off`<br>`statistics off`|
|`Time Machine Thirst`|`expr player.Underworld.TimeMachineThirst`<br>`difference off`<br>`statistics off`|
|`Time Machine Max`|`expr player.Underworld.TimeMachineMax`<br>`difference off`<br>`statistics off`|
|`Time Machine Daily`|`expr player.Underworld.TimeMachineDaily`<br>`difference off`<br>`statistics off`|
|`Underworld Building`|`expr player.Underworld.Upgrade.Building`<br>`width 180`<br>`format this ? UnderworldBuildings[this] : ''`<br>`difference off`<br>`statistics off`|
|`Underworld Building Finish`|`expr player.Underworld ? player.Underworld.Upgrade.Finish : -1`<br>`format this < 0 ? '' : datetime(this)`<br>`difference off`<br>`statistics off`|
|`Woodcutter Max`|`expr player.Fortress.WoodcutterMax`<br>`difference off`<br>`statistics off`|
|`Quarry Max`|`expr player.Fortress.QuarryMax`<br>`difference off`<br>`statistics off`|
|`Academy Max`|`expr player.Fortress.AcademyMax`<br>`difference off`<br>`statistics off`|
|`Wood Capacity`|`expr player.Fortress.MaxWood`<br>`difference off`<br>`statistics off`|
|`Stone Capacity`|`expr player.Fortress.MaxStone`<br>`difference off`<br>`statistics off`|
|`Sacrifices`|`expr player.Idle.Sacrifices`<br>`difference off`<br>`statistics off`|
|`Money`|`expr player.Idle.Money`<br>`format enumber(this, 3)`<br>`difference off`<br>`statistics off`|
|`Runes Collected`|`expr player.Idle.Runes`<br>`format enumber(this, 3)`<br>`difference off`<br>`statistics off`|
|`Runes Ready`|`expr player.Idle.ReadyRunes`<br>`format enumber(this, 3)`<br>`difference off`<br>`statistics off`|
|`Idle Upgrades`|`expr player.Idle.Upgrades.Total`<br>`difference off`<br>`statistics off`|
|`Speed Upgrades`|`expr player.Idle.Upgrades.Speed`<br>`difference off`<br>`statistics off`|
|`Money Upgrades`|`expr player.Idle.Upgrades.Money`<br>`difference off`<br>`statistics off`|