<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><img src="https://img.shields.io/badge/Requires-Dasik_Library_%3E%3D1.8.38-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server_%26_Client-success?style=for-the-badge" alt="Server &amp; Client">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0">
  <img src="https://img.shields.io/badge/Minecraft-1.20.1_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.3">
  <img src="https://img.shields.io/badge/Minecraft-1.20.1_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.3">
  <img src="https://img.shields.io/badge/Minecraft-1.20.1_to_26.3-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.3">
</p>
<h2>🛡️ Durability Multiplier</h2>
<blockquote><p><strong>"Stop babysitting your tools. Multiply durability or go God Mode — it's just a GameRule away."</strong></p></blockquote>
<hr>
<h2>📖 Introduction</h2>
<p>Crafting top-tier Diamond or Netherite gear, enchanting it with Mending and Unbreaking, and grinding hundreds of hours of survival — only to watch your durability bar drain in a single quarry run. Vanilla tool degradation punishes dedication.</p>
<p><strong>Durability Multiplier</strong> eliminates equipment burnout under the <strong>Instant Gratification</strong> design philosophy. Rather than altering item NBT data or breaking save compatibility, it intercepts durability damage at the source using a single lightweight <code>ItemStack.hurtAndBreak</code> Mixin. Every durability drain event is scaled by a server-wide percentage multiplier you control — no NBT edits, no world corruption, safe to add or remove at any time.</p>
<blockquote><p><strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (e.g. MC 26.2, MC 26.3). Please download the exact build that matches your Minecraft installation. <strong>Survival World Safe:</strong> Safe to add or remove at any time! Gear scales dynamically at runtime; no permanent item NBT or save file changes.</p></blockquote>
<p>Part of the <strong>Instant Gratification Collection</strong> — mods that respect your time.</p>
<hr>
<h2>✨ Features</h2>
<h3>🔢 Percentage-Based Durability Scaling</h3>
<p>The core mechanic uses integer <strong>percentage values</strong> rather than arbitrary multipliers:</p>
<ul>
  <li><strong>100%</strong> = vanilla durability (no change)</li>
  <li><strong>200%</strong> = 2x durability (items last twice as long)</li>
  <li><strong>400%</strong> = 4x durability</li>
  <li><strong>50%</strong> = half durability (items wear faster)</li>
  <li><strong>-1</strong> = Single-Use / Glass Mode (item breaks on first use)</li>
</ul>
<p>The default is <strong>200%</strong> (2x global durability) — a balanced vanilla+ baseline that doubles tool lifespans without making gear feel free.</p>
<h3>♾️ Three Durability Modes Per Category</h3>
<p>Every item category supports three independent modes, configurable via GameRule:</p>
<table>
  <thead>
    <tr>
      <th>Mode</th>
      <th>GameRule Type</th>
      <th>Effect</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Percentage</strong> (<code>ig:dm_percent_*</code>)</td>
      <td><code>Integer</code></td>
      <td>Scale durability. 100 = vanilla, 200 = 2x, 50 = 0.5x, -1 = single-use</td>
    </tr>
    <tr>
      <td><strong>Infinity / God Mode</strong> (<code>ig:dm_infinity_*</code>)</td>
      <td><code>Boolean</code></td>
      <td>Item never takes damage. Overrides percentage.</td>
    </tr>
    <tr>
      <td><strong>Single-Use / Glass Mode</strong> (<code>ig:dm_single_use_*</code>)</td>
      <td><code>Boolean</code></td>
      <td>Item breaks on first use. Overrides percentage.</td>
    </tr>
  </tbody>
