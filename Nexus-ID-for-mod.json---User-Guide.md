<h1 align="center">NEXUS ID FOR MOD.JSON</h1>

<p align="center"><strong>USER MANUAL 1.0.0 rev 3</strong></p>

<p align="center">A simple yet effective way to provide your Nexus Mods ID with your mods.</p>

<!-- <p align="center"><img src="https://i.imgur.com/IUyojDm.png"></p> -->

<h1>Introduction</h1>

<p>In September 2020 we introduced the new optional property <code>NexusId</code> for mod.json, with which it is possible to establish a relationship between a mod and the associated Nexus mod page. This means that applications are conceivable in which the link to the corresponding Nexus Mod page is required. <a href="https://www.nexusmods.com/subnautica/mods/262">QMod SAM</a> is an example. With this tool, the appropriate Nexus page can be called up via the context menu of a mod. This tool can also be used to check for new versions of a mod. Both functions, i.e. calling up the associated Nexus page of the mod and the online version check, are made possible by defining the NexusId. In the future, other application possibilities are also conceivable, which result from the combination of NexusId and Nexus API.</p>

<br>

<b>Example of QMod SAM (Simple Activation Manager) using implementing Nexus ID.</b>
<p align="left"><img src="https://i.postimg.cc/MGpKtT9L/SAM-1-7-0.png"></p>

<br>

<h2>Reference for mod.json</h2>

<p align="left"><img src="https://i.postimg.cc/CMsvryhc/image.png"></p>

<p>{game_id} = Subnautica / BelowZero</p>
<p>{nexus_id} =  The last numeric part of a Nexus mod page URL.</p>

<p>If the mod was only created for Subnautica, then <code>Subnautica</code> must be defined as the key name at {game_id}. Accordingly, <code>BelowZero</code> must be defined as the key name for {game_id} if the mod was only created for Below Zero. If the mod was created for both games and there is also a Nexus page for each game, then both keys must also be present, i.e. both <code>Subnautica</code> and <code>BelowZero</code>. Below are three examples that cover all scenarios.</p>

<br>

<h2>Example "AlterraGen" - Subnautica:</h2>
<p><a href="https://www.nexusmods.com/subnautica/mods/564">https://www.nexusmods.com/subnautica/mods/564</a></p>

<br>

<p><b>Mod JSON:</b></p>
<p align="left"><img src="https://i.postimg.cc/rw7w2kPX/image.png"></p>

<p>Copy & Paste:
<pre><code>  "NexusId": {
    "Subnautica": ""
  }</code></pre></p>

<br>

<h2>Example "Below Zero Seamoth" - Below Zero</h2>
<p><a href="https://www.nexusmods.com/subnauticabelowzero/mods/17">https://www.nexusmods.com/subnauticabelowzero/mods/17</a></p>

<br>

<p><b>Mod JSON:</b></p>
<p align="left"><img src="https://i.postimg.cc/DyvVjwnp/image.png"></p>

<p>Copy & Paste:
<pre><code>  "NexusId": {
    "BelowZero": ""
  }</code></pre></p>

<br>

<h2>Example "PowerOrder" - Subnautica & Below Zero:</h2>
<p><a href="https://www.nexusmods.com/subnautica/mods/547">https://www.nexusmods.com/subnautica/mods/547</a></p>
<p><a href="https://www.nexusmods.com/subnauticabelowzero/mods/104">https://www.nexusmods.com/subnauticabelowzero/mods/104</a></p>

<br>

<p><b>Mod JSON:</b></p>
<p align="left"><img src="https://i.postimg.cc/RCTyHxK7/image.png"></p>

<p>Copy & Paste:
<pre><code>  "NexusId": {
    "Subnautica": "",
    "BelowZero": ""
  }</code></pre></p>
