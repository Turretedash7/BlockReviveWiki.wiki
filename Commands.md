# Commands

BlockRevive provides a comprehensive set of commands for managing regeneration regions, rewards, and plugin settings. All commands use the `/blockrevive` base command.

---

## Table of Contents
- [Command Overview](#command-overview)
- [Selection & Region Creation](#selection--region-creation)
- [Region Management](#region-management)
- [Region Configuration](#region-configuration)
- [Reset Region to Original Blocks](#reset-region-to-original-blocks)
- [Rewards System](#rewards-system)
- [Schematic Commands](#schematic-commands)
- [System Commands](#system-commands)
- [Command Permissions](#command-permissions)

---

## Command Overview

All commands start with `/blockrevive`.

**Basic Syntax:**
```
/blockrevive <subcommand> [arguments]
```

**Permission Required:** Most commands require `blockrevive.admin`

**Quick Help:** Type `/blockrevive` or `/blockrevive help` to see all available commands in-game.

---

## Selection & Region Creation

Commands for selecting areas and creating regeneration regions.

### Get Selection Tool

```
/blockrevive wand
/blockrevive tool
/blockrevive give
```

**Description:** Gives you the Region Selection Wand (Enchanted Blaze Rod)

**Permission:** `blockrevive.admin`

**Usage:**
1. Get the wand with the command
2. **Left-click** a block to set Position 1
3. **Right-click** a block to set Position 2
4. Use `/blockrevive create <name>` to create the region

**Example:**
```
/blockrevive wand
```

---

### Set Positions Manually

```
/blockrevive pos1
/blockrevive setpos1

/blockrevive pos2
/blockrevive setpos2
```

**Description:** Set selection positions at your current location

**Permission:** `blockrevive.admin`

**Usage:**
- Stand where you want the position to be
- Run the command to set that corner

**Example:**
```
/blockrevive pos1
/blockrevive pos2
```

---

### Create Region

```
/blockrevive create <regionName>
```

**Description:** Creates a new regeneration region using your selected area

**Permission:** `blockrevive.admin`

**Requirements:**
- Both positions (pos1 and pos2) must be set
- Positions must be in the same world
- Region name must be unique

**Effect:**
- Creates a new region configuration file in `plugins/BlockRevive/regions/<regionName>.yml`
- Scans all blocks in the region
- Region starts active immediately

**Example:**
```
/blockrevive create iron_mine
/blockrevive create starter_area
/blockrevive create vip_zone
```

---

## Region Management

Commands for managing existing regions.

### List All Regions

```
/blockrevive list
```

**Description:** Shows all created regeneration regions

**Permission:** `blockrevive.admin`

**Output:**
- Region names
- Active/paused status
- World location

**Example:**
```
/blockrevive list
```

---

### View Region Info

```
/blockrevive info <regionName>
```

**Description:** Display detailed information about a region

**Permission:** `blockrevive.admin`

**Shows:**
- Region name and world
- Boundary coordinates (min/max)
- Block count
- Regeneration status (active/paused)
- Permission requirement status
- Hologram settings
- Custom block times

**Example:**
```
/blockrevive info iron_mine
```

---

### Visualize Region Boundaries

```
/blockrevive view <regionName>
/blockrevive visualize <regionName>
```

**Description:** Shows the region boundaries with particle effects

**Permission:** `blockrevive.admin`

**Effect:**
- Displays particles outlining the region boundaries
- Helps verify region size and location
- Particles are visible only to you

**Example:**
```
/blockrevive view iron_mine
/blockrevive visualize starter_area
```

---

### List Region Blocks

```
/blockrevive blocks <regionName>
```

**Description:** Shows all block types in the region and their custom regeneration times

**Permission:** `blockrevive.admin`

**Output:**
- List of all block types
- Custom regeneration times (if set)
- Default times (if no custom time)

**Example:**
```
/blockrevive blocks iron_mine
```

---

### Remove Region

```
/blockrevive remove <regionName>
/blockrevive delete <regionName>
```

**Description:** Permanently deletes a regeneration region

**Permission:** `blockrevive.admin`

**Effect:**
- Removes region from memory
- Deletes region configuration file
- **Warning:** This action cannot be undone!

**Example:**
```
/blockrevive remove old_mine
/blockrevive delete unused_region
```

---

## Region Configuration

Commands for configuring region settings.

### Set Block Regeneration Time

```
/blockrevive settime <regionName> <blockType> <seconds>
```

**Description:** Set custom regeneration time for a specific block type in a region

**Permission:** `blockrevive.admin`

**Arguments:**
- `regionName` - Name of the region
- `blockType` - Material name (e.g., STONE, DIAMOND_ORE)
- `seconds` - Time in seconds (-1 to remove custom time)

**Examples:**
```
/blockrevive settime iron_mine IRON_ORE 30
/blockrevive settime starter_area STONE 10
/blockrevive settime vip_mine DIAMOND_ORE 60
/blockrevive settime iron_mine IRON_ORE -1  (removes custom time)
```

**Tips:**
- Use `-1` to remove custom time and use global default
- Block type names are case-sensitive (use uppercase)
- Changes take effect immediately

---

### Set Hologram Location

```
/blockrevive sethologram <regionName>
```

**Description:** Set centralized hologram location for the region at your current position

**Permission:** `blockrevive.admin`

**Requirements:**
- Must be standing inside the region
- Region must have hologram settings enabled in config

**Effect:**
- Sets hologram location to your current position
- Updates region configuration file
- Hologram appears immediately (if enabled)

**Example:**
```
/blockrevive sethologram iron_mine
```

**See Also:** [Hologram Configuration Guide](https://github.com/Turretedash7/BlockReviveWiki/wiki/Config-and-Example‐region#hologram-configuration)

---

### Toggle Region Permission

```
/blockrevive permission <regionName> <enable|disable>
/blockrevive perm <regionName> <enable|disable>
```

**Description:** Enable or disable permission requirement for a region

**Permission:** `blockrevive.admin`

**Effect:**
- `enable` - Players need `blockrevive.region.<regionName>` to mine
- `disable` - Anyone with WorldGuard access can mine

**Examples:**
```
/blockrevive permission iron_mine enable
/blockrevive permission starter_area disable
/blockrevive perm vip_mine enable
```

**See Also:** [Permissions Guide](https://github.com/Turretedash7/BlockReviveWiki/wiki/Permissions#region-specific-permissions)

---

### Rescan Region Blocks

```
/blockrevive rescan <regionName>
```

**Description:** Rescans and updates all blocks in the region

**Permission:** `blockrevive.admin`

**Use Cases:**
- After manually editing blocks in the region
- After pasting a schematic
- To update block counts
- To refresh region data

**Effect:**
- Clears current block data
- Scans all blocks in region boundaries
- Updates configuration file

**Example:**
```
/blockrevive rescan iron_mine
```

---

### Pause Region Regeneration

```
/blockrevive pause <regionName>
```

**Description:** Temporarily pause regeneration in a region

**Permission:** `blockrevive.admin`

**Effect:**
- Stops all block regeneration in the region
- Players can still break blocks (they turn to bedrock)
- Blocks won't regenerate until resumed
- Useful for maintenance or events

**Example:**
```
/blockrevive pause iron_mine
```

---

### Resume Region Regeneration

```
/blockrevive resume <regionName>
```

**Description:** Resume regeneration in a paused region

**Permission:** `blockrevive.admin`

**Effect:**
- Restarts block regeneration
- Queued blocks begin regenerating
- Region returns to normal operation

**Example:**
```
/blockrevive resume iron_mine
```

---

### Reset Region to Original Blocks

```
/blockrevive reset <regionName>
```

**Description:** Restore every block in a region to the original type stored in its cache

**Permission:** `blockrevive.admin`

**Aliases:** `/blockrevive restore`

**Effect:**
- Cancels any blocks currently regenerating in the region
- Rebuilds the whole region from the cached originals
- Works on a live region - no need to pause first
- Shows progress as it goes on large regions
- Warns you if randomized regeneration is still enabled

**Example:**
```
/blockrevive reset diamond_mine
```

**When you need it:** after experimenting with
[randomized regeneration](Home#-randomized-block-regeneration-added-in-v107), or to undo
player mining and put a mine back exactly as you built it.

---

## Rewards System

Commands for managing the mining rewards system.

### Open Rewards GUI

```
/blockrevive rewards
```

**Description:** Opens the interactive rewards GUI for the player

**Permission:** `blockrevive.rewards` (configurable in `rewards.yml`)

**Features:**
- View all available rewards
- Check progress on current tiers
- Claim completed reward tiers
- View detailed tier information

**GUI Controls:**
- **Left-click** a reward to claim current tier (if available)
- **Right-click** a reward to view all tiers
- Click **Close** button to exit
- Click **Back** button to return to main rewards menu

**Example:**
```
/blockrevive rewards
```

**Note:** Players without permission see: *"You don't have permission to use this!"*

---

### Reload Rewards Configuration

```
/blockrevive rewards reload
```

**Description:** Reload the rewards configuration from disk

**Permission:** `blockrevive.admin`

**Effect:**
- Reloads `rewards.yml`
- Updates all reward definitions
- Updates GUI settings
- Does NOT reset player progress

**Use Cases:**
- After editing rewards.yml
- After adding new rewards
- After changing reward tiers

**Example:**
```
/blockrevive rewards reload
```

---

### Reset Player Rewards

```
/blockrevive rewards reset <playerName> <rewardId|all>
```

**Description:** Reset reward progress for a player

**Permission:** `blockrevive.admin`

**Arguments:**
- `playerName` - Target player (online or offline)
- `rewardId` - Specific reward ID to reset, or `all` for everything

**Reset Types:**

#### Reset All Rewards
```
/blockrevive rewards reset PlayerName all
```

**Effect:**
- Resets ALL claimed reward tiers
- Resets ALL reward progress (blocks mined)
- Resets notification status
- Resets global block mining statistics
- Complete fresh start for the player

**Example:**
```
/blockrevive rewards reset Steve all
/blockrevive rewards reset Notch all
```

#### Reset Specific Reward
```
/blockrevive rewards reset PlayerName <rewardId>
```

**Effect:**
- Resets ONLY the specified reward
- Clears claimed tiers for that reward
- Resets block progress for that reward only
- Other rewards remain unaffected
- Player can reclaim all tiers of that reward

**Examples:**
```
/blockrevive rewards reset Steve stone_miner
/blockrevive rewards reset Alex ore_collector
/blockrevive rewards reset Herobrine master_miner
```

**Available Reward IDs:**
Use `/blockrevive rewards reset <player>` (without reward ID) to see available rewards.

Common reward IDs (depends on your config):
- `stone_miner`
- `master_miner`
- `ore_collector`
- `vip_miner`

---

## Schematic Commands

Commands for working with WorldEdit/FAWE schematics. These commands require **FastAsyncWorldEdit** or **WorldEdit** to be installed.

### Paste Schematic

```
/blockrevive paste <schematicName> <regionName>
```

**Description:** Paste a schematic into a region

**Permission:** `blockrevive.admin`

**Requirements:**
- FastAsyncWorldEdit or WorldEdit installed
- Schematic file exists in WorldEdit schematics folder
- Region must exist

**Effect:**
- Pastes schematic at region's minimum position
- Automatically rescans region blocks
- Updates region configuration

**Example:**
```
/blockrevive paste iron_mine_layout iron_mine
/blockrevive paste starter_mine starter_area
```

**Schematic Location:**
- `plugins/FastAsyncWorldEdit/schematics/` (FAWE)
- `plugins/WorldEdit/schematics/` (WorldEdit)

---

### List Schematics

```
/blockrevive schematics
/blockrevive schem
```

**Description:** List all available schematics

**Permission:** `blockrevive.admin`

**Requirements:**
- FastAsyncWorldEdit or WorldEdit installed

**Output:**
- All `.schem` and `.schematic` files
- File names (without extension)

**Example:**
```
/blockrevive schematics
```

---

## System Commands

General plugin management commands.

### Reload Configuration

```
/blockrevive reload
```

**Description:** Reload plugin configuration files

**Permission:** `blockrevive.admin`

**Reloads:**
- `config.yml` (main configuration)
- All region files
- Language files
- **Does NOT reload rewards.yml** (use `/blockrevive rewards reload`)

**Use Cases:**
- After editing config.yml
- After changing region settings
- After updating language files

**Example:**
```
/blockrevive reload
```

---

### Save Plugin Data

```
/blockrevive save
```

**Description:** Manually save all plugin data to disk

**Permission:** `blockrevive.admin`

**Saves:**
- Region data
- Regenerating block states
- Player statistics (if applicable)
- Configuration changes

**Use Cases:**
- Before server restart
- After major changes
- Manual backup

**Example:**
```
/blockrevive save
```

**Note:** Plugin auto-saves periodically, manual save is usually not needed.

---

### Database Information

```
/blockrevive database
/blockrevive db
```

**Description:** Shows database status and information

**Permission:** `blockrevive.admin`

**Output:**
- Database type (MySQL)
- Connection status
- Table information
- Statistics

**Example:**
```
/blockrevive database
/blockrevive db
```

---

## Command Permissions

### Permission Summary

| Command Category | Permission Required | Default |
|-----------------|---------------------|---------|
| Selection & Creation | `blockrevive.admin` | op |
| Region Management | `blockrevive.admin` | op |
| Region Configuration | `blockrevive.admin` | op |
| Rewards GUI | `blockrevive.rewards` | true |
| Rewards Admin | `blockrevive.admin` | op |
| Schematic Commands | `blockrevive.admin` | op |
| System Commands | `blockrevive.admin` | op |

### Detailed Permissions

| Command | Permission | Notes |
|---------|-----------|-------|
| `/blockrevive wand` | `blockrevive.admin` | - |
| `/blockrevive pos1` | `blockrevive.admin` | - |
| `/blockrevive pos2` | `blockrevive.admin` | - |
| `/blockrevive create` | `blockrevive.admin` | - |
| `/blockrevive remove` | `blockrevive.admin` | - |
| `/blockrevive list` | `blockrevive.admin` | - |
| `/blockrevive info` | `blockrevive.admin` | - |
| `/blockrevive view` | `blockrevive.admin` | - |
| `/blockrevive blocks` | `blockrevive.admin` | - |
| `/blockrevive settime` | `blockrevive.admin` | - |
| `/blockrevive sethologram` | `blockrevive.admin` | - |
| `/blockrevive permission` | `blockrevive.admin` | - |
| `/blockrevive rescan` | `blockrevive.admin` | - |
| `/blockrevive pause` | `blockrevive.admin` | - |
| `/blockrevive resume` | `blockrevive.admin` | - |
| `/blockrevive rewards` | `blockrevive.rewards` | Configurable |
| `/blockrevive rewards reload` | `blockrevive.admin` | - |
| `/blockrevive rewards reset` | `blockrevive.admin` | - |
| `/blockrevive paste` | `blockrevive.admin` | Requires FAWE/WorldEdit |
| `/blockrevive schematics` | `blockrevive.admin` | Requires FAWE/WorldEdit |
| `/blockrevive reload` | `blockrevive.admin` | - |
| `/blockrevive save` | `blockrevive.admin` | - |
| `/blockrevive database` | `blockrevive.admin` | - |

**See Also:** [Full Permissions Guide](https://github.com/Turretedash7/BlockReviveWiki/wiki/Permissions)

---

## Command Examples

### Quick Setup Workflow

**1. Get selection tool:**
```
/blockrevive wand
```

**2. Select your area:**
- Left-click first corner
- Right-click opposite corner

**3. Create the region:**
```
/blockrevive create my_mine
```

**4. Configure block times:**
```
/blockrevive settime my_mine IRON_ORE 30
/blockrevive settime my_mine DIAMOND_ORE 60
```

**5. Set permission requirement:**
```
/blockrevive permission my_mine enable
```

**6. View region info:**
```
/blockrevive info my_mine
```

---

### Maintenance Workflow

**1. Pause region:**
```
/blockrevive pause iron_mine
```

**2. Edit blocks manually or paste schematic:**
```
/blockrevive paste new_layout iron_mine
```

**3. Rescan region:**
```
/blockrevive rescan iron_mine
```

**4. Resume region:**
```
/blockrevive resume iron_mine
```

---

### Rewards Management Workflow

**1. Player opens rewards GUI:**
```
/blockrevive rewards
```

**2. Admin edits rewards.yml file:**
- Add new rewards
- Modify tier requirements
- Change reward items

**3. Reload rewards:**
```
/blockrevive rewards reload
```

**4. Reset player if needed:**
```
/blockrevive rewards reset PlayerName stone_miner
```

---

## Command Aliases

Some commands have shorter aliases for convenience:

| Full Command | Aliases |
|-------------|---------|
| `/blockrevive wand` | `/blockrevive tool`, `/blockrevive give` |
| `/blockrevive pos1` | `/blockrevive setpos1` |
| `/blockrevive pos2` | `/blockrevive setpos2` |
| `/blockrevive remove` | `/blockrevive delete` |
| `/blockrevive view` | `/blockrevive visualize` |
| `/blockrevive permission` | `/blockrevive perm` |
| `/blockrevive schematics` | `/blockrevive schem` |
| `/blockrevive database` | `/blockrevive db` |

---

## Tab Completion

All commands support tab completion:

- Type `/blockrevive ` and press **Tab** to see available subcommands
- Type region names, block types, and player names with tab completion
- Schematic names auto-complete from your schematics folder

**Examples:**
```
/blockrevive set<Tab>  →  suggests: settime, sethologram, setpos1, setpos2
/blockrevive info <Tab>  →  suggests: iron_mine, starter_area, vip_mine
/blockrevive settime iron_mine DIA<Tab>  →  suggests: DIAMOND_ORE, DIAMOND_BLOCK
```

---

## Error Messages

### Common Errors and Solutions

| Error Message | Cause | Solution |
|--------------|-------|----------|
| "You don't have permission" | Missing permission | Grant `blockrevive.admin` or appropriate permission |
| "Region not found" | Invalid region name | Check `/blockrevive list` for correct names |
| "You must set both positions first" | Missing pos1 or pos2 | Use wand or `/blockrevive pos1` and `pos2` |
| "Both positions must be in the same world" | Positions in different worlds | Set both positions in the same world |
| "Region already exists" | Duplicate region name | Choose a different name or remove old region |
| "Player has never played on this server" | Invalid player name | Check spelling or player must have logged in once |
| "Reward does not exist" | Invalid reward ID | Check available rewards in `rewards.yml` |
| "You must be in the region" | Wrong location | Stand inside region boundaries |
| "Invalid block type" | Wrong material name | Use uppercase Bukkit material names (e.g., DIAMOND_ORE) |

---

## Tips & Tricks

### Command Tips

1. **Use Tab Completion** - Press Tab to auto-complete region names and block types
2. **Check Spelling** - Region names and block types are case-sensitive
3. **Visualize First** - Use `/blockrevive view` before making changes
4. **Test Small** - Create small test regions before large ones
5. **Save Often** - Use `/blockrevive save` after major changes

### Workflow Tips

1. **Plan Your Regions** - Decide boundaries before selecting
2. **Use Schematics** - Pre-build mines in creative, save as schematic
3. **Set Times Early** - Configure block times right after creation
4. **Document Settings** - Keep notes on region configurations
5. **Test Permissions** - Verify permission requirements with test accounts

### Performance Tips

1. **Smaller Regions** - Multiple small regions perform better than one huge region
2. **Reasonable Times** - Don't set regeneration times too low (< 5 seconds)
3. **Batch Changes** - Make multiple configuration changes, then reload once
4. **Regular Maintenance** - Periodically pause/rescan regions if blocks change

---

## Support

For more information:
- [Configuration Guide](https://github.com/Turretedash7/BlockReviveWiki/wiki/Config-and-Example‐region)
- [Permissions Guide](https://github.com/Turretedash7/BlockReviveWiki/wiki/Permissions)
- [Rewards System](https://github.com/Turretedash7/BlockReviveWiki/wiki/Rewards)

---

*Last updated for BlockRevive v1.0.8*