# Curious Expedition OP Mod (`OPgear`)

`OPgear` is an overpowered mod for **Curious Expedition 1**.

Originally created by tweaking and combining other OP mods into a fresh codebase, v1.0 streamlines the entire mod to eliminate inventory bloat while making **every obtainable item in Curious Expedition 1** accessible—and expands the roster to **8 playable OP explorers**.

---

## Playable Characters

All 8 characters are unlocked from the start, begin with `20–25` Health, `6` base carrying capacity, `8` combat dice, a tailored starting trek, the **Master OP Chest**, and a unique **Signature OP Perk** (which can also appear as a level-up perk between expeditions).

| Explorer | Title | Starting Companions | Signature Starting Kit | Signature Perk |
| :--- | :--- | :--- | :--- | :--- |
| **OP Character** | Overpowered Legend | Lizard Warrior, Raptor | Master OP Chest, OP Chocolate, 2× OP Supplies Bag | **OP Legend** (`+150` Sanity, `+10` Combat Rolls, `+1.0` View Distance) |
| **OP Master Blaster** | Demolition Maniac | Mountain Trooper, Scottish Soldier | Master OP Chest, 50× Green Bomb, 50× Doom Bomb, 2× OP Supplies Bag | **Master Blaster** (`+3` Blast Radius, `+2.0` View Distance, `+100` Sanity) |
| **OP Dude** | Gadget Guru | Lizard Shaman, Tortoise | Master OP Chest, OP Glasses, OP Watch, OP Chocolate, OP Radar, OP Portal Gun | **Totally OverPowered** (`+1.5` View Distance, `+150` Sanity, `+10` Combat Rolls) |
| **OP Beastmaster** | Apex Beastmaster | Elephant, Raptor, White Sabertooth | Master OP Chest, OP Watch, Whip, Tuned Bongos, Raptor Egg, Tortoise Egg | **Apex Beastmaster** (`+10` Animal Capacity, `+6` Max Party Size, `+120` Sanity, `+50%` Health Regen) |
| **OP Arcanist** | Eldritch Archmage | Lizard Shaman, Cultist | Master OP Chest, OP Portal Gun, Necronomicon, Obsidian Mirror, Wadjet Eye, 3× OP Arcana Bag | **Eldritch Archmage** (`+200` Sanity, `+2.0` View Distance, `+5` Stone Circle Bonus, `+6` Combat Rolls) |
| **OP Tycoon** | Grand Tycoon | Trader, Native Scout, Camel | Master OP Chest, OP Glasses, OP Radar, Amulet of Yendor, Abacus, 3× OP Vault Bag | **Grand Tycoon** (`+2.5` View Distance, `+50%` Fame, `+10` Standing, `-50%` Travel Cost, `+100%` Compass, `+100` Sanity) |
| **OP Gunslinger** | Deadeye Gunslinger | British Soldier, Scottish Soldier | Master OP Chest, Tesla Gun, Loki Gun, Improved Rifle, Improved Shotgun, 20× Marked Ammo, 3× OP Arsenal Bag | **Deadeye Gunslinger** (`+10` Gun Damage, `+12` Combat Rolls, `+100` Sanity) |
| **OP Alchemist** | Grand Alchemist | Cook, Native Shaman, Water Buffalo | Master OP Chest, OP Chocolate, 10× First Aid, 30× Mushrooms, 2× OP Supplies Bag | **Grand Alchemist** (`+50` Mushroom Sanity, `+30` Cook Sanity, `+100%` Health Regen, `+150` Sanity, `+10` Loyalty) |

> **No Chest Spam:** Every OP signature perk automatically restores a **Master OP Chest** every 10 days *only* if you don't already have one in your inventory (`reqItems: { it-opchest: 0 }`).

---

## Master OP Chest & Consolidated Bags

To eliminate inventory clutter, the old **3 chests + 10 bags** have been streamlined down to **1 reusable Master OP Chest + 4 consolidated grab-bags**, while expanding item coverage to **100% of all obtainable vanilla items** (plus rare butterflies).

