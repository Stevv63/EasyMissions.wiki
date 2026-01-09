# Mission Configuration

This explains how to use mission configurations and what options are available for creating missions.

## Layout of a Mission Config

Below is an example configuration taken from `example.yml`.

```yaml
# Here is a mission that will utilize all possible options right now. Don't be afraid of how big it looks right now, it gets way shorter using defaults
break_stone: # Mission top-level key

  # Item display stuff
  name: "<gray>Stone Breaker</gray>" # Mission item display name
  completed_name: "<green>Stone Breaker (COMPLETED)</green>" # Name when completed, you can also use the placeholder [NAME] to add the normal name

  lore: # Mission item lore, there is a fair amount of placeholders available for you to use other than just this, check the wiki out to find a list of them
    - "<gray>Clear out the stone to make way for progress.</gray>"
    - ""
    - "<white>Progress: <green><progress></green>/<red><requirement></red></white>"

  completed_lore: # Lore when completed, [LORE!] in the first line will make it the normal lore but strikethrough
    - "<gray>You have cleared the path.</gray>"
    - ""
    - "<gold>Right-click to claim!</gold>"

  item_rarity: "COMMON" # The minecraft item rarity of the item (cosmetic only),
  item_material: "PAPER" # The type of item for the mission. It's recommended to keep this at paper and use item_model to change its texture to avoid issues, https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html for valid materials
  item_model: # Custom item model, leave empty or remove if you don't wish to have a custom texture, you can use existing textures like minecraft:stone too
  completed_item_model: # Item model when completed, leave empty or remove to default to item model

  # Mission settings
  category: "easy" # Must match a category in config.yml
  type: "break" # Mission type, see further below in the wiki for list
  requirement_min: 10 # Minimum possible requirement value
  requirement_max: 100 # Maximum possible requirement value
  blacklisted_worlds: ["world_the_nether"] # Worlds that this mission will not progress on.

  targets: # Valid targets to progress mission, what you can put here depends entirely on the selected type
    - "*_STONE"

  # Commands to run on mission claim.
  # "say" will send a message to the player, not the minecraft command
  # "minecraft:say" runs the real minecraft command

  rewards:
    - "minecraft:say player completed a mission!"
```

> **Note:** The example above is a mission that progresses when you break any block ending with "stone" (e.g., Blackstone, Cobblestone, Stone).

---

## Mission Types

EasyMissions currently supports **24 types**. Each type allows you to specify different targets.

> **Warning:** If you choose the wrong target for a type, the mission will not load.

### Block Actions

