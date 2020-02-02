# Welcome to the Almost all the Ores wiki!


## Recipes

**Gunpowder** (unshaped): made from 6 saltpeter, 1 sulfur dust and 1 charcoal. >> 10 gunpowder

**Fertilizer** (unshaped): made from 1 guano, 1 phosphorite and 1 potassium ore (Carnallite, Sylvite, Polyhalite, Kainite, Langbeinite). >> 6 fertilizer.

**Anthracite block** (unshaped): made from 9 anthracite. >> 1 anthracite block

![Recipe npk fertilizer](https://raw.githubusercontent.com/waylanderou/almost-all-the-ores/1.14.4/recipe%20(2).png)
![Recipe gunpowder](https://raw.githubusercontent.com/waylanderou/almost-all-the-ores/1.14.4/recipe%20(1).png)

## Underground Generation

**Peat** occurs in cold/temperate humid biomes (downfall > 0.75) like forest. It occurs much more frequently in very humid biomes like swamps (downfall > 0.85). It can be used in furnaces to burn 3 items.

**Lignite** occurs in every biome. Burntime: 5 items.

**Bituminous coal** occurs in every biome. Burntime: 8 items.

**Anthracite** occurs in every biome. Burntime: 10 items. An anthracite block can burn up to 100 items.

**Nitratine** only spawns in dry biomes, where downfall is inferior to 0.25. At the time of writing this, such biomes are : Desert biomes, Badlands biomes and Savanna. If you have custom biomes from mods which meet the downfall criteria, Nitratine will spawn in them too.

**Sulfur** spawns uncommonly in the overworld, in the form of pyrite in all biomes, and in the native form only in cold or warm biomes. It spawns much more frequently in the Nether as native sulfur.

Some gems ores only spawn in certain biomes. You can look up the complete list [here](https://drive.google.com/open?id=1rKEwyd4F62oK5KrerS7pMAqumVNUVAj80HaLleeebIA).

### Nether ores

Some ores only spawn in the Nether: nether gold ore, nether coal ore, nether mithril ore. The latest is disabled by default.


## Information about some blocks

Platinum group metals (platinum, rhodium, palladium, ruthenium, osmium, iridium) are drops from 2 blocks: 

**Common platinum group metals** block drops _platinum_ (65% chance), _osmium_ (20%), _iridium_ (15%)

**Rare platinum group metals** block drops _rhodium_ (15%), _palladium_ (70%), _ruthenium_ (15%)

They spawn in all biomes when enabled.
You can enable/disable/config these two blocks separately in the config file.

_Fun fact_ : Mithril ore emits a light level of 7.


## The Stone Age

This is a feature added in 1.0.1.0. You can activate this option in the configuration file (requires restart). With this enabled, you can't get metals until you have a refiner. This feature is intended to add a real early game stage, because the refiner is expensive enough to make: you won't have one on the first day... You need around 30 chrysocolla gems to make all the mechanisms. This gem spawns between layer 25 and 50, typically in veins of 3-6 blocks. It is not so common, so maybe you should not rush into the iron age, and prepare yourself to spend some time without metals. Of course, chrysocolla ore spawning is automatically enabled if you activate the stone age option, do not worry about that. 

There is a flint shears recipe to help you get a bed before you have iron, because you know, the phantoms ! Only 42 durability and cannot be used on leaves or grass.

Copper minerals harvest level is changed from 1 (default) to 2, so you can't just bypass the stage where you have to make a refiner. Other metals minerals harvest level remains untouched, because it is already high enough (2 or 3).

If you need to use iron ore for other mods, you should use _Refined Iron Ore_, as it is now the only item registered under the following tag: _forge:ores/iron_. You can make some by refining any iron mineral (Hematite, Magnetite, Limonite, Siderite, Telluric Iron).

JEI is recommended to know how to build the refiner as it has several parts, and you would definitely not guess how to build one on your own. However, I did not add JEI integration yet for the refiner recipes themselves, meaning that you can't know what the output materials are going to be. For now the only refiner recipes added are: refined iron ore from iron minerals, sulphur dust from pyrite. Those recipes are loaded only if the stone age option is enabled, because otherwise it does not make any sense to have them.


## Information for mod developpers

You can look for tags [here](https://drive.google.com/open?id=1rKEwyd4F62oK5KrerS7pMAqumVNUVAj80HaLleeebIA) if you want to use this mod’s items in your recipes.

PGMs items are simply registered under their names in tags, e.g. iridium is registered under forge:ores/iridium

### About the Refiner

You can make refiner recipes as it is Json based. Look inside the recipe folder to learn how to use it. You can use the "stoneagecondition" I made for my recipes if you need it, look at existing recipes to learn how to use it.

If you want to make a refiner recipe that uses sulfuric acid in the left-upper slot, just make your recipe filename ends in _acid. e.g. mysuperrecipe_acid.json


## Known bugs with other mods

Enabling the _hookVanillaGenOnly_ option in config causes a ConcurrentModificationException if you have JAOPCA installed.