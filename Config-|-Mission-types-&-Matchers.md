This guide will help you understand and use every mission type in the game.

Each type is listed below with its available options.

## Data Matchers Introduction (Important)

Data matchers are a unified, powerful way to specify requirements for items or entities. They are defined inside their own sections in a mission config like `item` for the **Item Matcher** and `entity` for the **Entity Matcher**.

The advantage of matchers is consistency. For example, the `kill`, `damage`, and `trade` missions all use the **Item Matcher**.

This means that once you learn how to define requirements using a matcher, you can copy paste that to any other type that also uses that matcher!

Documentation for each matcher available will be here:

---

### Item Matcher
Matches an item (ItemStack). Is used in: `craft`, `enchant`, `fish`, `brew`, `kill` (weapon), `damage` (weapon), etc. 

To use in a type begin by adding an `item` section (or the expected section for your type) and add any of the options below if you wish:

| Key | Type | Description |
| :-- | :-- | :-- |
| `materials` | List | A list of [materials](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html#enum-constant-summary) (e.g., `DIAMOND_SWORD`). Supports wildcards (e.g., `*_LOG`). |
| `item_models` | List | A list of [item models](https://minecraft.wiki/w/Items_model_definition) that the item can have. |
| `amount` | Range | A quantity range (e.g., `10`, `5-10`, `10+`, `-10`). Refer to [Range tricks](https://github.com/Stevv63/EasyMissions/wiki#range-tricks) for more |
| `potion_types` | List | For potions. The [PotionType](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionType.html) (e.g., `STRONG_HEALING`). Supports wildcards (e.g., `*HEALING`). |
| `enchants` | Section | A sub section to match specific [enchantments](https://jd.papermc.io/paper/1.21.11/org/bukkit/enchantments/Enchantment.html) and their level ranges. |
| `pdc` | List | A list of [PDC](https://docs.papermc.io/paper/dev/pdc/) keys the item must have (e.g., `plugin:cool_item`). |

**Enchantment Sub Section:**
You can specify enchantments and their level ranges, you may also use wildcards here.
*   `match_any_enchant`: (true/false) If true, any one of listed enchants matches. If false, all of them must match.
*   Format: `enchantment_name/wildcard: range`

**Example:**
```yaml
  item:
    materials:
      - "DIAMOND_*"
      - "NETHERITE_*"
    enchants: # no need for match_any_enchant here, it should default to true
      sharpness: 5 # must be 5, no less nor more
      *protection: # wildcard for all protections, no range set, will accept any level
      fire_aspect: 2+ # any number above 2
      
      # TIP: setting an enchants range to 0 will prevent any item with that enchant from progressing, blacklisting it
      # mending: 0 # now any item with mending will not progress!
```

---

### Entity Matcher
Used in missions like `kill`, `breed`, `tame`, `milk`, `shear`.

| Key | Type | Description |
| :-- | :-- | :-- |
| `types` | List | A list of [EntityTypes](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/EntityType.html) (e.g., `ZOMBIE`, `PIG`). Supports wildcards. |
| `equipment` | Section | A sub section to match equipment (armor, offhand, mainhand) on the entity with [Item Matchers](#item-matcher) 
| `baby` | True/false | If `true`, only matches babies. |
| `adult` | True/false | If `true`, only matches adults. |
| `monster` | True/false | If `true`, only matches hostile mobs (Monsters). |
| `pdc` | List | A list of [PDC](https://docs.papermc.io/paper/dev/pdc/) keys the entity must have (e.g., `plugin:cool_entity`). |

**Equipment Sub Section:**
You have 6 available sections for different types of equipment, all of them are [Item Matcher](#item-matcher) sections which means you don't need the `item` section 
*   Available sections: `mainhand` for the item the entity is holding, `offhand`, `helmet`, `chestplate`, `leggings`, `boots` 

**Example:**
```yaml
  entity:
    equipment: # equipment section here
      helmet: # item matcher for the helmet on the entities head
        materials: [ "*_HELMET" ] # wildcard for any helmet, thus the entity must be wearing any helmet for it to progress
    types: ["PLAYER", "ZOMBIE"] # Player or zombie, both of which can wear armor and hold items
```

---

> In case you haven't noticed, you only need to set the requirements you want to set in a matcher (or config), anything thats not set will not interfere with your requirements

---


## Mission Types

### `walk`
*   **Action:** Walking on the ground.
*   **Progress:** Counts blocks traveled.
*   **Note:** Does not count while gliding, swimming, riding entities, or flying.

<br>

### `glide`
*   **Action:** Flying with an Elytra.
*   **Progress:** Counts blocks traveled.

<br>

### `swim`
*   **Action:** Swimming in water.
*   **Progress:** Counts blocks traveled.

<br>

### `xp`
*   **Action:** Getting XP.
*   **Progress:** Counts the amount of XP gained.

<br>

### `break`
*   **Action:** Breaking blocks.
*   **Config:** `materials` (List of block [materials](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html#enum-constant-summary)).
*   **Note:** handles Chorus blocks falling.

**Example:**
```yaml
type: break
targets:
  materials:
    - "DIAMOND_ORE"
    - "DEEPSLATE_DIAMOND_ORE"
```

<br>

### `place`
*   **Action:** Placing blocks.
*   **Config:** `materials` (List of block [materials](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html#enum-constant-summary)).

**Example:**
```yaml
type: place
targets:
  materials: ["OBSIDIAN"]
```

<br>

### `harvest`
*   **Action:** Harvesting crops.
*   **Config:** `materials` (List of crop [materials](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html#enum-constant-summary), e.g., `WHEAT`, `CARROTS`).
*   **Note:** Only counts if the crop is **grown**. handles physics for Sugar Cane, Cactus, and Bamboo.

**Example:**
```yaml
type: harvest
targets:
  materials: ["WHEAT", "CARROTS"]
```

<br>

### `smelt`
*   **Action:** Taking items out of a Furnace, Blast Furnace, or Smoker.
*   **Config:** `materials` (List of smelted [materials](https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html#enum-constant-summary), e.g., `IRON_INGOT`, `COOKED_BEEF`).

**Example:**
```yaml
type: smelt
targets:
  materials: ["IRON_INGOT", "GOLD_INGOT"]
```

<br>

### `craft`
*   **Action:** Crafting an item in a crafting table or inventory.
*   **Config:** `item` ([Item Matcher](#item-matcher) for the crafted item).

**Example:**
```yaml
type: craft
targets:
  item:
    materials: ["GOLDEN_APPLE"]
```

<br>

### `fish`
*   **Action:** Catching an item with a fishing rod.
*   **Config:** `item` ([Item Matcher](#item-matcher) for the item caught).

**Example:**
```yaml
type: fish
targets:
  item:
    materials: ["PUFFERFISH"]
```

<br>

### `consume`
*   **Action:** Consuming any item (eating, drinking).
*   **Config:** `item` ([Item Matcher](#item-matcher) for item consumed).

**Example:**
```yaml
type: consume
targets:
  item:
    materials: ["COOKED_*"] # Matches COOKED_BEEF, COOKED_CHICKEN, etc.
```

<br>

### `trade`
*   **Action:** Successfully trading with a Villager.
*   **Config:** `item` ([Item Matcher](#item-matcher) for item received from trade).

**Example:**
```yaml
type: trade
targets:
  item:
    materials: ["EMERALD"]
```

<br>

### `repair`
*   **Action:** Repairing an item in an **Anvil**.
*   **Config:** `item` ([Item Matcher](#item-matcher) for the item repaired).
*   **Progress:** Counts the amount of durability restored.

**Example:**
```yaml
type: repair
targets:
  item:
    materials: ["NETHERITE_PICKAXE"]
```

<br>

### `disenchant`
*   **Action:** Using a **Grindstone** to remove enchants.
*   **Config:** `item` ([Item Matcher](#item-matcher) for item disenchanted).

**Example:**
```yaml
type: disenchant
targets:
  item:
    materials: ["*_SWORD"]
```

<br>

### `breed`
*   **Action:** Breeding two animals.
*   **Config:** `entity` ([Entity Matcher](#entity-matcher) for the animal produced).

**Example:**
```yaml
type: breed
targets:
  entity:
    types: ["COW"]
```

<br>

### `tame`
*   **Action:** Taming an animal (e.g., Wolf, Cat, Horse).
*   **Config:** `entity` ([Entity Matcher](#entity-matcher) for the animal tamed).

**Example:**
```yaml
type: tame
targets:
  entity:
    types: ["WOLF", "CAT"]
```

<br>

### `shear`
*   **Action:** Shearing a shearable animal (Sheep).
*   **Config:** `entity` ([Entity Matcher](#entity-matcher) for the animal sheared).

**Example:**
```yaml
type: shear
targets:
  entity:
    types: ["SHEEP"]
```

<br>

### `milk`
*   **Action:** Milking a Cow or Goat with a bucket.
*   **Config:** `entity` ([Entity Matcher](#entity-matcher) for the animal milked).

**Example:**
```yaml
type: milk
targets:
  entity:
    types: ["GOAT"]
```

<br>

### `kill`
*   **Action:** Killing a mob or player.
*   **Config:**
    *   `entity`: [Entity Matcher](#entity-matcher) for victim.
    *   `item`: [Item Matcher](#item-matcher) for item used.
    *   `drops`: Section to add your own [Item Matchers](#item-matcher) in, just create a section within.

**Example:**
```yaml
type: kill
targets:
  entity:
    types: ["ZOMBIE", "SKELETON"]
  item:
    materials: ["*_SWORD"] # Must use a sword

  drops:
    1: # this can be anything, for clarity we make it 1
      materials: [ "BONE" ]
    2: # and here comes 2
      materials: [ "ROTTEN_FLESH" ]
```
> NOTE: The `drops` matchers require that each matcher specified matches at least one item for the mission to progress

<br>

### `damage`
*   **Action:** Dealing damage to a mob or player.
*   **Config:**
    *   `entity`: [Entity Matcher](#entity-matcher) for victim.
    *   `item`: [Item Matcher](#item-matcher) for item used.
*   **Progress:** Counts the amount of damage dealt.

**Example:**
```yaml
type: damage
targets:
  entity:
    monster: true # Any hostile mob
  item:
    materials: ["BOW", "CROSSBOW"]
```

<br>

### `enchant`
*   **Action:** Enchanting an item in an Enchanting Table or Anvil.
*   **Config:**
    *   `item`: [Item Matcher](#item-matcher) for item being enchanted, `enchants` section will apply for the enchants the item previously had.
    *   `enchants`: Matches the specific enchantments added, follows same style as the enchants sub section in [Item Matcher](#item-matcher).
    *   `ignore_anvil`: (True/false) If `true`, only counts Enchanting Tables. Defaults to `false`.

**Example:**
```yaml
type: enchant
targets:
  item:
    enchants:
      unbreaking: # none here, just that the item must have had unbreaking on it before the fortune was applied
    materials: ["*_PICKAXE"]
  enchants:
    fortune: 1+
```

<br>

### `brew`
*   **Action:** Brewing a potion in a Brewing Stand.
*   **Config:**
    *   `item`: [Item Matcher](#item-matcher) for the brewed potion, the `potion_types` option is what you should use here.
    *   `effects`: List of [PotionEffectTypes](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html) to support custom potions.

**Example:**
```yaml
type: brew
targets:
  effects:
    - "STRENGTH"
    - "SPEED"
```

<br>

### `potion`
*   **Action:** Being affected by a potion (Drink or Splash).
*   **Config:**
    *   `item`: [Item Matcher](#item-matcher) for the brewed potion, the `potion_types` option is what you should use here.
    *   `effects`: List of [PotionEffectTypes](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html) to support custom potions.

**Example:**
```yaml
type: potion
targets:
  effects: ["INVISIBILITY"]
```