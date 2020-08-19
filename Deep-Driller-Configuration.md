<div align="center"><h1>ALTERRA DEEP DRILLER CONFIGURATION</h1></div>
﻿<div align="center"><b>Deep Driller Version 1.2.4</b><div>


Customization of the deep driller is fairly easy, it requires little knowledge of JSON ([Json Help](https://www.json.org/json-en.html)) to add ores to a biome or change parameters in the deep driller. There are json editors online that can help you visualize the json file ex.([JsonEditorOnline](https://jsoneditoronline.org/)).

![DeepDriller](https://i.postimg.cc/52mKg8vG/Deep-Driller.png)

The Config.json file is located in the mod directory and is generated when the game has started. It will not be replaced if it is already created so if there is a new feature in the config we would ask you to delete the file and let the config rebuild.

![DeepDriller Config preview](https://i.postimg.cc/dVFSG57r/config.png)

There are a few parameters in the config some are explanatory.

- StorageSize : The width and height of the storage container in the drill
- PowerDraw: The amount of power the drill pulls during operation.
- SolarCapacity: The amount of power the solar panel attachment stores.
- DrillOrePerDay:  The base amount of ores the deep driller will drill per day.
- Mk1OrePerDay: The amount of ores the deep driller will drill per day if the MK1 upgrade is installed.
- Mk2OrePerDay: The amount of ores the deep driller will drill per day if the MK2 upgrade is installed.
- Mk3OrePerDay: The amount of ores the deep driller will drill per day if the MK3 upgrade is installed.
- AllowDamage: If set to true  the drill will damage overtime during operation (Also can be found in the menu).
  ![DeepDriller game menu option](https://i.postimg.cc/Ls6Cbh3s/Menu.png)


- AdditionalBiomeOres: Allows you to add additional ores to the biome (This is a dictionary of string and list of techtype) if the ore is not in the allowed ores the drill won&#39;t show it as an option.

![Additional ores config close-up](https://i.postimg.cc/m2C5cvrT/config-Close.png)
![Drill screen close-up](https://i.postimg.cc/3wSS57tF/Drill-Close.jpg)

**Here is a list of the allowed TechTypes in the drill (Please use the techtype in the config):**

| Allowed TechTypes       | Friendly Name      |
| ----------------------- | ------------------ |
| AluminumOxide           | Ruby               |
| Sulphur                 | Sulphur            |
| Diamond                 | Diamond            |
| Kyanite                 | Kyanite            |
| Lead                    | Lead               |
| Lithium                 | Lithium            |
| Magnetite               | Magnetite          |
| Nickel                  | Nickel             |
| Quartz                  | Quartz             |
| Silver                  | Silver             |
| UraniniteCrystal        | Uranium            |
| Salt                    | Salt               |
| Titanium                | Titanium           |
| Copper                  | Copper             |
| Gold                    | Gold               |
| LimestoneChunk          | Limestone Outcrop  |
| ShaleChunk              | Shale Outcrop      |
| SandstoneChunk          | Sandstone Outcrop  |
| DrillableSalt           | Salt Resource      |
| DrillableQuartz         | Quartz Resource    |
| DrillableCopper         | Copper Resource    |
| DrillableTitanium       | Titanium Resource  |
| DrillableLead           | Lead Resource      |
| DrillableSilver         | Silver Resource    |
| DrillableDiamond        | Diamond Resource   |
| DrillableGold           | Gold Resource      |
| DrillableMagnetite      | Magnetite Resource |
| DrillableLithium        | Lithium Resource   |
| DrillableMercury        | Mercury Resource   |
| DrillableUranium        | Uranium Resource   |
| DrillableAluminiumOxide | Ruby Resource      |
| DrillableNickel         | Nickel Resource    |
| DrillableSulphur        | Sulphur Resource   |
| DrillableKyanite        | Kyanite Resource   |

# Biome Ores

|safeshallows  |kelp          |grassyplateaus|mushroomforest  |kooshzone        |jellyshroomcaves  |inactivelavazone |activelavazone|crashzone        |sparsereef      |underwaterislands|grandreef       |deepgrandreef    |bloodkelp       |mountains       |dunes            |seatreaderpath  |treecove         |bonesfield       |ghosttree        |lostriverjunction|canyon       |skeletoncave |cragfield      |mesas         |lostrivercorridor|
|--------------|--------------|--------------|----------------|-----------------|------------------|-----------------|--------------|-----------------|----------------|-----------------|----------------|-----------------|----------------|----------------|-----------------|----------------|-----------------|-----------------|-----------------|-----------------|-------------|-------------|---------------|--------------|-----------------|
|LimestoneChunk|LimestoneChunk|SandstoneChunk|ShaleChunk      |ShaleChunk       |ShaleChunk        |Sulphur          |Sulphur       |Quartz           |Salt            |DrillableSilver  |Quartz          |DrillableTitanium|ShaleChunk      |SandstoneChunk  |Salt             |Salt            |SandstoneChunk   |Quartz           |Quartz           |Quartz           |Quartz       |Quartz       |SandstoneChunk |Quartz        |Quartz           |
|Quartz        |SandstoneChunk|Quartz        |LimestoneChunk  |AluminumOxide    |Magnetite         |Kyanite          |              |LimestoneChunk   |DrillableLithium|DrillableUranium |SandstoneChunk  |DrillableLead    |DrillableCopper |ShaleChunk      |DrillableQuartz  |SandstoneChunk  |DrillableTitanium|SandstoneChunk   |SandstoneChunk   |LimestoneChunk   |Nickel       |Nickel       |DrillableQuartz|LimestoneChunk|SandstoneChunk   |
|SandstoneChunk|Salt          |Salt          |Salt            |UraniniteCrystal |DrillableGold     |Magnetite        |              |Salt             |DrillableQuartz |LimestoneChunk   |ShaleChunk      |Diamond          |DrillableGold   |Sulphur         |DrillableSalt    |Quartz          |Nickel           |DrillableSilver  |DrillableTitanium|DrillableQuartz  |AluminumOxide|AluminumOxide|DrillableSilver|SandstoneChunk|DrillableQuartz  |
|              |Quartz        |DrillableSalt |DrillableCopper |Lithium          |DrillableLithium  |DrillableLithium |              |DrillableTitanium|DrillableLead   |DrillableGold    |DrillableCopper |UraniniteCrystal |DrillableLead   |DrillableLead   |DrillableSilver  |LimestoneChunk  |AluminumOxide    |DrillableTitanium|DrillableNickel  |DrillableTitanium|             |             |Quartz         |ShaleChunk    |DrillableTitanium|
|              |              |LimestoneChunk|DrillableLithium|SandstoneChunk   |DrillableMagnetite|ShaleChunk       |              |DrillableLead    |LimestoneChunk  |Salt             |DrillableQuartz |                 |Quartz          |UraniniteCrystal|DrillableTitanium|ShaleChunk      |Magnetite        |Diamond          |DrillableLead    |DrillableLead    |             |             |Salt           |AluminumOxide |AluminumOxide    |
|              |              |              |DrillableSalt   |Salt             |Lithium           |Nickel           |              |SandstoneChunk   |ShaleChunk      |SandstoneChunk   |Sulphur         |                 |Magnetite       |DrillableSilver |LimestoneChunk   |Magnetite       |UraniniteCrystal |AluminumOxide    |ShaleChunk       |Diamond          |             |             |LimestoneChunk |DrillableSalt |ShaleChunk       |
|              |              |              |Lithium         |DrillableGold    |DrillableSilver   |Diamond          |              |ShaleChunk       |Sulphur         |ShaleChunk       |Salt            |                 |AluminumOxide   |Magnetite       |SandstoneChunk   |AluminumOxide   |DrillableGold    |Nickel           |Diamond          |ShaleChunk       |             |             |Lithium        |              |DrillableSilver  |
|              |              |              |SandstoneChunk  |DrillableLithium |                  |Silver           |              |                 |Quartz          |Quartz           |AluminumOxide   |                 |UraniniteCrystal|DrillableSalt   |Quartz           |DrillableLithium|DrillableLithium |Sulphur          |AluminumOxide    |AluminumOxide    |             |             |ShaleChunk     |              |Lithium          |
|              |              |              |                |DrillableTitanium|                  |DrillableGold    |              |                 |AluminumOxide   |AluminumOxide    |LimestoneChunk  |                 |DrillableUranium|AluminumOxide   |Lithium          |DrillableSalt   |DrillableUranium |DrillableNickel  |Nickel           |UraniniteCrystal |             |             |               |              |Diamond          |
|              |              |              |                |                 |                  |DrillableQuartz  |              |                 |SandstoneChunk  |Lithium          |UraniniteCrystal|                 |Salt            |Salt            |AluminumOxide    |                |                 |DrillableGold    |Lithium          |DrillableCopper  |             |             |               |              |UraniniteCrystal |
|              |              |              |                |                 |                  |DrillableSilver  |              |                 |Lithium         |                 |                |                 |                |Lithium         |                 |                |                 |DrillableLithium |Magnetite        |DrillableGold    |             |             |               |              |                 |
|              |              |              |                |                 |                  |DrillableTitanium|              |                 |                |                 |                |                 |                |                |                 |                |                 |DrillableUranium |DrillableSilver  |DrillableSilver  |             |             |               |              |                 |
|              |              |              |                |                 |                  |DrillableUranium |              |                 |                |                 |                |                 |                |                |                 |                |                 |LimestoneChunk   |Sulphur          |DrillableNickel  |             |             |               |              |                 |
|              |              |              |                |                 |                  |DrillableLead    |              |                 |                |                 |                |                 |                |                |                 |                |                 |ShaleChunk       |                 |Lithium          |             |             |               |              |                 |
|              |              |              |                |                 |                  |DrillableCopper  |              |                 |                |                 |                |                 |                |                |                 |                |                 |Magnetite        |                 |                 |             |             |               |              |                 |
|              |              |              |                |                 |                  |AluminumOxide    |              |                 |                |                 |                |                 |                |                |                 |                |                 |Lithium          |                 |                 |             |             |               |              |                 |
|              |              |              |                |                 |                  |Titanium         |              |                 |                |                 |                |                 |                |                |                 |                |                 |                 |                 |                 |             |             |               |              |                 |
|              |              |              |                |                 |                  |Copper           |              |                 |                |                 |                |                 |                |                |                 |                |                 |                 |                 |                 |             |             |               |              |                 |
|              |              |              |                |                 |                  |Gold             |              |                 |                |                 |                |                 |                |                |                 |                |                 |                 |                 |                 |             |             |               |              |                 |
|              |              |              |                |                 |                  |Quartz           |              |                 |                |                 |                |                 |                |                |                 |                |                 |                 |                 |                 |             |             |               |              |                 |
|              |              |              |                |                 |                  |Lithium          |              |                 |                |                 |                |                 |                |                |                 |                |                 |                 |                 |                 |             |             |               |              |                 |
|              |              |              |                |                 |                  |Lead             |              |                 |                |                 |                |                 |                |                |                 |                |                 |                 |                 |                 |             |             |               |              |                 |
