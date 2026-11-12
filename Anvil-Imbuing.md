# Anvil Weapon Imbuing

For players who prefer close-quarters melee combat over ranged spellcasting, the **Anvil Imbuing System** allows you to infuse any standard sword with an elemental essence, empowering your strikes with elemental aura applications.

---

## How to Imbue Swords

Imbuing requires no complex enchanting setup and consumes standard anvil levels:

1. Place an <img src="https://minecraft.wiki/images/Anvil_JE2_BE2.png" width="18" height="18" /> **Anvil** and open its interface.
2. Place any sword (Wooden, Stone, Iron, Golden, Diamond, or Netherite) in the first slot.
3. Place an **Elemental Essence** of your choice in the second slot.
4. Retrieve the imbued elemental sword from the output slot.

<div align="center">
  <table>
    <tr>
      <td align="center"><b>Slot 1 (Weapon)</b><br/><img src="https://minecraft.wiki/images/Diamond_Sword_JE3_BE3.png" width="32" height="32" /><br/>Diamond Sword</td>
      <td align="center"><b>+</b></td>
      <td align="center"><b>Slot 2 (Essence)</b><br/><img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/cryo_element.png" width="32" height="32" /><br/>Cryo Essence</td>
      <td align="center"><b>➔</b></td>
      <td align="center"><b>Output (Imbued Weapon)</b><br/><img src="https://minecraft.wiki/images/Diamond_Sword_JE3_BE3.png" width="32" height="32" /><br/><b>Cryo-Imbued Diamond Sword</b></td>
    </tr>
  </table>
</div>

---

## Elemental Properties on Melee Strike

| Blade Infusion | Essence Used | On-Hit Effect |
| :--- | :---: | :--- |
| **Pyro Blade** | <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/pyro_element.png" width="16" height="16" /> | Applies Pyro aura on hit and ignites the target. Striking a wet enemy instantly triggers a **1.5x Vaporize** reaction. |
| **Cryo Blade** | <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/cryo_element.png" width="16" height="16" /> | Applies Cryo aura on hit, slowing movement speed. Striking an entity standing in water or rain **freezes them solid** immediately. |
| **Electro Blade** | <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/electro_element.png" width="16" height="16" /> | Applies Electro aura on hit, delivering paralyzing shocks. Arcs lightning to all nearby wet entities upon impact. |
| **Dendro Blade** | <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/dendro_element.png" width="16" height="16" /> | Applies Dendro aura on hit. Striking a wet enemy immediately drops a **Dendro Core** at their feet. |
| **Hydro Blade** | <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/hydro_element.png" width="16" height="16" /> | Constantly maintains the Wet status on targets, preparing them for follow-up elemental spells. |
| **Anemo Blade** | <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/anemo_element.png" width="16" height="16" /> | Each sweep attack swirls the target's active elemental aura outward to all surrounding enemies. |
| **Geo Blade** | <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/shared-resources/assets/velorise_staves/textures/item/geo_element.png" width="16" height="16" /> | Delivers heavy crushing blows that trigger **Shatter** against frozen enemies and produce Crystallize shield shards. |

---

## In-Game Demonstration

The following clip illustrates imbuing a sword with **Cryo Essence** at an anvil, then striking a zombie standing in water to trigger an immediate freeze:

<div align="center">
  <img src="https://raw.githubusercontent.com/hungbbdzz/velorise-staves/main/docs/showcase/cryo_imbued_sword_freeze.gif" width="480" alt="Cryo Sword Freeze Demo" />
</div>

---

## Dual-Wielding Combat Strategies

* **Frost Staff (Off-Hand) + Pyro Blade (Main-Hand):**
  * Cast **Frostbolt Wand** from range to chill or freeze an approaching mob.
  * Close the distance and strike with your **Pyro-Imbued Sword** to trigger a devastating **2.0x Forward Melt** melee hit.
* **Webcaster (Off-Hand) + Electro Blade (Main-Hand):**
  * Cast **Webcaster** to root an aggressive mob and apply Dendro.
  * Execute rapid melee strikes with your **Electro-Imbued Sword** to induce the **Quicken** state, followed by bonus damage from **Aggravate**.
