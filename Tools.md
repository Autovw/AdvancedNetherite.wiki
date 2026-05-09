![Banner](img/v2/tools_banner-1920x360.png)

### ⚔️ Tiers of Netherite Tools
* **Netherite-Iron**
* **Netherite-Gold**
* **Netherite-Emerald**
* **Netherite-Diamond**

Each tier adds the following: Axe, Hoe, Pickaxe, Shovel, Sword and Spear*.

> ``*`` Advanced Netherite v2.4.0 and above

### 🔨 Crafting recipes
For crafting recipes see: [Crafting recipes](Crafting-Recipes)

### 🐽 Piglins
Piglins are attracted to Netherite-Gold items and will put them in their inventory after inspecting them.

### ⚒ Repairing
Every tool item can be repaired with the material it's made of.
For example: A Netherite-Emerald Pickaxe can be repaired using a Netherite-Emerald Ingot.

### ⌛ Durability bar
On NeoForge and Forge it is possible to enable matching durability bars in the client-side config.
This replaces the vanilla durability bars with a colour representing the tool tier the item belongs to.

### ⛏️ Additional ore drops (Pickaxe)
Pickaxes have a special ability by default: chance on a bonus ore drop!

| Pickaxe           | Ore type*       | Drop        | Chances | Min. drops | Max. drops |
|-------------------|-----------------|-------------|---------|------------|------------|
| Netherite-Iron    | Iron Ore        | Raw Iron    | 20%     | 1          | 2          |
| Netherite-Gold    | Gold Ore        | Raw Gold    | 30%     | 1          | 1          |
| Netherite-Gold    | Nether Gold Ore | Gold Nugget | 60%     | 1          | 3          |
| Netherite-Emerald | Emerald Ore     | Emerald     | 40%     | 1          | 1          |
| Netherite-Diamond | Diamond Ore     | Diamond     | 25%     | 1          | 1          |

> ``*`` Includes both Stone and Deepslate variants

### ⚔️ Additional mob drops (Sword)
Swords have a special ability by default: chance on a bonus mob drop!

| Weapons                                          | Entity type      | Drop             | Chances | Min. drops | Max. drops |
|--------------------------------------------------|------------------|------------------|---------|------------|------------|
| Netherite-Iron Sword                             | Phantom          | Phantom Membrane | 50%     | 0          | 2          |
| Netherite-Gold Sword, Netherite-Diamond Sword    | Piglin           | Gold Ingot       | 15%     | 1          | 1          |
| Netherite-Gold Sword, Netherite-Diamond Sword    | Zombified Piglin | Gold Nugget      | 50%     | 0          | 3          |
| Netherite-Emerald Sword, Netherite-Diamond Sword | Enderman         | Ender Pearl      | 30%     | 0          | 1          |

### 🌾 Additional crop drops (Hoe)
Hoes have a special ability by default: chance on additional crop drops when harvesting fully grown crops! \
This ability is the same across all tiers of hoes.

| Crop type | Drop     | Chances | Min. drops | Max. drops |
|-----------|----------|---------|------------|------------|
| Wheat     | Wheat    | 30%     | 0          | 2          |
| Carrots   | Carrot   | 30%     | 0          | 2          |
| Potatoes  | Potato   | 30%     | 0          | 1          |
| Beetroots | Beetroot | 20%     | 1          | 2          |


***

Generic tier properties: _Vanilla vs Advanced Netherite_

_Properties in this list are shared by all tools using specified tier._