### Master OP Chest (`it-opchest`)
- **`+50` Carrying Capacity** (weightless, non-stacking bonus).
- **Reusable (`removeItem: false`)** — you only ever need one in your inventory, and it is also available for free at Harbors, Missions, Slavers, Shaman Huts, and Polar Stations so vanilla explorers can use it too.
- Clicking it opens an **interactive category menu** with **loot picker windows**, letting you hand-pick only the exact items you want with zero inventory bloat:
  1. **OP Gear, Bombs & Bags** — All OP artifacts, Doom/Green Bombs, Dynamite, and the 4 consolidated bags.
  2. **Supplies, Food & Travel** — All food/sanity rations, travel aids, snowshoes, water, camp sites, flares, weather balloons, canvas, trading items, abacus, and polar station tickets.
  3. **Weapons, Optics & Instruments** — All firearms (normal & improved), Tesla Gun, Loki Gun, spear, whip, ammo/marked ammo, optics, drums, flutes, fireworks, totem sticks, and pumpkin lantern.
  4. **Magic, Mushrooms & Tome Pages** — All 5 mushrooms, all 4 pendulums (including Amulet of Yendor), Necronomicon, Obsidian Mirror, Crystal Ball, Wadjet Eye, Blood Crown, Voodoo Doll, Mini Puppets, Metal Cubes, Moon Stones, and all **22 Tome Pages**.
  5. **Treasures, Paintings & Collections** — All 19 golden treasures, Mummy, Jewels, Anthropological Studies, all 12 Paintings (Tiers 1–4), and a **Collect Rare Butterflies (+5)** action.
  6. **Animal Trophies & Pelts** — All 10 pelts/skins and all 14 beast trophies, tusks, horns, teeth, paws, and skulls.
  7. **Quest Items, Maps & Eggs** — Family Amulet, Letter, Decoration, Schrödinger's Box, Idol, Claim Flag, Treasure & Scientist Maps, Black Hyena Pelt, and Raptor/Tortoise Eggs & Hatchlings.

### 4 Consolidated OP Bags
Quick one-click, weightless grab-and-go bags (`autoRemove: true`) that together cover every obtainable vanilla item:
- **OP Supplies Bag** — Food, sanity rations, travel gear, camp/medical kits, and trading utility.
- **OP Arsenal Bag** — Firearms, Tesla/Loki guns, melee weapons, ammo, bombs, optics, and instruments.
- **OP Arcana Bag** — All 22 Tome Pages, mushrooms, pendulums, and arcane relics.
- **OP Vault Bag** — Golden treasures, paintings, pelts, beast trophies, quest items, maps, and eggs/hatchlings.

---

## OP Gear & Bombs

- **OP Glasses (`it-opglasses`)** — `+1.0` View Distance. Click (reusable) for `+10` Map Score, `+100` Standing, `+100` Funds, `10`-turn rival block, `30`-turn hostile zone pacification (radius 80), and reveals the nearest unknown location if any remain.
- **OP Watch (`it-opwatch`)** — `+10` Max Party Size. Click (reusable) to open a summoning menu to recruit a **Human/Lizard/Yeti Companion**, **Pack Animal/Dinosaur Mount**, or **Combat Beast**.
- **OP Chocolate (`it-opchoc`)** — Click (reusable) to instantly refill Sanity (`+1000`) and Health (`+100`).
- **OP Radar (`it-opradar`)** — Click (reusable) to reveal Golden Seals and the Golden Pyramid on the map.
- **OP Portal Gun (`it-opportal`)** — Click (reusable) to spawn a dimensional portal nearby for endless world exploration.
- **Doom Bomb (`it-doombomb`)** — Long-range (`50`) explosive with no standing penalty; blasts mountains, rivers, swamps, and void into scorched earth.
- **Green Bomb (`it-greenbomb`)** — Long-range (`50`) eco-explosive with no standing penalty; turns mountains, rivers, swamps, and void into lush grassland.

---

## How To Install

1. Copy the entire `OPgear` folder into your Curious Expedition 1 `mods` directory.
   - For Steam users on Windows: `\Steam\steamapps\common\The Curious Expedition\mods\`
2. Launch **Curious Expedition 1**, open **Mods**, and enable **The OP Gear**.