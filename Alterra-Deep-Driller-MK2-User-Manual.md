<h1 align="center">ALTERRA DEEP DRILLER V2 USER MANUAL</h1>

<p align="center"><strong>ALTERRA DEEP DRILLER V2 USER MANUAL 2.0.0</strong></p>

<p>Customization of the deep driller is fairly easy, it requires little knowledge of <a href="https://www.json.org/json-en.html">JSON</a> to add ores to a biome or change parameters in the deep driller. There are <a href="https://jsoneditoronline.org/">JSON editors</a> online that can help you visualize the JSON file.</p>

<p align="center"><img src="https://i.imgur.com/UOwafpG.png"></p>

<p>The config.json file is located in the mod directory and is generated when the game has started. It will not be replaced if it is already created so if there is a new feature in the config we would ask you to delete the file and let the config rebuild.</p>

<br>

<table align="center">
<tr>
    <td><img align="center" src="https://i.imgur.com/WAOSrjs.png"></td>
    <td><img align="center" src="https://i.imgur.com/5UUsu7b.png"></td>
</tr>
</table>

<br>

<h2>Config Parameter Explanations</h2>

<p><strong>StorageSize</strong>: The total number of slots the storage container has in the drill.</p>
<p><strong>PowerDraw</strong>: The amount of power the drill pulls during operation.</p>
<p><strong>ChargePullAmount</strong>: The total amount of power the drill batteries pull from the power source to charge itself.</p>
<p><strong>SolarCapacity</strong>: The amount of power the solar panel attachment stores.</p>
<p><strong>HardcoreMode</strong>: If set to true the drill will damage overtime during operation (Also can be found in the menu).</p>

<p align="center">
    <img src="https://i.imgur.com/SVYmqG9.png">
</p>

<p><strong>OilTimePeriodInDays</strong>: The total number of days it takes for the oil to reach zero in the drill.</p>
<p><strong>OilRestoresInDays</strong>: The amount of days it takes for the oil to be fully replenished.</p>
<p><strong>AdditionalBiomeOres</strong>: Allows you to add additional ores to the biome. (Check the available biomes and techtypes below.) If the ore is not in the allowed ores the drill won't show it as an option.</p>

<p>
    <img src="https://i.imgur.com/xUXjYMU.png">
</p>

<p><strong>MaxOreCountUpgradePowerUsage</strong>: The amount of power this upgrade pulls from the drill. Default: 0.2 <dfn title="Power Per Second">pps</dfn></p>
<p><strong>OrePerDayPowerUsage</strong>: The amount of power this upgrade pulls from the drill. Default: 1.0 <dfn title="Power Per Second">pps</dfn></p>
<p><strong>InternalBatteryCapacity</strong>: The overall capacity of the Deep Driller V2 battery.</p>
<p><strong>DrillExStorageRange</strong>: The range at which Deep Driller V2 is able to connect to a EX Storage Depot.</p>

<br>

<h2>Deep Drill V2 <dfn title="User Interface">UI</dfn></h2>

<h3>Main Screen</h3>
<p><img src="https://i.imgur.com/EqhZMuo.png"></p>

<ol>
<li>Drill Inventory Screen. - All items mined from the drill will be put into the drill inventory by DEFAULT.</li>
<li>Maintenance Screen. - The hub for all maintenance options.</li>
<li>Programming Screen. - Functions for the drill are accessed on this screen.</li>
<li>Settings Screen. - The hub for all maintenance options.</li>
</ol>

<h3>Maintenance Screen</h3>
<p><img src="https://i.imgur.com/pUNIxmo.png"></p>

<ol>
<li>Oil Tank Dump Receptacle. - The receptacle where oil is added to replenish the depleted oil reserves.</li>
<li>Powercell Draining Receptacle. - The receptacle where charged and depleted batteries are put.</li>
</ol>

<h3>Programming Screen</h3>
<p><img src="https://i.imgur.com/UWdbEFT.png"></p>

<ol>
<li>Add Function Button. - Allows users to add functions to their drill. (See functions list below.)</li>
<li>Function Toggle Button. - Turns the function on or off depending on the state.</li>
<li>Function Delete Button. - Deletes the function from the drill.</li>
</ol>

<h3>Settings Screen</h3>
<p><img src="https://i.imgur.com/DfZGnXF.png"></p>

