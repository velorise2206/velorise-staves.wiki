# Velorise's Staves & Elements Documentation

<div align="center">
  <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/omni_staff.png" width="64" height="64" alt="Omni Staff" />
  <p><i>A dynamic, environment-interactive elemental combat and magic framework for Minecraft.</i></p>

  <p>
    <a href="https://modrinth.com/mod/velorises-staves-elements"><img src="https://img.shields.io/badge/Modrinth-Release-00AF5C?style=flat-square&logo=modrinth&logoColor=white" alt="Modrinth" /></a>
    <a href="https://www.curseforge.com/minecraft/mc-mods/velorises-staves-elements"><img src="https://img.shields.io/badge/CurseForge-Release-F16436?style=flat-square&logo=curseforge&logoColor=white" alt="CurseForge" /></a>
    <img src="https://img.shields.io/badge/Minecraft-1.20.1%20%7C%201.21.1-blue?style=flat-square" alt="Versions" />
  </p>
</div>

---

## Overview

**Velorise's Staves & Elements** transforms combat in Minecraft from basic sword spamming and bow shooting into an intricate, responsive elemental magic system inspired by modern Action-RPGs.

Instead of generic magic projectiles that simply apply flat damage or vanilla potion effects, Velorise's Staves implements a dedicated **Elemental Gauge Theory (EGT)** engine:

* **7 Arcane Elements + Omni Essence:** <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/pyro.png" width="16" height="16" /> Pyro, <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/hydro.png" width="16" height="16" /> Hydro, <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/cryo.png" width="16" height="16" /> Cryo, <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/electro.png" width="16" height="16" /> Electro, <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/dendro.png" width="16" height="16" /> Dendro, <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/anemo.png" width="16" height="16" /> Anemo, <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/geo.png" width="16" height="16" /> Geo, and <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/element/omni.png" width="16" height="16" /> Omni.
* **15+ Chain Reactions:** Multiplicative damage (Vaporize, Melt), persistent stuns (Frozen, Shatter), cascading area-of-effect shocks (Electro-Charged), and organic seed explosions (Bloom, Hyperbloom, Burgeon).
* **13 Distinct Arcane Staves:** From the long-range beam of the Guardian Lens to the prismatic companion orb of the Omni Staff.
* **Anvil Weapon Imbuing:** Infuse standard swords (Iron, Diamond, Netherite) with elemental essences on an anvil to trigger aura applications upon melee impact.
* **Physical World Interactions:** Electrify entire bodies of water, freeze water surfaces into temporary ice bridges, summon climbable Geo pillars, and resonate with Sculk sensors.

---

## Quick Start Guide

<div align="center">
  <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/docs/showcase/vaporize.gif" width="480" alt="Vaporize Demo" />
  <br/><sub><i>Applying Hydro to wet an enemy, followed by a Pyro strike to trigger a 2.0x Forward Vaporize multiplier.</i></sub>
</div>

### Step 1: Collecting Elemental Essences
Defeat mobs that naturally channel elemental properties or possess innate mutations:
* <img src="https://minecraft.wiki/images/Blaze_JE2_BE1.png" width="18" height="18" /> **Blazes & Magma Cubes** drop <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/pyro_element.png" width="16" height="16" /> **Pyro Essence**.
* <img src="https://minecraft.wiki/images/Drowned_JE2_BE1.png" width="18" height="18" /> **Drowned & Guardians** drop <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/hydro_element.png" width="16" height="16" /> **Hydro Essence**.
* <img src="https://minecraft.wiki/images/Stray_JE1_BE1.png" width="18" height="18" /> **Strays & Polar Bears** drop <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/cryo_element.png" width="16" height="16" /> **Cryo Essence**.
* <img src="https://minecraft.wiki/images/Creeper_JE2_BE1.png" width="18" height="18" /> **Charged Creepers & Lightning-struck mobs** drop <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/electro_element.png" width="16" height="16" /> **Electro Essence**.

### Step 2: Crafting Your First Staff
Combine an Elemental Essence with standard crafting ingredients (such as Blaze Rods, Iron Ingots, or Ender Pearls) at a Crafting Table.
* Recommended starter staves: **Frostbolt Wand** (Cryo) for crowd control and slowing fast mobs, or **Inferno Rod** (Pyro) for high single-target burst damage.

### Step 3: Assembling the Elemental Codex
Place **1 Standard Book** in the center of a Crafting Table surrounded by **4 Elemental Essences** of any type to assemble the <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/elemental_codex.png" width="16" height="16" /> **Elemental Codex**. Right-clicking with this book opens an interactive encyclopedia in-game detailing all recipes, reaction multipliers, and staff properties.

---

## Controls & Keybindings

| Action | Default Input | Description |
| :--- | :--- | :--- |
| **Cast Primary Spell** | `Right-Click` | Discharges the elemental projectile or channeled beam of the equipped staff. |
| **Charge Spell** | `Hold Right-Click` | Gathers arcane power to extend projectile velocity, range, or explosion radius. |
| **Open Omni Wheel** | `R` or `Shift + Right-Click` | Opens the radial elemental selector for the Omni Staff to switch elements instantly. |
| **Recall to Bed** | `Hold Right-Click` (Magic Mirror) | Channels spatial recall energy to teleport safely back to your respawn point. |

---

## Wiki Directory

* **[Elements & Reactions](Elements-and-Reactions)**: Comprehensive breakdown of all 15+ reactions, damage scaling equations, and aura duration mechanics.
* **[Staves & Weapons](Staves-List)**: In-depth analysis of the 13 base staves and their Netherite-tier upgrades.
* **[Anvil Weapon Imbuing](Anvil-Imbuing)**: Guide to infusing swords with elemental properties at an anvil.
* **[Environmental Interactions](Environmental-Interactions)**: Details on electrified water, temporary frost walking, Geo pillars, and Sculk resonance.
* **[Relics & Utilities](Relics-and-Utilities)**: Documentation for the Magic Mirror, Void Translocator, and Crystallize shields.
* **[Configuration Guide](Configuration-Guide)**: Complete documentation of server and client configuration options.
* **[FAQ & Compatibility](FAQ-and-Compatibility)**: Multiplayer support, mod compatibility (JEI, Jade, Better Combat), and shader performance.
