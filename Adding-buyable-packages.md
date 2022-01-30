Since update 1.5 it is possible to add packages you can buy when integrating ExpandedEnchants with vault.
You can find the example for this at the bottom of the config file.

If you have Vault installed on your server you can make it possible for players to buy enchantment packages using money instead of enchanting items via an enchanting table. You can very easily create packages in the config file. Here you can specify which enchantments are added when you buy the package and which max level they can become using the package. 
When a player buys the package it will add 1 level of all enchantments that can go on the item. For the price specified times the level per enchantment. So if the price is 1000, increasing unbreaking from 2 to 3 will cost you 3000 and sharpness from 4 to 5 will cost you 5000. So if you want to buy this package you would have to pay 8000.

Making packages is really easy. They need to consist of 3 things: A name, a price and a list of enchants that will be applied when buying the package.
The name can be anything you like except 'repair'.
The list of enchantment names has to consist of valid enchantment names which can be found below, and they have to be followed up by the max level the enchantment can become when buying the package. This can go as high as you want except for lure, depth strider and quick shot. Those are automatically capped.

The example in the config has minecraf:sharpness:20
Where sharpness is the enchantment and the max level it can become is 20.
Bear in mind that if you make it so enchantments can go to for example level 50 using packages, these enchantments can be disenchanted and put on books.

The custom enchantment names are: _minecraft:ee_assassin, minecraft:ee_unbreakable, minecraft:ee_direct, minecraft:ee_autosmelt, minecraft:ee_antigravity, minecraft:ee_beheading, minecraft:ee_expboost, minecraft:ee_lavawalker, minecraft:ee_traveler, minecraft:ee_healthboost, minecraft:ee_stonefists, minecraft:ee_leaping, minecraft:ee_owleyes, minecraft:ee_heavenslightness, minecraft:ee_thermalplating, minecraft:ee_lifesteal, minecraft:ee_icy, minecraft:ee_deflect, minecraft:ee_lumberjack, minecraft:ee_veinmine, minecraft:ee_wide, minecraft:ee_feedingmodule, minecraft:ee_stepping, minecraft:ee_gourmand, minecraft:ee_shadowstep, minecraft:ee_soulbound, minecraft:ee_splitting, minecraft:ee_replanting, minecraft:ee_elemental, minecraft:ee_disarming and minecraft:ee_disruption_

For the vanilla enchantments you can look at what options are given when typing '/enchant {yourname}' ingame.