</table>
<h3>🗂️ Fine-Grained Category Hierarchy</h3>
<p>Control each gear type independently with a clean priority chain: <strong>per-item override → sub-type → category group → global fallback</strong>.</p>
<p><strong>Weapons:</strong> Swords, Spears, Tridents, Maces, Bows, Crossbows, Shields <strong>Tools:</strong> Pickaxes, Axes, Shovels, Hoes, Shears, Fishing Rods, Brushes, Flint &amp; Steel <strong>Armor:</strong> Helmets, Chestplates, Leggings, Boots <strong>Flight:</strong> Elytra</p>
<h3>🧩 Modded Item Support</h3>
<p>Durability Multiplier auto-discovers all damageable modded items from other mods at startup via <code>DynamicRegistryScanner</code>. Each mod item gets its own dynamic GameRules (<code>ig:percent_<namespace>_<path></code>, <code>ig:infinity_<namespace>_<path></code>, <code>ig:single_use_<namespace>_<path></code>), giving you per-item surgical control over every modded tool and weapon.</p>
<h3>💬 Durability Tooltip</h3>
<p>An optional in-game tooltip displays the active multiplier or mode label on every affected item. Toggle with <code>ig:dm_show_tooltip</code>. Display format is configurable: <strong>ADAPTIVE</strong> (auto-switches between <code>Nx</code> and <code>%</code>), <strong>PERCENTAGE</strong>, or <strong>MULTIPLIER</strong>.</p>
<h3>⚙️ Optional Config GUI</h3>
<p>Install <strong>ModMenu</strong> + <strong>YetAnotherConfigLib</strong> (optional, not required) for a full in-game config screen without needing to edit JSON files or use commands.</p>
<hr>
<h2>🎮 GameRule Reference</h2>
<p>Set any rule in-game with <code>/gamerule <key> <value></code>. No server restart required.</p>
<h3>Global &amp; Category Rules</h3>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Type</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ig:dm_percent_global</code></td>
      <td><code>Integer</code></td>
      <td><code>200</code></td>
      <td>Global fallback for all items (100 = vanilla, 200 = 2x, -1 = single-use)</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_weapons</code></td>
      <td><code>Integer</code></td>
      <td><code>0</code></td>
      <td>Weapon category fallback (0 = defer to global)</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_tools</code></td>
      <td><code>Integer</code></td>
      <td><code>0</code></td>
      <td>Tool category fallback</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_armor</code></td>
      <td><code>Integer</code></td>
      <td><code>0</code></td>
      <td>Armor category fallback</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_elytra</code></td>
      <td><code>Integer</code></td>
      <td><code>0</code></td>
      <td>Elytra-specific percentage</td>
    </tr>
    <tr>
      <td><code>ig:dm_infinity_global</code></td>
      <td><code>Boolean</code></td>
      <td><code>false</code></td>
      <td>God Mode for all items</td>
    </tr>
    <tr>
      <td><code>ig:dm_single_use_global</code></td>
      <td><code>Boolean</code></td>
      <td><code>false</code></td>
      <td>Glass Mode for all items</td>
    </tr>
    <tr>
      <td><code>ig:dm_show_tooltip</code></td>
      <td><code>Boolean</code></td>
      <td><code>true</code></td>
      <td>Show active multiplier in item tooltip</td>
    </tr>
  </tbody>
</table>
<h3>Sub-Type Rules (Weapons)</h3>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Items</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ig:dm_percent_swords</code></td>
      <td>Swords</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_spears</code></td>
      <td>Spears</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_tridents</code></td>
      <td>Tridents</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_maces</code></td>
      <td>Maces</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_bows</code></td>
      <td>Bows</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_crossbows</code></td>
      <td>Crossbows</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_shields</code></td>
      <td>Shields</td>
    </tr>
  </tbody>
</table>
<h3>Sub-Type Rules (Tools)</h3>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Items</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ig:dm_percent_pickaxes</code></td>
      <td>Pickaxes</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_axes</code></td>
      <td>Axes</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_shovels</code></td>
      <td>Shovels</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_hoes</code></td>
      <td>Hoes</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_shears</code></td>
      <td>Shears</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_fishing_rods</code></td>
      <td>Fishing Rods</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_brushes</code></td>
      <td>Brushes</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_flint_and_steel</code></td>
      <td>Flint &amp; Steel</td>
    </tr>
  </tbody>
</table>
<h3>Sub-Type Rules (Armor)</h3>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Items</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ig:dm_percent_helmets</code></td>
      <td>Helmets</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_chestplates</code></td>
      <td>Chestplates</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_leggings</code></td>
      <td>Leggings</td>
    </tr>
    <tr>
      <td><code>ig:dm_percent_boots</code></td>
      <td>Boots</td>
    </tr>
  </tbody>
</table>
<blockquote><p>All <code><em>percent</em></code> rules have an <code><em>infinity</em></code> and <code>_single_use_</code> twin. Example: <code>ig:dm_infinity_elytra</code>, <code>ig:dm_single_use_swords</code>.</p></blockquote>
<hr>
<h2>📦 Setup &amp; Configuration</h2>
<h3>Step 1: Install</h3>
<ol>
  <li>Install <strong>Fabric Loader</strong> and <strong>Fabric API</strong> for your Minecraft version.</li>
  <li>Install <strong><a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary">Dasik Library</a></strong> <code>>=1.8.38</code> (required dependency).</li>
  <li>Drop <code>durability-multiplier-x.y.z+<version>.jar</code> into your <code>mods/</code> folder.</li>
  <li>Launch your game or server. All damageable items immediately use the active durability percentage!</li>
