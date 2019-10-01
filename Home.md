# Welcome to the Almost all the Ores wiki!


## Recipes

**Gunpowder** (unshaped): made from 6 saltpeter, 1 sulfur dust and 1 charcoal. >> 10 gunpowder

**Fertilizer** (unshaped): made from 1 guano, 1 phosphorite and 1 potassium ore (Carnallite, Sylvite, Polyhalite, Kainite, Langbeinite). >> 6 fertilizer.

**Anthracite block** (unshaped): made from 9 anthracite. >> 1 anthracite block

![Recipe npk fertilizer](https://raw.githubusercontent.com/waylanderou/almost-all-the-ores/master/recipe%20(2).png)
![Recipe gunpowder](https://raw.githubusercontent.com/waylanderou/almost-all-the-ores/master/recipe%20(1).png)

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


## Information for mod developpers

You can look for tags [here](https://drive.google.com/open?id=1rKEwyd4F62oK5KrerS7pMAqumVNUVAj80HaLleeebIA) if you want to use this mod’s items in your recipes.

PGMs items are simply registered under their names in tags, e.g. iridium is registered under forge:ores/iridium


## Known bugs with other mods

Enabling the _hookVanillaGenOnly_ option in config causes a ConcurrentModificationException if you have JAOPCA installed.