| Tier              | [Durability](https://minecraft.fandom.com/wiki/Tool#Item_durability) | Breaking speed* | [Enchantability](https://minecraft.fandom.com/wiki/Tool#Item_enchantability) |
|-------------------|----------------------------------------------------------------------|-----------------|------------------------------------------------------------------------------|
| Iron              | 250                                                                  | 6               | 14                                                                           |
| Gold              | 32                                                                   | 12              | 22                                                                           |
| Diamond           | 1561                                                                 | 8               | 10                                                                           |
| Netherite         | 2031                                                                 | 9               | 15                                                                           |
|                   |
| Netherite-Iron    | 2281                                                                 | 12              | 15                                                                           |
| Netherite-Gold    | 2313                                                                 | 20              | 25                                                                           |
| Netherite-Emerald | 2651                                                                 | 29              | 20                                                                           |
| Netherite-Diamond | 3092                                                                 | 39              | 15                                                                           |

> ``*`` Breaking speed without enchantments.
> When using Haste II and a Netherite-Diamond Pickaxe enchanted with Efficiency V it is possible to insta-mine Deepslate.
> Breaking speed is configurable per tier through the server config (NeoForge & Forge)

Advanced list of Tools:

| Name                      | Item ID                   | Icon                                                                                                                                                                                                       | [Attack damage](https://minecraft.wiki/w/Damage) | [Attack speed](https://minecraft.wiki/w/Damage) |
|---------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|-------------------------------------------------|
| Netherite-Iron Axe        | netherite_iron_axe        | ![NIA](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_iron_axe.png)        | 10                                               | 1                                               |
| Netherite-Iron Hoe        | netherite_iron_hoe        | ![NIH](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_iron_hoe.png)        | 1                                                | 4                                               |
| Netherite-Iron Pickaxe    | netherite_iron_pickaxe    | ![NIP](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_iron_pickaxe.png)    | 6                                                | 1.2                                             |
| Netherite-Iron Shovel     | netherite_iron_shovel     | ![NIS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_iron_shovel.png)     | 6.5                                              | 1                                               |
| Netherite-Iron Sword      | netherite_iron_sword      | ![NIS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_iron_sword.png)      | 8                                                | 1.6                                             |
| Netherite-Iron Spear      | netherite_iron_spear      | ![NIS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/6652b1fcef560cd1584be6f94710bd4e3e91e324/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_iron_spear.png)      | 5                                                | 0.91                                            |
| Netherite-Gold Axe        | netherite_gold_axe        | ![NGA](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_gold_axe.png)        | 11                                               | 1                                               |
| Netherite-Gold Hoe        | netherite_gold_hoe        | ![NGH](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_gold_hoe.png)        | 1                                                | 4                                               |
| Netherite-Gold Pickaxe    | netherite_gold_pickaxe    | ![NGP](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_gold_pickaxe.png)    | 6                                                | 1.2                                             |
| Netherite-Gold Shovel     | netherite_gold_shovel     | ![NGS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_gold_shovel.png)     | 6.5                                              | 1                                               |
| Netherite-Gold Sword      | netherite_gold_sword      | ![NGS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_gold_sword.png)      | 9                                                | 1.6                                             |
| Netherite-Gold Spear      | netherite_gold_spear      | ![NGS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/6652b1fcef560cd1584be6f94710bd4e3e91e324/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_gold_spear.png)      | 5                                                | 0.95                                            |
| Netherite-Emerald Axe     | netherite_emerald_axe     | ![NEA](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_emerald_axe.png)     | 12                                               | 1                                               |
| Netherite-Emerald Hoe     | netherite_emerald_hoe     | ![NEH](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_emerald_hoe.png)     | 1                                                | 4                                               |
| Netherite-Emerald Pickaxe | netherite_emerald_pickaxe | ![NEP](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_emerald_pickaxe.png) | 7                                                | 1.2                                             |
| Netherite-Emerald Shovel  | netherite_emerald_shovel  | ![NES](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_emerald_shovel.png)  | 7                                                | 1                                               |
| Netherite-Emerald Sword   | netherite_emerald_sword   | ![NES](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_emerald_sword.png)   | 10                                               | 1.6                                             |
| Netherite-Emerald Spear   | netherite_emerald_spear   | ![NES](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/6652b1fcef560cd1584be6f94710bd4e3e91e324/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_emerald_spear.png)   | 6                                                | 0.74                                            |
| Netherite-Diamond Axe     | netherite_diamond_axe     | ![NDA](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_diamond_axe.png)     | 13                                               | 1                                               |
| Netherite-Diamond Hoe     | netherite_diamond_hoe     | ![NDH](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_diamond_hoe.png)     | 1                                                | 4                                               |
| Netherite-Diamond Pickaxe | netherite_diamond_pickaxe | ![NDP](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_diamond_pickaxe.png) | 7                                                | 1.2                                             |
| Netherite-Diamond Shovel  | netherite_diamond_shovel  | ![NDS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_diamond_shovel.png)  | 7                                                | 1                                               |
| Netherite-Diamond Sword   | netherite_diamond_sword   | ![NDS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/58ba54ecd2eccc0cb8a1b7abc1a61b4fda6ef49f/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_diamond_sword.png)   | 11                                               | 1.6                                             |
| Netherite-Diamond Spear   | netherite_diamond_spear   | ![NDS](https://raw.githubusercontent.com/Autovw/AdvancedNetherite/6652b1fcef560cd1584be6f94710bd4e3e91e324/Common/src/main/resources/assets/advancednetherite/textures/item/netherite_diamond_spear.png)   | 6                                                | 0.8                                             |

***

> This page was last updated on 9 May 2026. The latest version as of writing is **2.4.1**.
