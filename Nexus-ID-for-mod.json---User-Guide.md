<h1 align="center">NEXUS ID FOR MOD.JSON</h1>

<p align="center"><strong>USER MANUAL 1.0.0</strong></p>

<p align="center">A simple yet effective way to provide your nexusmods ID with you mods.</p>

<!-- <p align="center"><img src="https://i.imgur.com/IUyojDm.png"></p> -->

<h1>Introduction</h1>

<p>In September 2020 we introduced the new optional property `NexusId` for mod.json, with which it is possible to establish a relationship between a mod and the associated Nexus mod page. This means that applications are conceivable in which the link to the corresponding Nexus Mod page is required. <a href="https://www.nexusmods.com/subnautica/mods/262">QMod SAM</a> is an example. With this tool, the appropriate Nexus page can be called up via the context menu of a mod.</p>

<br>

<b>Example of Qmods SAM (Simple Activation Manager) using implementing nexus ID.</b>
<p align="left"><img src="https://i.postimg.cc/MKJVf5hV/image.png"></p>

<br>

<h2>Reference for mod.json</h2>

<p align="left"><img src="https://i.postimg.cc/CMsvryhc/image.png"></p>

<p><span style="color: blue">{game_id}</span> = Subnautica / BelowZero</p>
<p><span style="color: blue">{nexus_id}</span> =  The last numeric part of a Nexus mod page URL.</p>

<p>If the mod was only created for Subnautica, `Subnautica` must be defined as the value for `{game_id}`. If the mod was only created for Below Zero, `BelowZero` must be defined as the value for `{game_id}`. If the mod is suitable for both games and there are separate Nexus pages for both games, both `Subnautica` and `BelowZero` must be defined.</p>

<br>

<h2>Example "AlterraGen" - Subnautica:</h2>
<p>https://www.nexusmods.com/subnautica/mods/564</p>

<br>

<p><b>Mod JSON:</b></p>
<p align="left"><img src="https://i.postimg.cc/rw7w2kPX/image.png"></p>

<br>

<h2>Example "Below Zero Seamoth" - Below Zero</h2>
<p>https://www.nexusmods.com/subnauticabelowzero/mods/17</p>

<br>

<p><b>Mod JSON:</b></p>
<p align="left"><img src="https://i.postimg.cc/DyvVjwnp/image.png"></p>

<br>

<h2>Example "PowerOrder" - Subnautica & Below Zero:</h2>
<p>https://www.nexusmods.com/subnautica/mods/547</p>
<p>https://www.nexusmods.com/subnauticabelowzero/mods/104</p>

<br>

<p><b>Mod JSON:</b></p>
<p align="left"><img src="https://i.postimg.cc/RCTyHxK7/image.png"></p>