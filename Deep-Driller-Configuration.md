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

|safeshallows|kelp    |grassyplateaus|mushroomforest|kooshzone       |jellyshroomcaves|inactivelavazone|activelavazone|crashzone|sparsereef   |underwaterislands|grandreef       |deepgrandreef   |bloodkelp       |mountains       |dunes        |seatreaderpath|treecove        |bonesfield   |ghosttree    |lostriverjunction|canyon       |skeletoncave |cragfield|mesas        |lostrivercorridor|
|------------|--------|--------------|--------------|----------------|----------------|----------------|--------------|---------|-------------|-----------------|----------------|----------------|----------------|----------------|-------------|--------------|----------------|-------------|-------------|-----------------|-------------|-------------|---------|-------------|-----------------|
|Titanium    |Titanium|Silver        |Diamond       |Diamond         |Diamond         |Sulphur         |Sulphur       |Quartz   |Salt         |Silver           |Quartz          |Titanium        |Diamond         |Silver          |Salt         |Salt          |Silver          |Quartz       |Quartz       |Quartz           |Quartz       |Quartz       |Silver   |Quartz       |Quartz           |
|Copper      |Copper  |Gold          |Gold          |Gold            |Gold            |Kyanite         |              |Titanium |Lithium      |Uranium          |Silver          |Lead            |Gold            |Gold            |Quartz       |Silver        |Gold            |Silver       |Silver       |Titanium         |Nickel       |Nickel       |Gold     |Titanium     |Silver           |
|Quartz      |Silver  |Lead          |Lithium       |Lithium         |Lithium         |Magnetite       |              |Copper   |Quartz       |Titanium         |Gold            |Diamond         |Lithium         |Lead            |Silver       |Gold          |Lead            |Gold         |Gold         |Copper           |AluminumOxide|AluminumOxide|Lead     |Copper       |Gold             |
|Silver      |Gold    |Quartz        |Titanium      |AluminumOxide   |Magnetite       |Lithium         |              |Salt     |Lead         |Copper           |Lead            |UraniniteCrystal|Copper          |Diamond         |Titanium     |Lead          |Titanium        |Lead         |Lead         |Lead             |             |             |Quartz   |Silver       |Lead             |
|Gold        |Lead    |Salt          |Copper        |UraniniteCrystal|Silver          |Diamond         |              |Lead     |Titanium     |Gold             |Diamond         |                |Lead            |Lithium         |Copper       |Quartz        |Nickel          |Titanium     |Titanium     |Diamond          |             |             |Salt     |Gold         |Titanium         |
|Lead        |Salt    |Titanium      |Salt          |Silver          |                |Gold            |              |Silver   |Copper       |Salt             |Lithium         |                |Quartz          |Sulphur         |Gold         |Titanium      |AluminumOxide   |Diamond      |Nickel       |Gold             |             |             |Titanium |Lead         |AluminumOxide    |
|            |Quartz  |Copper        |Silver        |Lead            |                |Nickel          |              |Gold     |Diamond      |Lead             |Copper          |                |Magnetite       |UraniniteCrystal|Lead         |Copper        |Magnetite       |AluminumOxide|Diamond      |Lithium          |             |             |Copper   |Diamond      |Diamond          |
|            |        |              |Lead          |Salt            |                |Silver          |              |Diamond  |Gold         |Diamond          |Sulphur         |                |AluminumOxide   |Magnetite       |Lithium      |Diamond       |UraniniteCrystal|Nickel       |Lithium      |AluminumOxide    |             |             |Lithium  |Lithium      |Lithium          |
|            |        |              |              |Titanium        |                |Quartz          |              |Lithium  |Sulphur      |Lithium          |Salt            |                |UraniniteCrystal|Salt            |AluminumOxide|Lithium       |Lithium         |Sulphur      |AluminumOxide|UraniniteCrystal |             |             |Diamond  |AluminumOxide|UraniniteCrystal |
|            |        |              |              |                |                |Titanium        |              |         |AluminumOxide|Quartz           |AluminumOxide   |                |Uranium         |AluminumOxide   |             |Magnetite     |Uranium         |Lithium      |Magnetite    |Silver           |             |             |         |Salt         |                 |
|            |        |              |              |                |                |Uranium         |              |         |Silver       |AluminumOxide    |Titanium        |                |Salt            |                |             |AluminumOxide |                |Uranium      |Sulphur      |Nickel           |             |             |         |             |                 |
|            |        |              |              |                |                |Lead            |              |         |             |                 |UraniniteCrystal|                |                |                |             |              |                |Copper       |             |                 |             |             |         |             |                 |
|            |        |              |              |                |                |Copper          |              |         |             |                 |                |                |                |                |             |              |                |Magnetite    |             |                 |             |             |         |             |                 |
|            |        |              |              |                |                |AluminumOxide   |              |         |             |                 |                |                |                |                |             |              |                |             |             |                 |             |             |         |             |                 |