</ol>
<h3>Step 2: Customize via GameRule</h3>
<p>I recommend these balanced vanilla+ starting points:</p>
<ul>
  <li>Tools: <code>/gamerule ig:dm_percent_tools 300</code> — smooth quarrying without constant trips</li>
  <li>Elytra: <code>/gamerule ig:dm_percent_elytra 500</code> — long-range exploration</li>
  <li>Armor: <code>/gamerule ig:dm_percent_armor 200</code> — fair combat wear</li>
</ul>
<p>For hardcore RPG or roguelike packs, try Glass Mode: <code>/gamerule ig:dm_single_use_global true</code> — every item breaks after one use.</p>
<h3>Step 3: Config File</h3>
<p>Settings are also editable in <code>config/durability-multiplier.json</code>. Install <strong>ModMenu</strong> + <strong>YACL</strong> for an in-game GUI.</p>
<hr>
<h2>🤝 Support &amp; Community</h2>
<p>I'm an independent solo developer creating lightweight, vanilla-enhancing mods that respect your time and game performance. If Durability Multiplier saves your gear, consider supporting future development:</p>
<p align="center">
  <a href="https://ko-fi.com/rifaditya"><img src="https://img.shields.io/badge/Ko--fi-Support_on_Ko--fi-F16061?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Support on Ko-fi"></a>
  <a href="https://sociabuzz.com/rifaditya"><img src="https://img.shields.io/badge/SocioBuzz-Support_Creator-00A651?style=for-the-badge" alt="Support on SocioBuzz"></a>
  <a href="https://saweria.co/rifaditya"><img src="https://img.shields.io/badge/Saweria-Support_Local-FFA500?style=for-the-badge" alt="Support on Saweria"></a>
</p>
<blockquote><p>🇮🇩 Indonesian supporters can support my work directly using local payment options (<strong>GoPay, OVO, Dana, QRIS, LinkAja</strong>) via <strong>Saweria</strong> or <strong>SocioBuzz</strong>!</p></blockquote>
<p>Join my official Discord community for live development updates, early test builds, and friendly support:</p>
<ul>
  <li>💬 <strong>Discord Community:</strong> https://discord.gg/EV99bgAFqb</li>
</ul>
<hr>
<h2>🗒️ Metadata &amp; Permissions</h2>
<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Mod Name</strong></td>
      <td>Durability Multiplier</td>
    </tr>
    <tr>
      <td><strong>Namespace / Mod ID</strong></td>
      <td><code>durability-multiplier</code></td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Side Safety</strong></td>
      <td>Server &amp; Client (Server-Authoritative)</td>
    </tr>
    <tr>
      <td><strong>Required Dependency</strong></td>
      <td><a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary">Dasik Library</a> <code>>=1.8.38</code></td>
    </tr>
    <tr>
      <td><strong>Optional</strong></td>
      <td>ModMenu, YetAnotherConfigLib (in-game GUI)</td>
    </tr>
    <tr>
      <td><strong>Source Code</strong></td>
      <td>Available on direct request via <a href="https://discord.gg/EV99bgAFqb">Discord</a> or email (<code>dasikigaijinn.dev@gmail.com</code>)</td>
    </tr>
    <tr>
      <td><strong>Issue Tracker</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Discord Support</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>📦 Modpack Permissions &amp; Distribution:</strong> You are fully welcome to include this mod in any modpack on any platform! However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is strictly prohibited. <strong>🔑 License &amp; Fork Guidelines (No Zero-Change Re-uploads):</strong> This project is open-source under <a href="https://rifaditya.github.io/DSRL/"><strong>DSRL v1.0</strong></a>. You are fully encouraged to inspect the code, learn from it, and fork the repository to create genuine modifications, substantial feature expansions, or community ports — provided your project remains open-source under <strong>DSRL v1.0</strong> with proper attribution. Straight 1:1 re-uploads, clone forks with no meaningful functional changes, or re-publishing identical builds under different project names are strictly forbidden.</p></blockquote>
<hr>
<div align="center">

<strong>Made with ❤️ for the Minecraft community</strong>

*Part of the Instant Gratification Collection*

</div>