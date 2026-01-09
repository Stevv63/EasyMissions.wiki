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
