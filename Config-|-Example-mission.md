Below is an example configuration taken from `example.yml`.

```yaml
break_stone: # Mission top-level key
  default: default # the default mission to use for this config, it defaults to the base one, but we can use any valid one

  # Item display stuff
  name: "<gray>Stone Breaker</gray>" # Mission item display name
  completed_name: "<green>[NAME] (COMPLETED)</green>" # [NAME] will be replaced with the normal name

  lore: # Mission item lore. Use <task> to display the description below, there are many other placeholders you may use, check the wiki
    - "<task>"
    - ""
    - "<white>Progress: <green><progress></green>/<red><requirement></red></white>"

  completed_lore: # Lore when completed, [LORE!] in the first line will make it the normal lore but strikethrough
    - "<gray>You have cleared the path.</gray>"
    - ""
    - "<gold>Right-click to claim!</gold>"

  task: "Clear out the stone to make way for progress." # An objective of what to do to progress the mission, useful combined with default.yml
  item_rarity: "COMMON" # The minecraft item rarity of the item (cosmetic only)
  item_material: "PAPER" # The type of item for the mission. It's recommended to keep this at paper and use item_model to change its texture to avoid issues, https://jd.papermc.io/paper/1.21.11/org/bukkit/Material.html for valid materials
  item_model: # Custom item model, leave empty or remove if you don't wish to have a custom texture, you can use existing textures like minecraft:stone too
  completed_item_model: # Item model when completed, leave empty or remove to default to item model

  # Mission settings
  category: "easy" # Must match a category in config.yml
  type: "break" # Mission type, see wiki for list
  requirement_range: 4-59 # the range (inclusive), has many tricks for you to use, check out below and the wiki to see them
  blacklisted_worlds: [ "world_the_nether" ] # Worlds that this mission will not progress on.
  targets: # section to specify conditions for mission to progress, what you can have depends on the chosen type
    materials:
      - "*STONE" # wildcard for any block ending with stone, you can also use exact names like STONE or COBBLESTONE

 # You may also omit the "targets:" section and directly set the conditions, it would be like this:
 # materials:
 #   - "*STONE"


  # Custom options are additional settings for your mission config, other plugins can add their own options for you
  # An existing option is the permission one, it makes the mission only work for that permission or if you have one of the permissions
  custom_options:
    permission: # this is our custom option
      values:
        - "easymissions.break" # only players with this permission will be able to progress

  # Commands to run on mission claim.
  # "say" will send a message to the player, not the minecraft command
  # "minecraft:say" runs the real minecraft command
  # [REWARDS!] will execute the default rewards alongside your rewards if you put it
  rewards:
    - "say <green>Good job, you completed the mission yayay!"
    - "give <player> cobblestone 64"
```

> **Note:** The example above is a mission that progresses only if you have the `easymissions.break` permission and when you break any block ending with "stone" (e.g., cobblestone, stone).
