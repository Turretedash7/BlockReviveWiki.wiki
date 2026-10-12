# Permissions

BlockRevive uses a flexible permission system to control access to features, regions, and rewards. This page documents all available permissions and their usage.

---

## Table of Contents
- [Core Permissions](#core-permissions)
- [Rewards Permissions](#rewards-permissions)
- [Region-Specific Permissions](#region-specific-permissions)
- [Permission Setup Examples](#permission-setup-examples)
- [Permission Hierarchy](#permission-hierarchy)

---

## Core Permissions

These are the main permissions for plugin management and features.

| Permission | Description | Default | Usage/Effect |
|------------|-------------|---------|--------------|
| `blockrevive.admin` | Full administrative access to all plugin features | `op` | Required for all `/blockrevive` commands, region management, selection tool, and rewards admin commands |
| `blockrevive.bypass` | Bypass regeneration and protection in ALL regions | `op` | Allows breaking/placing blocks without triggering regeneration or protection mechanics |
| `blockrevive.rewards` | Access to the rewards GUI | `true` | Allows players to open `/blockrevive rewards` GUI (configurable in `rewards.yml`) |

### Details

#### `blockrevive.admin`
Grants full administrative access to plugin features. Users with this permission can:
- Use the selection wand (`/blockrevive wand`)
- Set positions (`/blockrevive pos1`, `/blockrevive pos2`)
- Create regions (`/blockrevive create <name>`)
- Remove regions (`/blockrevive remove <name>`)
- List regions (`/blockrevive list`)
- View region info (`/blockrevive info`)
- Reload configuration (`/blockrevive reload`)
- Manage schematics (`/blockrevive schematics`, `/blockrevive paste`)
- Reset player rewards (`/blockrevive rewards reset <player> <reward|all>`)
- Reload rewards (`/blockrevive rewards reload`)

> **Security fix in v1.0.8:** both of those subcommands previously had **no permission
> check at all** — any player on the server could wipe another player's reward data or
> roll back everyone's progress. They now require `blockrevive.admin`. The rewards GUI
> itself stays public on `blockrevive.rewards`.

#### `blockrevive.bypass`
Allows users to interact with blocks in regeneration regions without triggering protection or regeneration. 

**Use cases:**
- Staff members who need to edit regions
- Trusted builders working in regeneration areas
- Admins performing maintenance

**Important:** This bypasses ALL region restrictions, including custom permissions and WorldGuard integration.

<img width="693" height="196" alt="image" src="https://github.com/user-attachments/assets/9ba37745-c06f-4e16-af53-498dbdac0c1a" />

#### `blockrevive.rewards`
Controls access to the rewards GUI. This is the default permission for opening `/blockrevive rewards`.

> **Changed in v1.0.8:** this permission is now actually enforced. Before 1.0.8 the GUI
> never checked it, so denying it had no effect and every player could open the menu.

**Customization:** You can change this permission in `rewards.yml`:
```yaml
permissions:
  gui-access: "blockrevive.rewards"  # Change to your custom permission
```

---

## Rewards Permissions

The rewards system has its own permission structure for fine-grained control.

### GUI Access Permission

| Permission | Description | Default | Configurable |
|------------|-------------|---------|--------------|
| `blockrevive.rewards` | Open the rewards GUI | `true` | Yes, in `rewards.yml` |

**Configuration Example:**
```yaml
permissions:
  gui-access: "your.custom.permission"  # Players need this to open /blockrevive rewards
  admin-reset: "blockrevive.admin"       # Required for reset commands
```

### Per-Reward Permissions

You can require specific permissions for individual rewards. Players without the permission won't see the reward in the GUI.

**Configuration Example:**
```yaml
rewards:
  vip_miner:
    name: "&6&lVIP Exclusive Reward"
    permission-required: true
    permission: "blockrevive.reward.vip"
    # ... rest of reward config
```

**Common Use Cases:**

| Permission Pattern | Description | Example |
|-------------------|-------------|---------|
| `blockrevive.reward.<name>` | Per-reward access | `blockrevive.reward.stoneminer` |
| `blockrevive.reward.vip` | VIP-only rewards | Grant to donors/VIPs |
| `blockrevive.reward.premium` | Premium rewards | Grant to premium members |
| `blockrevive.reward.staff` | Staff-only rewards | Grant to helpers/mods |

**Example Permissions:**
- `blockrevive.reward.stoneminer` - Access to Stone Miner reward
- `blockrevive.reward.masterminer` - Access to Master Miner reward
- `blockrevive.reward.orecollector` - Access to Ore Collector reward
- `blockrevive.reward.vip` - Access to VIP exclusive rewards

---

## Region-Specific Permissions

Control which players can mine in specific regeneration regions using per-region permissions.

### Permission Format

```
blockrevive.region.<regionname>
```

Where `<regionname>` is the exact name of your region (case-sensitive, lowercase recommended).

### Configuration

Enable region permissions in your region config file:

**File:** `plugins/BlockRevive/regions/<regionname>.yml`

```yaml
# ============================================================
# PERMISSION REQUIREMENT
# ============================================================
# Set to true to require a specific permission to mine here
requiresPermission: true

# Players will need: blockrevive.region.<regionname>
# Example: For "iron_mine" region, players need:
#   blockrevive.region.iron_mine
```

### How It Works

When `requiresPermission: true`:

1. **WorldGuard Check First**: Player must have WorldGuard build permission (if WorldGuard is installed)
2. **Region Permission Check**: Player must have `blockrevive.region.<regionname>`
3. **Both Required**: Player needs BOTH permissions to mine

When `requiresPermission: false` (default):
- Only WorldGuard permissions are checked (if WorldGuard is installed)
- Or anyone can mine (if no WorldGuard)

### Examples

| Region Name | Required Permission | Who Can Mine |
|-------------|---------------------|--------------|
| `iron_mine` | `blockrevive.region.iron_mine` | Players with this permission + WorldGuard access |
| `vip_mine` | `blockrevive.region.vip_mine` | VIP players with this permission |
| `donor_area` | `blockrevive.region.donor_area` | Donors with this permission |
| `public_mine` | None (`requiresPermission: false`) | Anyone with WorldGuard access |

### Setup Example

**1. Create a VIP mining region:**

```bash
/blockrevive create vip_mine
```

**2. Edit `regions/vip_mine.yml`:**

```yaml
requiresPermission: true
```

**3. Grant permission to VIP players:**

```bash
# LuckPerms example
/lp group vip permission set blockrevive.region.vip_mine true

# Or for a specific player
/lp user PlayerName permission set blockrevive.region.vip_mine true
```

**4. Result:**
- Only players with `blockrevive.region.vip_mine` can mine in the vip_mine region
- Non-VIP players see the "no permission" message when trying to mine

---

## Permission Setup Examples

### Example 1: Basic Server Setup

**Default players:**
```yaml
permissions:
  - blockrevive.rewards  # Can use rewards GUI
```

**Staff members:**
```yaml
permissions:
  - blockrevive.admin    # Full access
  - blockrevive.bypass   # Can break blocks without regeneration
```

---

### Example 2: VIP/Premium System

**Free players:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.starter_mine
  - blockrevive.region.public_mine
```

**VIP players:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.starter_mine
  - blockrevive.region.public_mine
  - blockrevive.region.vip_mine
  - blockrevive.reward.vip
```

**Premium players:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.*  # Access to all regions
  - blockrevive.reward.*  # Access to all rewards
```

---

### Example 3: Rank Progression System

**Novice Rank:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.beginner_mine
  - blockrevive.reward.stoneminer
```

**Apprentice Rank:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.beginner_mine
  - blockrevive.region.intermediate_mine
  - blockrevive.reward.stoneminer
  - blockrevive.reward.orecollector
```

**Expert Rank:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.beginner_mine
  - blockrevive.region.intermediate_mine
  - blockrevive.region.advanced_mine
  - blockrevive.reward.stoneminer
  - blockrevive.reward.orecollector
  - blockrevive.reward.masterminer
```

---

### Example 4: Staff Hierarchy

**Helper:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.*  # Access all regions for helping players
```

**Moderator:**
```yaml
permissions:
  - blockrevive.rewards
  - blockrevive.region.*
  - blockrevive.bypass  # Can break blocks to fix issues
```

**Admin:**
```yaml
permissions:
  - blockrevive.admin  # Full control
  - blockrevive.bypass
  - blockrevive.rewards
  - blockrevive.region.*
  - blockrevive.reward.*
```

---

## Permission Hierarchy

### Inheritance Rules

1. **Admin Override**: `blockrevive.admin` allows access to everything
2. **Bypass Override**: `blockrevive.bypass` bypasses all region restrictions
3. **Specific Permissions**: Region and reward permissions are checked individually

### Wildcards

You can use wildcards in your permission plugin:

| Wildcard | Grants Access To | Use Case |
|----------|------------------|----------|
| `blockrevive.*` | Everything | Server owner/admin |
| `blockrevive.region.*` | All regions | Premium members |
| `blockrevive.reward.*` | All rewards | Donators |

**LuckPerms Example:**
```bash
/lp group premium permission set blockrevive.region.* true
/lp group donator permission set blockrevive.reward.* true
```

---

## Permission Plugin Setup

### LuckPerms Examples

**Grant admin permission:**
```bash
/lp user PlayerName permission set blockrevive.admin true
/lp group admin permission set blockrevive.admin true
```

**Grant region access:**
```bash
/lp user PlayerName permission set blockrevive.region.iron_mine true
/lp group vip permission set blockrevive.region.vip_mine true
```

**Grant reward access:**
```bash
/lp user PlayerName permission set blockrevive.reward.vip true
/lp group donator permission set blockrevive.reward.premium true
```

**Grant all region access to a group:**
```bash
/lp group premium permission set blockrevive.region.* true
```

---

### PermissionsEx (PEX) Examples

```yaml
groups:
  default:
    permissions:
      - blockrevive.rewards
      - blockrevive.region.starter_mine
  
  vip:
    permissions:
      - blockrevive.rewards
      - blockrevive.region.*
      - blockrevive.reward.vip
  
  admin:
    permissions:
      - blockrevive.*
```

---

### GroupManager Examples

```yaml
groups:
  Default:
    permissions:
      - blockrevive.rewards
      - blockrevive.region.starter_mine
  
  VIP:
    permissions:
      - blockrevive.rewards
      - blockrevive.region.vip_mine
      - blockrevive.reward.vip
  
  Admin:
    permissions:
      - blockrevive.admin
      - blockrevive.bypass
```

---

## Troubleshooting

### "You don't have permission to do that!"

**For players:**
1. Check if they have the required permission node
2. Verify permission plugin is working (`/lp user <name> permission check blockrevive.<permission>`)
3. Check region-specific permissions are set correctly

**For regions:**
1. Verify `requiresPermission` is set correctly in region config
2. Check exact region name matches permission (case-sensitive)
3. Ensure WorldGuard permissions are also granted (if using WorldGuard)

### Rewards not showing in GUI

1. Check `permission-required` setting in reward config
2. Verify player has the reward permission
3. Check GUI access permission (`blockrevive.rewards` by default)

### Can't access admin commands

1. Ensure `blockrevive.admin` permission is granted
2. Check if player is OP (admin permission is OP by default)
3. Verify permission plugin is loading correctly

---

## Default Permission Values

These are the default permission settings defined in `plugin.yml`:

```yaml
permissions:
  blockrevive.admin:
    description: Allows managing regeneration regions
    default: op
  
  blockrevive.rewards:
    description: Allows access to the rewards GUI
    default: true
  
  blockrevive.bypass:
    description: Allows breaking blocks normally in regeneration regions
    default: op
```

- `default: op` = Only server operators have this by default
- `default: true` = Everyone has this by default
- `default: false` = No one has this by default (must be granted)

---

## Best Practices

### Security Tips

1. **Never give `blockrevive.bypass` to regular players** - They can bypass all protections
2. **Use wildcards carefully** - `blockrevive.*` gives full admin access
3. **Test permissions** - Always test new permission setups with a test account

### Organization Tips

1. **Use consistent naming** - `blockrevive.region.<name>` format
2. **Document your permissions** - Keep a list of which groups have which permissions
3. **Use permission groups** - Instead of giving permissions per-player

### Performance Tips

1. **Use wildcards for large setups** - `blockrevive.region.*` instead of listing all regions
2. **Cache permissions** - Most permission plugins cache automatically
3. **Avoid duplicate permissions** - Don't grant both specific and wildcard permissions

---

## Integration with Other Plugins

### WorldGuard Integration

BlockRevive respects WorldGuard regions and permissions:

1. **WorldGuard checks first** - Player needs WorldGuard build permission
2. **BlockRevive checks second** - Player needs region permission (if enabled)
3. **Both required** - Player must pass both checks to mine

**Example Setup:**
```bash
# Grant WorldGuard permission
/rg addmember iron_mine_region PlayerName

# Grant BlockRevive permission
/lp user PlayerName permission set blockrevive.region.iron_mine true
```

### Vault Integration

For economy rewards, Vault handles economy permissions automatically. You don't need special permissions for receiving money rewards.

---

## Commands Quick Reference

| Command | Required Permission |
|---------|---------------------|
| `/blockrevive` | `blockrevive.admin` |
| `/blockrevive wand` | `blockrevive.admin` |
| `/blockrevive create <name>` | `blockrevive.admin` |
| `/blockrevive remove <name>` | `blockrevive.admin` |
| `/blockrevive list` | `blockrevive.admin` |
| `/blockrevive info` | `blockrevive.admin` |
| `/blockrevive reload` | `blockrevive.admin` |
| `/blockrevive rewards` | `blockrevive.rewards` (configurable) |
| `/blockrevive rewards reload` | `blockrevive.admin` |
| `/blockrevive rewards reset <player> [reward\|all]` | `blockrevive.admin` |

---

## Support

For more help with permissions:
- Check your permission plugin's documentation (LuckPerms, PEX, etc.)
- Visit the [Commands](https://github.com/Turretedash7/BlockReviveWiki/wiki/Commands) wiki page
- Join the BlockRevive Discord for live support

---

*Last updated for BlockRevive v1.0.8*