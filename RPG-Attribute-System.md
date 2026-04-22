# 🛡️ RPG Attribute System

**RPG Attribute System** (formerly *MOTP*) is a lightweight RPG-style mod that enhances gameplay by giving players dynamic stats that grow automatically as they level up. No complicated point systems, no manual upgrades—just fully configurable, automatic progression.

---

## ✨ Key Features

* **Custom Attribute Engine:** Scales Health, Damage, Defense, Speed, Stamina, and custom attributes dynamically.
* **Configurable Scaling Formulas:** Total control over how fast players level up and what stats they gain.
* **UI Overlays:** Clean HUD elements for stat previews, VP (experience), and level-up points.
* **Level-Up Rewards:** Configure commands to trigger at specific levels (e.g., unlocking attributes or giving items).
* **Item Locking:** Restrict the use of certain weapons or tools until a player reaches a specific attribute level.
* **Multi-Loader Support:** Works seamlessly on both Forge and NeoForge.

---

## 🛠️ Requirements & Setup

Before playing or configuring the mod, ensure you have the following installed:
1. **Forge** or **NeoForge**
2. **JAUML Library** (Required dependency)
3. A supported Minecraft version (1.16.5 → 1.21.5)

### Useful Commands
* `/ras lock <attribute_id> [target]`: Lock a specific attribute for a player.
* `/ras unlock <attribute_id> [target]`: Unlock a specific attribute.

---

## ⚙️ Configuration Guide (v2.0.0+)

The RPG Attribute System is incredibly flexible. Below is a breakdown of the JSON configuration files used to customize the experience.

### 1. Global Settings (`setting.json`)
Controls the core mechanics of the leveling system.

* `use_vanilla_xp`: Toggle between standard Minecraft XP (`true`) or the custom VP system (`false`).
* `max_player_level`: The maximum level a player can reach.
* `points_per_level`: How many stat points are awarded upon leveling up.
* `on_death_reset`: If `true`, the player's level resets to 1 upon death.
* `first_level_vp`: The amount of VP required to hit Level 1.
* `levels_scale_interval`: Define custom VP scaling multipliers for different level brackets (e.g., leveling from 1-50 requires less VP scaling than 101-200).
* `global_stats_ui_color`: Change the color of the HUD text using Minecraft color codes (e.g., `§6` for gold).

### 2. Level-Up Rewards (`levelup_rewards.json`)
Trigger commands when a player reaches a specific level. Great for unlocking features or giving starter gear.

```json
{
  "rewards": [
    "[level]2[levelEnd]give @p minecraft:iron_axe 1",
    "[level]4[levelEnd]ras unlock 4" // Unlocks attribute ID 4 at level 4
  ],
  "random_rewards_level": 31.0, // Level at which random rewards begin
  "random_rewards": [
    "[chance]2[chanceEnd]give @p minecraft:netherite_sword 1"
  ]
}
```

### 3. Item Locks (`items_lock.json`)
Prevent players from using powerful items until they meet the attribute requirements.
* `show_tooltip`: If `true`, players will see the required level/attribute when hovering over the item.
* **Format:** `[item]minecraft:diamond_sword[itemEnd][attribute]2[attributeEnd][level]10[levelEnd]`

### 4. Dimension & Boss Drop Rates (`droprate.json`)
Control how much VP is earned based on the dimension or enemy.
* `dimensions_drop_rates`: Set VP multipliers (e.g., The End gives 2x VP compared to the Overworld).
* `bosses_list`: Define which mobs are considered bosses. Defeating these will drop the **Scroll of Rebirth** or **Tome of Ascension**.

### 5. Custom Attributes (`attributes/attribute_X.json`)
Define exactly what each attribute does and how it scales.
* `display_name`: The name shown in the UI (e.g., "Vitality").
* `init_val_attribute`: The starting value of this stat at Level 1.
* `max_level`: The maximum level this specific attribute can reach.
* `base_value_per_point`: How much the stat increments per level.
* `cmd_to_exc`: The underlying Minecraft command executed when the attribute levels up. 
  * *Example:* `["/attribute @p generic.max_health base set [param(0.1)]"]`

### 6. HUD Display (`display/attribute_X.json`)
Control what attributes the player actually sees on their screen.
* `enable`: Toggle visibility on the HUD.
* `attribute_namespace` & `attribute_name`: Link the display to the actual gameplay attribute (e.g., `minecraft` and `generic.max_health`).

---

## 🔗 Links & Support
* **Discord:** [Join the Community](https://discord.gg/TJc3CxR4jK)
* **GitHub:** [MeherBenSalem](https://github.com/MeherBenSalem)
* **Modrinth:** [NightBeam Studio](https://modrinth.com/organization/nightbeam)
* **Website:** [nightBeam.cloud](https://www.nightBeam.cloud)