<ol>
<li>Drill Color Change Button. - Allows players to change the color of the drill.</li>
<li>Item Filter Toggle Button & List. - This allows users to whitelist materials mined by the drill. Materials checked in the item list will be mined by the drill. (See #7 in the image above.)</li>
<li>Solar Panel Button. - Toggles the solar panels attached to the drill.</li>
<li>Export Button. - Allows players to auto transfer items from the drill to the nearest Ex-Storage Depot</li>
<li>Range Display Button. - This button shows the range at which the drill searches for an <a href="https://www.nexusmods.com/subnautica/mods/320">Ex-Storage Depot</a>. Range is configurable in the menu.</li>
<li>Item Blacklist. - This allows users to blacklist materials mined by the drill. Materials checked will not be mined by the drill. When ENABLED, the filter is disabled and will mine all materials not ticked in the material list (See #7 in the image above.).</li>
<li>Item List. - Material list used both by the whitelist and blacklist system.</li>
</ol>

<p align="center">Range configuration option in the menu. <img src="https://i.imgur.com/sUCh4g9.png"></p>

<p align="center">The blue ring shows the range. <img src="https://i.imgur.com/UwJYaqY.png"></p>

<br>

<h2>Deep Drill V2 Functions</h2>
<p>All commands in the drill will have an energy cost, drill damage, or both. Each command must be ended with a semi-colon. ex(os.OresPerDay(10);)</p>

<table>
<tr>
    <th>System</th>
    <th>Function</th>
    <th>Description</th>
</tr>
<tr>
    <td>OS</td>
    <td>OresPerDay(INT)</td>
    <td>Allows you to change how many ores that can be generated per day in the drill. The bigger the number the more power is consumed.</td>
</tr>
<tr>
    <td>OS</td>
    <td>MaxOreCount(TECHTYPE, INT)</td>
    <td>Tells the drill to only store the maximum amount of items in the drill of this type.</td>
</tr>
</table>

<br>

<h2>Biome Ores</h2>

<table>
<thead>
<tr>
<th>safeshallows</th>
<th>kelp</th>
<th>grassyplateaus</th>
<th>mushroomforest</th>
<th>kooshzone</th>
<th>jellyshroomcaves</th>
<th>inactivelavazone</th>
<th>activelavazone</th>
<th>crashzone</th>
<th>sparsereef</th>
<th>underwaterislands</th>
<th>grandreef</th>
<th>deepgrandreef</th>
<th>bloodkelp</th>
<th>mountains</th>
<th>dunes</th>
<th>seatreaderpath</th>
<th>treecove</th>
<th>bonesfield</th>
<th>ghosttree</th>
<th>lostriverjunction</th>
<th>canyon</th>
<th>skeletoncave</th>
<th>cragfield</th>
<th>mesas</th>
<th>lostrivercorridor</th>
</tr>
</thead>
<tbody>
<tr>
<td>Titanium</td>
<td>Titanium</td>
<td>Silver</td>
<td>Diamond</td>
<td>Diamond</td>
<td>Diamond</td>
<td>Sulphur</td>
<td>Sulphur</td>
<td>Quartz</td>
<td>Salt</td>
<td>Silver</td>
<td>Quartz</td>
<td>Titanium</td>
<td>Diamond</td>
<td>Silver</td>
<td>Salt</td>
<td>Salt</td>
<td>Silver</td>
<td>Quartz</td>
<td>Quartz</td>
<td>Quartz</td>
<td>Quartz</td>
<td>Quartz</td>
<td>Silver</td>
<td>Quartz</td>
<td>Quartz</td>
</tr>
<tr>
<td>Copper</td>
<td>Copper</td>
<td>Gold</td>
<td>Gold</td>
<td>Gold</td>
<td>Gold</td>
<td>Kyanite</td>
<td></td>
<td>Titanium</td>
<td>Lithium</td>
<td>Uranium</td>
<td>Silver</td>
<td>Lead</td>
<td>Gold</td>
<td>Gold</td>
<td>Quartz</td>
<td>Silver</td>
<td>Gold</td>
<td>Silver</td>
<td>Silver</td>
<td>Titanium</td>
<td>Nickel</td>
<td>Nickel</td>
<td>Gold</td>
<td>Titanium</td>
<td>Silver</td>
</tr>
<tr>
<td>Quartz</td>
<td>Silver</td>
<td>Lead</td>
<td>Lithium</td>
<td>Lithium</td>
<td>Lithium</td>
<td>Magnetite</td>
<td></td>
<td>Copper</td>
<td>Quartz</td>
<td>Titanium</td>
<td>Gold</td>
<td>Diamond</td>
<td>Lithium</td>
<td>Lead</td>
<td>Silver</td>
<td>Gold</td>
<td>Lead</td>
<td>Gold</td>
<td>Gold</td>
<td>Copper</td>
<td>AluminumOxide</td>
<td>AluminumOxide</td>
<td>Lead</td>
<td>Copper</td>
<td>Gold</td>
</tr>
<tr>
<td>Silver</td>
<td>Gold</td>
<td>Quartz</td>
<td>Titanium</td>
<td>AluminumOxide</td>
<td>Magnetite</td>
<td>Lithium</td>
<td></td>
<td>Salt</td>
<td>Lead</td>
<td>Copper</td>
<td>Lead</td>
<td>UraniniteCrystal</td>
<td>Copper</td>
<td>Diamond</td>
<td>Titanium</td>
<td>Lead</td>
<td>Titanium</td>
<td>Lead</td>
<td>Lead</td>
<td>Lead</td>
<td></td>
<td></td>
<td>Quartz</td>
<td>Silver</td>
<td>Lead</td>
</tr>
<tr>
<td>Gold</td>
<td>Lead</td>
<td>Salt</td>
<td>Copper</td>
<td>UraniniteCrystal</td>
<td>Silver</td>
<td>Diamond</td>
<td></td>
<td>Lead</td>
<td>Titanium</td>
<td>Gold</td>
<td>Diamond</td>
<td></td>
<td>Lead</td>
<td>Lithium</td>
<td>Copper</td>
<td>Quartz</td>
<td>Nickel</td>
<td>Titanium</td>
<td>Titanium</td>
<td>Diamond</td>
<td></td>
<td></td>
<td>Salt</td>
<td>Gold</td>
<td>Titanium</td>
</tr>
<tr>
<td>Lead</td>
<td>Salt</td>
<td>Titanium</td>
<td>Salt</td>
<td>Silver</td>
<td></td>
<td>Gold</td>
<td></td>
<td>Silver</td>
<td>Copper</td>
<td>Salt</td>
<td>Lithium</td>
<td></td>
<td>Quartz</td>
<td>Sulphur</td>
<td>Gold</td>
<td>Titanium</td>
<td>AluminumOxide</td>
<td>Diamond</td>
<td>Nickel</td>
<td>Gold</td>
<td></td>
<td></td>
<td>Titanium</td>
<td>Lead</td>
<td>AluminumOxide</td>
</tr>
<tr>
<td></td>
<td>Quartz</td>
<td>Copper</td>
<td>Silver</td>
<td>Lead</td>
<td></td>
<td>Nickel</td>
<td></td>
<td>Gold</td>
<td>Diamond</td>
<td>Lead</td>
<td>Copper</td>
<td></td>
<td>Magnetite</td>
<td>UraniniteCrystal</td>
<td>Lead</td>
<td>Copper</td>
<td>Magnetite</td>
<td>AluminumOxide</td>
<td>Diamond</td>
<td>Lithium</td>
<td></td>
<td></td>
<td>Copper</td>
<td>Diamond</td>
<td>Diamond</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td>Lead</td>
<td>Salt</td>
<td></td>
<td>Silver</td>
<td></td>
<td>Diamond</td>
<td>Gold</td>
<td>Diamond</td>
<td>Sulphur</td>
<td></td>
<td>AluminumOxide</td>
<td>Magnetite</td>
<td>Lithium</td>
<td>Diamond</td>
<td>UraniniteCrystal</td>
<td>Nickel</td>
<td>Lithium</td>
<td>AluminumOxide</td>
<td></td>
<td></td>
<td>Lithium</td>
<td>Lithium</td>
<td>Lithium</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Titanium</td>
<td></td>
<td>Quartz</td>
<td></td>
<td>Lithium</td>
<td>Sulphur</td>
<td>Lithium</td>
<td>Salt</td>
<td></td>
<td>UraniniteCrystal</td>
<td>Salt</td>
<td>AluminumOxide</td>
<td>Lithium</td>
<td>Lithium</td>
<td>Sulphur</td>
<td>AluminumOxide</td>
<td>UraniniteCrystal</td>
<td></td>
<td></td>
<td>Diamond</td>
<td>AluminumOxide</td>
<td>UraniniteCrystal</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Titanium</td>
<td></td>
<td></td>
<td>AluminumOxide</td>
<td>Quartz</td>
<td>AluminumOxide</td>
<td></td>
<td>Uranium</td>
<td>AluminumOxide</td>
<td></td>
<td>Magnetite</td>
<td>Uranium</td>
<td>Lithium</td>
<td>Magnetite</td>
<td>Silver</td>
<td></td>
<td></td>
<td></td>
<td>Salt</td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Uranium</td>
<td></td>
<td></td>
<td>Silver</td>
<td>AluminumOxide</td>
<td>Titanium</td>
<td></td>
<td>Salt</td>
<td></td>
<td></td>
<td>AluminumOxide</td>
<td></td>
<td>Uranium</td>
<td>Sulphur</td>
<td>Nickel</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Lead</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>UraniniteCrystal</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Copper</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Copper</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Magnetite</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>AluminumOxide</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>


<br>

<h2>Allowed TechTypes</h2>

<table>
<tr>
    <th>Allowed TechTypes</th>
    <th>Friendly Name</th>
</tr>
<tr>
    <td>AluminumOxide</td>
    <td>Ruby</td>
</tr>
<tr>
    <td>Sulphur</td>
    <td>Sulphur</td>
</tr>
<tr>
    <td>Diamond</td>
    <td>Diamond</td>
</tr>
<tr>
    <td>Kyanite</td>
    <td>Kyanite</td>
</tr>
<tr>
    <td>Lead</td>
    <td>Lead</td>
</tr>
<tr>
    <td>Lithium</td>
    <td>Lithium</td>
</tr>
<tr>
    <td>Magnetite</td>
    <td>Magnetite</td>
</tr>
<tr>
    <td>Nickel</td>
    <td>Nickel</td>
</tr>
<tr>
    <td>Quartz</td>
    <td>Quartz</td>
</tr>
<tr>
    <td>Silver</td>
    <td>Silver</td>
</tr>
<tr>
    <td>UraniniteCrystal</td>
    <td>Uranium</td>
</tr>
<tr>
    <td>Salt</td>
    <td>Salt</td>
</tr>
<tr>
    <td>Titanium</td>
    <td>Titanium</td>
</tr>
<tr>
    <td>Copper</td>
    <td>Copper</td>
</tr>
<tr>
    <td>Gold</td>
    <td>Gold</td>
</tr>
<tr>
    <td>LimestoneChunk</td>
    <td>Limestone Outcrop</td>
</tr>
<tr>
    <td>Sand_DD</td>
    <td>Sand</td>
</tr>
<tr>
    <td>ShaleChunk</td>
    <td>Shale Outcrop</td>
</tr>
<tr>
    <td>SandstoneChunk</td>
    <td>Sandstone Outcrop</td>
</tr>
<tr>
    <td>DrillableSalt</td>
    <td>Salt Resource</td>
</tr>
<tr>
    <td>DrillableQuartz</td>
    <td>Quartz Resource</td>
</tr>
<tr>
    <td>DrillableCopper</td>
    <td>Copper Resource</td>
</tr>
<tr>
    <td>DrillableTitanium</td>
    <td>Titanium Resource</td>
</tr>
<tr>
    <td>DrillableLead</td>
    <td>Lead Resource</td>
</tr>
<tr>
    <td>DrillableSilver</td>
    <td>Silver Resource</td>
</tr>
<tr>
    <td>DrillableDiamond</td>
    <td>Diamond Resource</td>
</tr>
<tr>
    <td>DrillableGold</td>
    <td>Gold Resource</td>
</tr>
<tr>
    <td>DrillableMagnetite</td>
    <td>Magnetite Resource</td>
</tr>
<tr>
    <td>DrillableLithium</td>
    <td>Lithium Resource</td>
</tr>
<tr>
    <td>DrillableAluminumOxide</td>
    <td>Ruby Resource</td>
</tr>
<tr>
    <td>DrillableNickel</td>
    <td>Nickel Resource</td>
</tr>
<tr>
    <td>DrillableSulphur</td>
    <td>Sulphur Resource</td>
</tr>
<tr>
    <td>DrillableKyanite</td>
    <td>Kyanite Resource</td>
</tr>
</table>