#### `break`
For when a player breaks blocks.
*   **Targets:** It allows you to specify any valid [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
*   **Progress:** Counts 1 point per block break.

#### `place`
For when a player places blocks.
*   **Targets:** It allows you to specify any valid [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
*   **Progress:** Counts 1 point per block placed.

#### `harvest`
For when a player harvests a crop.
*   **Targets:** It allows you to specify any valid crop [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
    *   *Note: Pumpkin/Melon blocks and Kelp are not included as they are not considered "Ageable" crops by the game.*
*   **Progress:** Counts 1 point per crop harvested.

---

### Item Actions

#### `craft`
For when a player crafts an item.
*   **Targets:** It allows you to specify any valid [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
*   **Progress:** Counts 1 point per item crafted.

#### `smelt`
For when a player smelts an item (e.g., Raw Iron → Iron Ingot).
*   **Targets:** It allows you to specify any valid smeltable [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
*   **Progress:** Counts 1 point per item smelted.

#### `repair`
For when a player repairs an item using an **Anvil**.
*   **Targets:** It allows you to specify any valid repairable [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
*   **Progress:** Increments based on the amount of durability points restored.

#### `disenchant`
For when a player disenchants an item using a **Grindstone**.
*   **Targets:** It allows you to specify any valid enchantable [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
*   **Progress:** Counts 1 point per item disenchanted.

#### `enchant`
For when a player enchants an item in an **Enchanting Table** or via an **Anvil**.
*   **Targets:** It allows you to specify an [Enchant's](https://jd.papermc.io/paper/1.21.11/org/bukkit/enchantments/Enchantment.html) Namespaced Key (e.g., `minecraft:sharpness`, `minecraft:fortune`) you may also use the name of the enchant only like 'sharpness'.
*   **Progress:** Counts 1 point per application of the enchant.

#### `complex_enchant`
A specific type requiring the player to enchant a specific item with a specific enchantment at a specific level.
*   **Targets:** Must use the format: `enchantment_key level item_material` (separated by spaces).
    *   *Example:* `minecraft:sharpness 5 diamond_sword`
*   **Progress:** Counts 1 point when that combination occurs.

#### `consume`
For when a player consumes an item (food, milk buckets, or potions).
*   **Targets:** It allows you to specify any valid consumable [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
    *   *Note: Does not count throwing potions. For potions, it is recommended to use the `potion` type instead.*
*   **Progress:** Counts 1 point per item consumed.

#### `fish`
For when a player catches a fish via fishing.
*   **Targets:** It allows you to specify any valid [Material](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html).
*   **Progress:** Counts 1 point per catch.

---

### Entity Actions

#### `kill`
For when a player kills an entity.
*   **Targets:** It allows you to specify any valid [EntityType](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html).
*   **Progress:** Counts 1 point per kill.

#### `damage`
For when a player deals damage to an entity.
*   **Targets:** It allows you to specify any valid [EntityType](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html).
*   **Progress:** Increments based on the final amount of damage dealt (rounded to the nearest whole number).

#### `breed`
For when a player breeds two animals.
*   **Targets:** It allows you to specify any valid breedable [EntityType](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html).
    *   *Note: Villagers do not count here.*
*   **Progress:** Counts 1 point per successful breeding.

#### `tame`
For when a player tames a tameable animal (e.g., Cat, Wolf).
*   **Targets:** It allows you to specify any valid tameable [EntityType](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html).
*   **Progress:** Counts 1 point per successful tame.

#### `shear`
For when a player shears an entity (e.g., Sheep).
*   **Targets:** It allows you to specify any valid shearable [EntityType](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html).
*   **Progress:** Counts 1 point per shear.

#### `milk`
For when a player milks an animal with a bucket.
*   **Targets:** It allows you to specify any valid [EntityType](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html).
*   **Progress:** Counts 1 point per milk action.

---

### Potion Actions

#### `potion`
For when a player drinks a potion or throws a splash/lingering potion.
*   **Targets:** It allows you to specify a valid [PotionType](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionType.html).
*   **Progress:** Counts 1 point per drink or throw.

#### `brew`
For when a player finishes brewing potions in a brewing stand.
*   **Targets:** It allows you to specify a valid [PotionType](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionType.html).
*   **Progress:** Counts 1 point per bottle brewed (e.g., brewing 3 matching bottles grants 3 progress).

---

### Simple Types (No Targets Required)

These types are **Simple**, meaning they do not require a `targets` list in the config file.

#### `walk`
For when a player walks on the ground.
*   **Progress:** Increments based on blocks traveled.
    *   *Note: The amount of blocks walked must reach a threshold before progress updates. This defaults to **5** but is configurable via `update_walk` in `config.yml`.*

#### `glide`
For when a player glides (e.g., using an Elytra).
*   **Progress:** Increments based on blocks traveled while gliding.

#### `swim`
For when a player swims in water.
*   **Progress:** Increments based on blocks traveled while swimming.

#### `xp`
For when a player gains experience points (from orbs, furnaces, etc.).
*   **Progress:** Increments based on the amount of raw XP points gained.

#### `trade`
For when a player successfully completes a trade with a Villager or Wandering Trader.
*   **Progress:** Counts 1 point per trade.