# Potions Plus — Guide

_More potions. Better brewing. Most fun._

Potions Plus rebuilds brewing around one idea: **the recipes are secret, and they're different every world.** The **Brewing Cauldron** replaces the vanilla brewing stand as the exclusive way to make Potions Plus potions, and the ingredients that work on a given world will be obvious; you have to deduce and discover them using the tools the mod gives you. Everything else in the mod either feeds that discovery loop or gives you something to do with a potion once you've cracked it.

New to the mod? Read the **[Quickstart](Quickstart)** first. This page covers everything in depth.

## Contents

- [The Brewing Cauldron](#the-brewing-cauldron)
- [The Deduction Triad](#the-deduction-triad)
- [Brewing Knowledge](#brewing-knowledge)
- [Amplifying & Extending Potions](#amplifying--extending-potions)
- [Merging Potions](#merging-potions)
- [Imbuing Tools & Armor](#imbuing-tools--armor)
- [Splash, Lingering & Tipped Arrows](#splash-lingering--tipped-arrows)
- [Potion Beacon](#potion-beacon)
- [Precision Dispenser](#precision-dispenser)
- [Clothesline](#clothesline)
- [Brewing Reagents](#brewing-reagents)
- [Ore Flowers](#ore-flowers)
- [Sulfur & Sulfuric Acid](#sulfur--sulfuric-acid)
- [The Moss Farm](#the-moss-farm)
- [Wreath](#wreath)
- [Custom Potion Effects](#custom-potion-effects)

---

## The Brewing Cauldron

Place a vanilla **Cauldron**, fill it with water, then use **Blaze Powder** on it to convert it into a **Brewing Cauldron**.

It needs a heat source directly beneath it to operate: **fire, lava, a magma block, a lava cauldron, a campfire, or a soul campfire**. If it isn't heated, the block shows a "no heat" status icon and nothing will brew.

The Brewing Cauldron can craft every recipe the vanilla brewing stand could, plus it's the *only* place Potions Plus potions can be made. Recipes are **randomized per world seed**; the ingredients that brew a given potion on your world won't work on someone else's. No two unique worlds will have the same potion recipes. Figuring them out is the whole game; see [The Deduction Triad](#the-deduction-triad) below.

A handful of cauldron recipes are **fixed** (the same on every world), since they're general-purpose conveniences rather than part of the discovery puzzle:

| Ingredients | Result |
|---|---|
| Glass Bottle | Water Bottle |
| Water Bucket | Bucket |
| Lava Bucket | Obsidian |
| Sand + Gravel | Clay Ball |
| Red Mushroom + Fermented Spider Eye | Brown Mushroom |
| Brown Mushroom + Fermented Spider Eye | Red Mushroom |
| Dirt + Moss Block | Grass Block |
| Water Bottle + Sulfur Shard | Sulfuric Acid |
| Any Potion + Quartz | Same potion, +5 seconds duration |

## The Deduction Triad

Three blocks exist purely to help you crack the seeded recipes.

### Abyssal Trove

Craft: `Soul Soil, Amethyst Block, Soul Sand` in a ring pattern (`OSO / SAS / OSO`).

The **Abyssal Trove** is your ingredient knowledge base; right-click it to open the knowledge screen. Any brewing ingredient you drop into it has its icon revealed in tooltips from then on, even before you know its use. It's purely informational, but it's how you keep track of what you've learned across a world.

### Herbalist's Lectern

Craft: `Planks` (top row), `Sticks` on the sides of the middle row, `Deepslate Brick Slabs` (bottom row).

Insert an item into the **Herbalist's Lectern** and it tells you what cauldron recipes that item is used in — the reverse lookup to the Trove. Use it once you've identified an ingredient's *icon* but don't yet know what it *does*.

### Sanguine Altar

Craft: `Amethyst Shard` and `End Rod` at the corners/edges, `Soul Sand` in the center (`AEA / ESE / AEA`).

Place a potion ingredient into the **Sanguine Altar** and it rises, absorbing health from nearby entities. If it drains enough, the altar reveals a *different* ingredient of the same rarity tier — a lead on something you haven't found yet. **The original item is always consumed**, whether or not enough health was absorbed to get a result — this is not a converter, it's a one-shot hint that costs you the item and some blood.

Every ingredient maps to exactly one other ingredient of its tier, so if you follow the chain from altar to altar you can eventually surface every ingredient that exists in your world.

## Brewing Knowledge

Your progress is tracked per-world and per-player by linkage to a placed Abyssal Trove:

- Unidentified ingredients show a tooltip reading *"The Abyssal Trove whispers..."* until you've discovered what they're for.
- Adding an item to your abyssal trove reveals that ingredient in tooltips
- Discovering a new ingredient's use triggers a chat message ("You tingle with alchemical knowledge...", etc.) and is remembered permanently in that world.
- Ingredients are tiered **common** or **rare** — the Sanguine Altar and the Trove both respect this tiering when helping you deduce recipes.

Shift-right-click an Abyssal Trove to pair to it as your primary source of ingredient knowledge.

## Amplifying & Extending Potions

Most custom potions can be brewed with a **higher amplifier (power level)** or a **longer duration** by adding the right upgrade ingredient to the cauldron alongside a base potion. These upgrades:

- Are **not mutually exclusive** — a potion can have both a duration and an amplifier upgrade applied.
- Can be **stacked multiple times** on potions that support more than one tier of upgrade.
- Use the same reagent economy as the base recipes (moss, wormroot, salt, etc.) — an ingredient's tooltip will tell you whether it acts as a `duration_ingredient` or `amplification_ingredient` once discovered.

## Merging Potions

Two different potions can be combined into a single potion carrying **both** sets of effects. In the Brewing Cauldron:

1. Place the two potions you want to merge.
2. Jump into the cauldron — your XP drains into the cauldron as you do.
3. Once enough experience has been contributed (10 levels' worth), the merge completes.

## Imbuing Tools & Armor

Combine any tool or armor piece with a brewed potion in the Brewing Cauldron to transfer that potion's effect onto the item. While the item is held or worn, its wearer/holder receives the potion's effect continuously.

## Splash, Lingering & Tipped Arrows

The cauldron can also convert a regular potion into its other vanilla forms:

- **Potion + Gunpowder** → Splash Potion
- **Splash Potion + Dragon's Breath** → Lingering Potion
- **Potion + Arrow** → Tipped Arrow

## Potion Beacon

Craft: `Glass` (top/bottom rows), `Nether Star` (or a vanilla `Beacon`, in the alternate recipe) in the center (`GGG / GNG / OOO` with `Obsidian` on the bottom row).

The **Potion Beacon** broadcasts a potion's effects to every entity nearby. Right-click it with a potion to consume the potion and feed its effect into the beacon — a late-game way to buff a base, a farm, or a fight without everyone needing their own supply.

## Precision Dispenser

Craft: a vanilla `Dispenser` + a `Spyglass`, shapeless.

Functionally identical to a vanilla Dispenser, except it removes all randomness from the fired projectile's trajectory — every shot follows the same path and lands in the same place. Built as the natural way to deliver splash potions with consistent aim.

## Clothesline

Right-click two in-line fence posts or walls with **String** to construct a **Clothesline** between them. Right-click either post with an item to hang it; right-click with an empty hand to take it back down. Drying on the Clothesline slowly transforms wet or "raw" items into their dry/cured counterpart:

| Hang this | Get this | Time |
|---|---|---|
| Rotten Flesh | Leather | 100 ticks |
| Bone | 4× Bone Meal | 600 ticks |
| Soul Sand | Sand | 200 ticks |
| Lava Bucket | Obsidian | 2400 ticks |
| Wet Sponge | Sponge | 300 ticks |
| Potion | Glass Bottle | 100 ticks |
| Water Bucket | Bucket | 100 ticks |
| Iron Oxide Daisy | 3× Raw Iron | 60 ticks |
| Copper Chrysanthemum | 6× Raw Copper | 60 ticks |
| Golden Cubensis | 3× Raw Gold | 60 ticks |
| Lapis Lilac | Lapis Block | 60 ticks |
| Diamour | 2× Diamond | 60 ticks |
| Black Coalla Lily | Coal Block | 60 ticks |
| Redstone Rose | Redstone Block | 60 ticks |

The ore-flower recipes double as an alternate, slower way to turn a flower into raw ore if you'd rather not mine it directly.

## Brewing Reagents

The core reagent economy — each has its own small acquisition puzzle:

- **Moss** — shear a mossy block (see [The Moss Farm](#the-moss-farm) for growing your own supply).
- **Salt** — evaporate water in the Nether.
- **Wormroot** — breaks off of rooted dirt or hanging roots.
- **Rotten Wormroot** — get Wormroot wet to rot it.
- **Lunar Berries** — a night-blooming bush found near sweet berry bushes; only shows up after dark.

## Ore Flowers

Seven flowers that generate above buried ore deposits, acting as both a prospecting hint and a brewing reagent:

- **Iron Oxide Daisy**, **Copper Chrysanthemum**, **Lapis Lilac**, **Diamour**, **Golden Cubensis**, **Black Coalla Lily**, **Redstone Rose**

Find one growing on the surface and there's ore of the matching type buried nearby. Each can also be dried on the [Clothesline](#clothesline) for a modest amount of the corresponding raw ore/ingot/block.

## Sulfur & Sulfuric Acid

**Sulfur Shards** are found as Sulfuric Nether Quartz Ore, an occasional variant within regular Nether Quartz Ore patches. Brew a Sulfur Shard with a Water Bottle in the cauldron to make **Sulfuric Acid** — a fixed, non-randomized recipe.

## The Moss Farm

You can grow your own supply of mossy blocks instead of hunting for them:

1. Use **Bone Meal** on a plain **Cobblestone** or **Stone Bricks** block that's adjacent to any mossy variant (vanilla Mossy Cobblestone/Stone Bricks or one of Potions Plus's Growing Mossy blocks). It converts into a **Growing Mossy Cobblestone/Stone Bricks** block.
2. Right-click the growing block with a **Water Bottle** to water it (consumes the bottle, gives back a Glass Bottle).
3. Once watered, it has a chance to randomly tick into the full vanilla mossy block, which you can then **shear** for Moss.

Slab and stair variants exist too and behave the same way.

## Wreath

Craft: `Leaves` and `Bone` around a `Totem of Undying` (`LBL / BTB / LBL`, or the alternate `BLB / LTL / BLB`).

The **Wreath** is a helmet that acts as a **Totem of Undying** while worn — it triggers the totem's death-save effect automatically without needing to hold anything in your hand.

## Custom Potion Effects

Potions Plus adds a batch of unique mob effects on top of the vanilla ones you can already brew here. All of them are the *payoff* of the discovery loop — the reason to keep hunting for recipes.

| Effect | What it does |
|---|---|
| **Geode Grace** | On death, the affected entity has a chance to replace nearby stone with random ores. |
| **Fall of the Void** | Saves the affected entity from falling into the void — teleports them to the top of the world once, then the effect ends. |
| **Exploding** | The entity explodes shortly after. On mobs it breaks blocks; on players it doesn't, but instead launches them dramatically in the direction they're looking. |
| **Magnetic** | Pulls nearby items toward the affected entity. |
| **Teleportation** | Randomly teleports the affected entity to a nearby location. |
| **Looting** | Adds to effective Looting level; stacks with the Looting enchantment. |
| **Fortuitous Fate** | Adds to effective Fortune level; stacks with the Fortune enchantment. |
| **Metal Detecting** | Periodically pings nearby copper, iron, gold, and ancient debris. Higher levels ping more often and further. |
| **Giant Steps** | Increases step height. |
| **Reach for the Stars** | Increases reach distance. |
| **Nautical Nitro** | +20% boat speed per effect level. |
| **Crop Collector** | Automatically harvests fully-grown crops nearby; range and speed scale with level. |
| **Botanical Boost** | Grows nearby crops faster; range and speed scale with level. |
| **Slip N' Slide** | Removes friction — affected entities slide around like they're on ice. |
| **Harrowing Hands** | Periodically pacifies nearby skeletons (applies Bone Buddy to them) so they stop targeting you and fight other monsters instead. |
| **Bone Buddy** | Applied to skeletons by Harrowing Hands; makes that skeleton target other monsters instead of players. Not brewed directly. |
| **Shepherd's Serenade** | Nearby passive mobs follow the affected player. |
| **Soul Mate** | Two entities with this effect share a portion of healing and damage received with each other — 25% / 50% / 75% at levels 1/2/3. |
| **Flying Time** | Accelerates the world's tick rate around the effect. |
| **Bouncing** | Falls turn into bounces instead of fall damage — higher levels bounce higher. |
