# Rewards System

The **Rewards System** in BlockRevive allows you to create mining-based challenges with multiple tiers and various reward types. Players mine specific blocks to progress through tiers and claim rewards through an interactive GUI.

---

## Table of Contents
- [Overview](#overview)
- [Configuration File](#configuration-file)
- [GUI Settings](#gui-settings)
- [Creating Rewards](#creating-rewards)
- [Block Type Requirements](#block-type-requirements)
- [Reward Tiers](#reward-tiers)
- [Reward Types](#reward-types)
- [Placeholders](#placeholders)
- [Commands](#commands)
- [Permissions](#permissions)
- [Examples](#examples)

---

## Overview

The rewards system tracks blocks mined by players and grants them rewards when they reach specific milestones. Key features:

- **Multi-Tier System**: Each reward can have multiple tiers (1, 2, 3, etc.)
- **Block-Specific Tracking**: Count specific block types or all blocks
- **Progressive Unlocking**: Players must claim tiers in order
- **Inventory Safety**: Prevents claiming when inventory is full
- **Auto-Notifications**: Players are notified when rewards unlock
- **Per-Reward Progress**: Each reward tracks its own block count independently
- **Custom GUI**: Fully customizable GUI with Nexo glyph support

---

## Configuration File

Location: `plugins/BlockRevive/rewards.yml`

The rewards system uses a separate configuration file from the main plugin config. All reward definitions, GUI settings, and system behavior are controlled through this file.

---

## GUI Settings

Configure the rewards GUI appearance and behavior:

```yaml
gui:
  title: "&6&lMining Rewards"
  size: 54  # Must be multiple of 9 (9, 18, 27, 36, 45, 54)

  # Tier detail GUI title (when right-clicking a reward to see all tiers)
  tier-detail-title: "&6&l{reward} &7- Tiers"
  
  # Custom GUI texture using custom-model-data (for non-Nexo users)
  custom-model-data: 0  # Set to your resource pack's model ID, 0 = disabled

  # Fill empty slots with a background item
  fill-empty-slots: true
  fill-item:
    material: GRAY_STAINED_GLASS_PANE
    name: " "
    custom-model-data: 0

  # Navigation buttons
  close-button:
    enabled: true
    slot: 49  # Bottom center
    material: BARRIER
    name: "&c&lClose"
    lore:
      - "&7Click to close this menu"

  back-button:
    enabled: true
    slot: 48  # Shown in tier detail GUI
    material: ARROW
    name: "&e&l← Back"
    lore:
      - "&7Click to go back"
```

### Nexo Glyph Support

If you're using Nexo with custom font glyphs, you can add custom GUI backgrounds:

```yaml
gui:
  # Example with Nexo glyphs and shift tags
  title: "<shift:-11><glyph:reward_gui><shift:-140>&6&lMining Rewards"
  tier-detail-title: "<shift:-11><glyph:reward_tier_gui><shift:-140>&6&l{reward} &7- Tiers"
```

**Shift Tags:**
- `<shift:-8>` shifts text 8 pixels LEFT
- `<shift:10>` shifts text 10 pixels RIGHT
- Use to align text with custom GUI backgrounds

---

## Creating Rewards

Each reward has a unique ID and contains multiple settings:

```yaml
rewards:
  stone_miner:  # Unique reward ID (use in commands)
    name: "&e&lStone Miner"
    description: "&7Mine stone blocks to unlock rewards"

    # Permission settings (optional)
    permission-required: false  # If true, player needs permission to see this reward
    permission: "blockrevive.reward.stoneminer"

    # Icon shown when ALL tiers are completed
    icon:
      material: STONE
      name: "&e&lStone Miner Reward Completed"  # Custom name
      lore:  # Custom lore
        - "&7You have mastered stone mining!"
        - "&7All tiers completed."
      glow: false  # Add enchantment glint effect
      custom-model-data: 0  # For custom textures

    # Define tiers (see Reward Tiers section)
    tiers:
      # ...
```

### Reward Properties

| Property | Description | Default |
|----------|-------------|---------|
| `name` | Display name of the reward | Required |
| `description` | Short description | Optional |
| `permission-required` | Whether permission is needed | `false` |
| `permission` | Permission node required | - |
| `icon` | Icon shown when all tiers complete | Required |
| `tiers` | Map of tier numbers to tier configs | Required |

---

## Block Type Requirements

Each tier can specify which blocks count towards progress using `blocks-mined-required`:

### Count ALL Blocks
Any block mined by the player counts:
```yaml
blocks-mined-required: []  # Empty list = all blocks
```

### Nexo Custom Blocks
Use the Nexo block id directly:
```yaml
blocks-mined-required:
  - ruby_ore
  - tin_ore
  - custom_stone
```

You can mix vanilla materials and Nexo ids in the same list:
```yaml
blocks-mined-required:
  - STONE        # vanilla
  - DIAMOND_ORE  # vanilla
  - ruby_ore     # Nexo
```

Matching ignores case, so lowercase Nexo ids and uppercase materials both work.

> **Fixed in v1.0.8:** Nexo ids were documented here from the start, but matching only
> ever used the vanilla block underneath a Nexo block — so a Nexo ore counted as the
> stone it sits on, and any tier requiring a Nexo id sat at zero forever. It works now.

### Specific Vanilla Blocks
Only certain vanilla blocks count:
```yaml
blocks-mined-required:
  - STONE
  - COBBLESTONE
  - ANDESITE
  - DIORITE
  - GRANITE
```

### Ore Collection
Track ore mining:
```yaml
blocks-mined-required:
  - DIAMOND_ORE
  - DEEPSLATE_DIAMOND_ORE
  - EMERALD_ORE
  - GOLD_ORE
```

### Crop Farming
Track crop harvesting:
```yaml
blocks-mined-required:
  - WHEAT
  - CARROTS
  - POTATOES
  - BEETROOTS
```

### Nexo Custom Blocks
Track custom blocks from Nexo:
```yaml
blocks-mined-required:
  - ruby_ore
  - tin_ore
  - custom_stone
```

### Mixed Vanilla & Nexo
Combine both types:
```yaml
blocks-mined-required:
  - STONE
  - ruby_ore
  - DIAMOND_ORE
  - custom_ore
```

> **Tip:** Display required blocks in the lore so players know what to mine!

---

## Reward Tiers

Tiers represent progressive milestones within a reward. Players must complete tiers in order (1, then 2, then 3, etc.).

### Tier Configuration

```yaml
tiers:
  1:  # Tier number
    # How many blocks needed for this tier
    blocks-required: 100

    # Which blocks count (see Block Type Requirements)
    blocks-mined-required:
      - STONE
      - COBBLESTONE

    # Display settings
    display-name: "&eNovice Stone Miner"
    lore:
      - "&7Progress: &a{progress}&7/&a{required}"
      - "&7Percentage: &e{percentage}%"
      - ""
      - "&eRequired Blocks:"
      - "&7• Stone, Cobblestone"
      - ""
      - "&6Rewards:"
      - "&7• &f64x Stone"
      - "&7• &f$500"
      - ""
      - "{status}"

    # Tier icon (shown in GUI)
    icon:
      material: COBBLESTONE
      custom-model-data: 0

    # Rewards to give when claimed
    rewards:
      - type: ITEM
        material: STONE
        amount: 64

      - type: MONEY
        amount: 500

      - type: COMMAND
        command: "give {player} diamond 1"
        console: true

      - type: MESSAGE
        message: "&aCongratulations! You've become a Novice Stone Miner!"

    # Sound played when claimed (optional)
    claim-sound:
      sound: entity.player.levelup
      volume: 1.0
      pitch: 1.0
```

### Tier Properties

| Property | Description | Required |
|----------|-------------|----------|
| `blocks-required` | Total blocks needed for this tier | Yes |
| `blocks-mined-required` | Which blocks count | Yes |
| `display-name` | Name shown in GUI | Yes |
| `lore` | Description lines (supports placeholders) | Yes |
| `icon` | Item icon for this tier | Yes |
| `rewards` | List of rewards to give | Yes |
| `claim-sound` | Sound effect when claimed | No |

---

## Reward Types

When a player claims a tier, they can receive multiple types of rewards:

### 1. ITEM - Give Items

Give items with optional enchantments and custom names/lore:

```yaml
- type: ITEM
  material: DIAMOND_PICKAXE
  amount: 1
  name: "&6&lMaster's Pickaxe"  # Optional
  lore:  # Optional
    - "&7A pickaxe for true masters"
  enchantments:  # Optional
    - EFFICIENCY:5
    - UNBREAKING:3
    - FORTUNE:3
```

**Properties:**
- `material`: Bukkit material name (required)
- `amount`: Stack size (required)
- `name`: Custom display name (optional)
- `lore`: Custom lore lines (optional)
- `enchantments`: List of "ENCHANTMENT:LEVEL" (optional)

### 2. MONEY - Give Currency

Give money using Vault economy:

```yaml
- type: MONEY
  amount: 10000
```

**Requirements:**
- Vault plugin installed
- Economy plugin installed (e.g., EssentialsX, CMI)
- `economy.enabled: true` in rewards.yml

### 3. COMMAND - Execute Commands

Run commands as console or player:

```yaml
- type: COMMAND
  command: "lp user {player} permission set blockrevive.vip true"
  console: true  # true = console, false = player
```

**Placeholders:**
- `{player}`: Player's name
- `{uuid}`: Player's UUID

**Common Uses:**
- Grant permissions (LuckPerms, etc.)
- Give crate keys
- Run custom plugin commands
- Trigger other plugin features

### 4. MESSAGE - Send Messages

Send custom messages to the player:

```yaml
- type: MESSAGE
  message: "&6&l[!] &eYou have become a Master Miner!"
```

Supports color codes and formatting.

---

## Placeholders

Use these placeholders in tier lore to show dynamic information:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{progress}` | Current blocks mined for this tier | `42` |
| `{required}` | Total blocks required for this tier | `100` |
| `{percentage}` | Progress percentage | `42.0` |
| `{status}` | Current status (from language file) | `✔ CLICK TO CLAIM` |

### Status Messages

Status messages are defined in language files (`lang/lang_en.yml`):

```yaml
reward:
  status:
    locked: "&c&l✖ LOCKED"
    available: "&a&l✔ CLICK TO CLAIM"
    claimed: "&7&l✓ CLAIMED"
    in-progress: "&e&l⚡ IN PROGRESS"
```

### Tier Detail GUI Placeholder

In `tier-detail-title`, you can use:
- `{reward}`: Reward name (without color codes)

---

## Commands

### Player Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/blockrevive rewards` | Open rewards GUI | `blockrevive.rewards` (configurable) |

### Admin Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/blockrevive rewards reload` | Reload rewards config | `blockrevive.admin` |
| `/blockrevive rewards reset <player> all` | Reset all rewards for a player | `blockrevive.admin` |
| `/blockrevive rewards reset <player> <reward_id>` | Reset specific reward for a player | `blockrevive.admin` |

**Examples:**
```
/blockrevive rewards
/blockrevive rewards reload
/blockrevive rewards reset Steve all
/blockrevive rewards reset Steve stone_miner
```

---

## Permissions

### Default Permissions

```yaml
permissions:
  gui-access: "blockrevive.rewards"  # Required to open GUI
  admin-reset: "blockrevive.admin"   # Required to reset rewards
```

You can change the GUI access permission in `rewards.yml`.

### Per-Reward Permissions

Optional per-reward permissions:

```yaml
rewards:
  vip_reward:
    name: "&6&lVIP Miner"
    permission-required: true
    permission: "blockrevive.reward.vip"
    # ...
```

Players without the permission won't see the reward in the GUI.

---

## Examples

### Example 1: Simple Stone Miner (3 Tiers)

```yaml
stone_miner:
  name: "&e&lStone Miner"
  description: "&7Mine stone blocks to unlock rewards"
  permission-required: false
  
  icon:
    material: STONE
    glow: false
    custom-model-data: 0
  
  tiers:
    1:
      blocks-required: 100
      blocks-mined-required:
        - STONE
        - COBBLESTONE
      display-name: "&eNovice Stone Miner"
      lore:
        - "&7Progress: &a{progress}&7/&a{required}"
        - "&7Percentage: &e{percentage}%"
        - ""
        - "&6Rewards:"
        - "&7• 64x Stone"
        - "&7• $500"
        - ""
        - "{status}"
      icon:
        material: COBBLESTONE
      rewards:
        - type: ITEM
          material: STONE
          amount: 64
        - type: MONEY
          amount: 500
      claim-sound:
        sound: entity.player.levelup
        volume: 1.0
        pitch: 1.0

    2:
      blocks-required: 500
      blocks-mined-required:
        - STONE
        - COBBLESTONE
      display-name: "&eApprentice Stone Miner"
      lore:
        - "&7Progress: &a{progress}&7/&a{required}"
        - "&7Percentage: &e{percentage}%"
        - ""
        - "&6Rewards:"
        - "&7• 128x Stone"
        - "&7• $1,500"
        - ""
        - "{status}"
      icon:
        material: STONE
      rewards:
        - type: ITEM
          material: STONE
          amount: 128
        - type: MONEY
          amount: 1500
        - type: ITEM
          material: IRON_PICKAXE
          amount: 1
          enchantments:
            - EFFICIENCY:2

    3:
      blocks-required: 1000
      blocks-mined-required:
        - STONE
        - COBBLESTONE
      display-name: "&eExpert Stone Miner"
      lore:
        - "&7Progress: &a{progress}&7/&a{required}"
        - "&7Percentage: &e{percentage}%"
        - ""
        - "&6Rewards:"
        - "&7• 256x Stone"
        - "&7• $5,000"
        - "&7• Diamond Pickaxe"
        - ""
        - "{status}"
      icon:
        material: STONE_BRICKS
      rewards:
        - type: ITEM
          material: STONE
          amount: 256
        - type: MONEY
          amount: 5000
        - type: ITEM
          material: DIAMOND_PICKAXE
          amount: 1
          enchantments:
            - EFFICIENCY:4
            - UNBREAKING:3
```

### Example 2: Master Miner (All Blocks)

```yaml
master_miner:
  name: "&6&lMaster Miner"
  description: "&7Mine any blocks to become a master"
  permission-required: false
  
  icon:
    material: DIAMOND_PICKAXE
    glow: true
    custom-model-data: 0
  
  tiers:
    1:
      blocks-required: 5000
      blocks-mined-required: []  # Empty = counts all blocks
      display-name: "&6Master Miner I"
      lore:
        - "&7Progress: &a{progress}&7/&a{required}"
        - "&7Percentage: &e{percentage}%"
        - ""
        - "&6Rewards:"
        - "&7• $10,000"
        - "&7• Netherite Pickaxe"
        - ""
        - "{status}"
      icon:
        material: DIAMOND_PICKAXE
      rewards:
        - type: MONEY
          amount: 10000
        - type: ITEM
          material: NETHERITE_PICKAXE
          amount: 1
          name: "&6&lMaster's Pickaxe"
          lore:
            - "&7A pickaxe for true masters"
          enchantments:
            - EFFICIENCY:5
            - UNBREAKING:3
            - FORTUNE:3
        - type: COMMAND
          command: "lp user {player} permission set blockrevive.master true"
          console: true
        - type: MESSAGE
          message: "&6&l[!] &eYou have become a Master Miner!"
      claim-sound:
        sound: ui.toast.challenge_complete
        volume: 1.0
        pitch: 1.0
```

### Example 3: Ore Collector (Specific Ores)

```yaml
ore_collector:
  name: "&b&lOre Collector"
  description: "&7Collect precious ores"
  permission-required: false
  
  icon:
    material: DIAMOND_ORE
    glow: true
    custom-model-data: 0
  
  tiers:
    1:
      blocks-required: 50
      blocks-mined-required:
        - DIAMOND_ORE
        - DEEPSLATE_DIAMOND_ORE
      display-name: "&bDiamond Hunter"
      lore:
        - "&7Progress: &a{progress}&7/&a{required}"
        - "&7Percentage: &e{percentage}%"
        - ""
        - "&eRequired Blocks:"
        - "&7• Diamond Ore"
        - "&7• Deepslate Diamond Ore"
        - ""
        - "&6Rewards:"
        - "&7• $2,000"
        - "&7• 16x Diamond"
        - ""
        - "{status}"
      icon:
        material: DIAMOND_ORE
      rewards:
        - type: MONEY
          amount: 2000
        - type: ITEM
          material: DIAMOND
          amount: 16
      claim-sound:
        sound: entity.player.levelup
        volume: 1.0
        pitch: 1.0
```

### Example 4: VIP Reward (Permission Required)

```yaml
vip_miner:
  name: "&6&lVIP Exclusive"
  description: "&7Special rewards for VIP members"
  permission-required: true
  permission: "blockrevive.reward.vip"
  
  icon:
    material: NETHER_STAR
    glow: true
    custom-model-data: 0
  
  tiers:
    1:
      blocks-required: 1000
      blocks-mined-required: []
      display-name: "&6&lVIP Tier 1"
      lore:
        - "&7Progress: &a{progress}&7/&a{required}"
        - ""
        - "&6Rewards:"
        - "&7• $50,000"
        - "&7• Legendary Crate Key"
        - ""
        - "{status}"
      icon:
        material: GOLD_BLOCK
      rewards:
        - type: MONEY
          amount: 50000
        - type: COMMAND
          command: "crate givekey {player} legendary 1"
          console: true
```

---

## System Configuration

### Auto-Announcement

Configure unlock notifications:

```yaml
announce-unlock:
  enabled: true
  broadcast: false  # true = all players, false = only the player
  message: "&e&l[!] &a{player} &ehas unlocked &f{reward} &7({tier})&e!"
```

### Economy Integration

```yaml
economy:
  enabled: true  # Set to false to disable money rewards
```

Requires **Vault** and an economy plugin (EssentialsX, CMI, etc.).

### Storage Settings

```yaml
storage:
  save-interval: 300  # Auto-save every 300 seconds (5 minutes)
```

Player reward data is stored in `reward_data.yml`.

---

## How It Works

### Progress Tracking

1. **Per-Reward Tracking**: Each reward tracks blocks independently
2. **Block Type Filtering**: Only blocks in `blocks-mined-required` count
3. **Current Tier**: Progress tracks only the current unclaimed tier
4. **Cumulative Requirements**: Tiers are cumulative (tier 2 requires tier 1's blocks + tier 2's blocks)

### Claiming Process

1. Player mines blocks matching the tier's requirements
2. When requirements are met, the tier becomes claimable
3. Player opens GUI and clicks the reward
4. Plugin checks:
   - Previous tiers are claimed
   - Current tier requirements are met
   - Player has inventory space
5. Rewards are given immediately
6. Progress resets for the next tier

### GUI Interactions

- **Left-Click**: Claim current tier (if available)
- **Right-Click**: View all tiers for this reward
- **Back Button**: Return to main rewards GUI
- **Close Button**: Close the GUI

### Reset Behavior

- **Reset All**: Clears all rewards and block mining stats
- **Reset Specific**: Clears only one reward's progress and claims
- Other rewards remain unaffected

---

## Language Files

All reward messages are in language files for multi-language support:

Location: `plugins/BlockRevive/lang/lang_en.yml`

```yaml
reward:
  status:
    locked: "&c&l✖ LOCKED"
    available: "&a&l✔ CLICK TO CLAIM"
    claimed: "&7&l✓ CLAIMED"
    in-progress: "&e&l⚡ IN PROGRESS"

  gui-opened: "&aOpened rewards menu!"
  reward-claimed: "&a&l[!] &eYou claimed: &f{reward} &7({tier})"
  reward-already-claimed: "&c&l[!] &cYou already claimed this reward!"
  reward-not-available: "&c&l[!] &cYou haven't unlocked this reward yet!"
  reward-all-tiers-completed: "&a&l[!] &aYou have completed all tiers for this reward!"
  no-permission: "&c&l[!] &cYou don't have permission to use this!"
  reward-unlocked: "&a&l[!] &eYou unlocked: &f{reward} &7({tier})&e! &7Use &f/blockrevive rewards &7to claim!"
  inventory-full: "&c&l[!] &cYour inventory is full! Make space and try again."
```

Edit these files to customize messages or add translations.

---

## Tips & Best Practices

### Design Tips

1. **Clear Lore**: Always show required blocks in the lore
2. **Balanced Progression**: Make tier 1 achievable, tier 2-3 challenging
3. **Meaningful Rewards**: Scale rewards with difficulty
4. **Use Sounds**: Add claim sounds for satisfying feedback
5. **Test Requirements**: Ensure block types are correct (case-sensitive!)

### Performance Tips

1. **Auto-Save**: Default 5 minutes is good for most servers
2. **Block Lists**: Keep `blocks-mined-required` lists reasonable
3. **Reward Count**: 5-10 rewards per server is optimal

### Common Mistakes

❌ **Wrong Material Names**: Use exact Bukkit material names
```yaml
material: diamond_ore  # Wrong
material: DIAMOND_ORE  # Correct
```

❌ **Missing Tier Order**: Tiers must be sequential (1, 2, 3...)
```yaml
tiers:
  1:  # Good
  3:  # Bad - missing tier 2!
```

❌ **Forgetting Vault**: Money rewards need Vault + economy plugin

❌ **No Inventory Space**: Players can't claim if inventory is full

---

## Troubleshooting

### "Reward not showing in GUI"
- Check `permission-required` setting
- Verify player has the permission
- Check reward is properly formatted

### "Progress not increasing"
- Verify block type names are correct (case-sensitive)
- Check if player is in a BlockRevive region
- Ensure PlaceholderAPI is installed (required for tracking)

### "Money rewards not working"
- Install Vault plugin
- Install economy plugin (EssentialsX, CMI, etc.)
- Set `economy.enabled: true` in rewards.yml

### "Can't claim reward"
- Check inventory space
- Verify previous tiers are claimed
- Check if player has enough progress

---

## Support

For more help:
- Join our [Discord](https://discord.gg/blockrevive) (if available)

---

*Last updated for BlockRevive v1.0.8*