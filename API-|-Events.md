EasyMissions has **3** events that allow you to listen to mission progress and reward claiming and item creation. All events extend `EasyMissionsEvent`, meaning thus, both provide access to the **Player** the event is fired for, the **Mission** object involved, and the **ItemStack** representing the mission item.

> Note: modification made to the Mission object in the events will not be saved to the item unless you do it manually, to save them you'll have to call API method `updateMissionData` with the new mission object

### 1. MissionProgressEvent
Fired when a player performs an action that matches a mission's requirements (e.g., breaking a block, fishing, killing a mob), but **before** the progress is saved to the item.

*   **Cancellable:** Yes

#### What you can get:
*   `getOldProgress()`: The progress value before this event (int).
*   `getNewProgress()`: The new progress value (int).
*   `getMission()`: The `Mission` data object.
*   `getMissionItem()`: The `ItemStack` in the player's inventory representing the item.

#### What you can do:
*   **Modify Progress:** Use `setNewProgress(int)` to change how much progress the player gets on the mission.
    *   *Example:* `event.setNewProgress(event.getOldProgress() + 2);`.
*   **Cancel:** Use `setCancelled(true)` to prevent the mission from progressing.

#### Note:
Do not manually use `mission.setProgress()` inside this event. you can use `event.setNewProgress()`. Which benefits you because the plugin handles saving the new progress to the item for you after the event is called.

---

### 2. MissionClaimEvent
Fired when a player interacts with a **completed** mission item to claim their rewards.

*   **Cancellable:** Yes

#### What you can get:
*   `getCommands()`: An immutable `List<String>` of commands, those are taken from the `MissionConfig` on the mission.
*   `getMission()`: The `Mission` data object.
*   `getMissionItem()`: The `ItemStack` of the mission being claimed.

#### What you can do:
*   **Set Rewards:** Use `setCommands(List<String>)` to overwrite the rewards for **this** event only. You can clone and modify the original list and set it to use the new list using this method.
    *   *Note:* The placeholders (like `<player>`) are processed for you.
*   **Cancel:** Use `setCancelled(true)` to stop the player from claiming. This means the item will not be removed from their inventory.

---

### 3. MissionCreateEvent
Fired whenever a mission is generated through plugin commands (like `/easymissions give` or `/easymissions random`). This event does **not** fire when missions are created manually via the API methods.

*   **Cancellable:** Yes

#### What you can get:
*   `getSource()`: The `Source` enum indicating how the mission was generated (e.g., `GIVE`, `RANDOM`, `RANDOM_CATEGORY`).
*   `getMissionConfig()`: The `MissionConfig` object containing the configuration data for the mission being created.
*   `getMission()`: The `Mission` data object.
*   `getMissionItem()`: The `ItemStack` that will be given to the player.

#### What you can do:
*   **Cancel:** Use `setCancelled(true)` to prevent the mission from being created and given to the player.

#### Note:
This event fires **before** the item is added to the player's inventory. This allows you to inspect the mission or deny specific players from receiving specific mission categories via commands.