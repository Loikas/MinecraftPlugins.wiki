## A guide to changing custom enchantment recipes in ExpandedEnchants
If you don't like the default crafting recipes for custom enchantments added by this plugin you can override them by adding custom enchantments yourself.
This is lucky for you not difficult at all.
How you can do this is as follows:

First go to the ExpandedEnchants folder in your plugins folder and create a new file named 'recipes.yml'
The folder should now have 3 files: config.yml, recipes.yml and SaveData.yml

Open your newly created recipes.yml and add the name of the recipe you want to alter as follows:

_ee_recipe__

and then the name of the recipe which can be: _antigravity, assassin, autosmelt, beheading, deflect, disarming, disruption, direct, elemental, owleyes,  expboost, feedingmodule, gourmand, healthboost, heavenslightness, icy, lavawalker, leaping, lifesteal, lumberjack, replanting, shadowstep, soulbound, stepping, stonefists, thermalplating, traveler, unbreakable, veinmine_ or _wide_

it then should look like this: _ee_recipe_antigravity_

You should know that the crafting grid in minecraft is 3x3
In the plugin the slots are named from A to J starting in the top left square with A, going from left to right until the bottom right square which is J

In the file you are going to define which materials have to go in these slots, if you don't specify a material the plugin will default it to nothing (AIR). You can find a list of valid materials and the way to write them down here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html

The materials can be defined like this:
![](https://imgur.com/a/Pm6LMcw.png)

