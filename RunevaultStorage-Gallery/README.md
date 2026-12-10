# RunevaultStorage

Build a storage heart to browse, search, and split every stack in one place. A heart starts with 16 slots and grows to 512 as you link modules. Use the pencil beside its name to label separate hearts for gear, building materials, or food.

**14/40 slots used** means the heart holds 14 stacks and has room for 26 more. You can see this count inside the heart and when aiming at it. **Capacity 40/512** shows how many slots your modules have unlocked.

## Getting started

1. Craft the **Runevault hammer** at a level 1 workbench with 5 wood, 2 stone, and 2 resin.
2. Use the hammer to place a **Runevault heart** for 12 wood and 4 resin.
3. Place a module within **3 metres**, measured centre to centre, of the heart or another linked module. Its rune glows turquoise when connected.

## In-game gallery

![Front and back of the storage heart. The closed front shows the rune latch, and the back shows the raised lid.](https://raw.githubusercontent.com/Badery1/RunevaultStorage/HEAD/gallery/runevault-heart.jpg)

![Wood adds 8 slots, bronze 16, iron 24, and silver 32. Each placed module shows its glowing connection rune.](https://raw.githubusercontent.com/Badery1/RunevaultStorage/HEAD/gallery/runevault-modules-wood-silver.jpg)

![Black metal adds 40 slots, refined eitr 48, flametal 56, and bloodgold 64. All four modules are linked.](https://raw.githubusercontent.com/Badery1/RunevaultStorage/HEAD/gallery/runevault-modules-black-metal-bloodgold.jpg)

## Module tiers

Each module costs 10 wood and 2 resin, plus the material listed below.

| Tier | Boss defeated | Extra cost | Slots added |
|---|---|---|---:|
| Wood | None | None | 8 |
| Bronze | Eikthyr | 4 bronze | 16 |
| Iron | The Elder | 6 iron | 24 |
| Silver | Bonemass | 6 silver | 32 |
| Black metal | Moder | 8 black metal | 40 |
| Refined eitr | Yagluth | 8 refined eitr | 48 |
| Flametal | The Queen | 8 flametal | 56 |
| Bloodgold | Fader | 8 bloodgold | 64 |

Removing a module can disconnect the pieces beyond it. Stacks that no longer fit drop beside the heart. When upgrading a full vault, place the new module first.

## Sorting

Open a heart and select **Sort heart**. Choose **Name A–Z**, **Heaviest** (total stack weight), **Category**, or **Quantity** (largest stacks first). Sorting packs the whole heart, including stacks hidden by a search. Everyone sees the saved order. Stacks keep their quantities and individual item rolls.

Finish dragging or splitting a stack before sorting. Each heart accepts one sort per second.

## Installation and compatibility

Requires **BepInExPack Valheim**. Install the same RunevaultStorage version on each player and the server. For manual installation, copy `RunevaultStorage.dll` into `BepInEx/plugins`. Empty your hearts before uninstalling.

The heart's **Place Stacks** button works on its own. **PathOfValheiman** adds nearby quick-stacking, crafting, and building when the heart is in range. For chest allowlists, use `piece_chest_runevault`. **Epic Loot** is also optional. Enchanted gear keeps its rolls and can be searched by its identified name.
