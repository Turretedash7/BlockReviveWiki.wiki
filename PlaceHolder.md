# Hologram Placeholders Guide

This guide explains how to use placeholders in BlockRevive holograms, including both **Region-Wide Holograms** and **Individual Block Holograms**.

---

## 📋 Table of Contents

- [Built-in Placeholders](#built-in-placeholders)
- [PlaceholderAPI Integration](#placeholderapi-integration)
- [Region-Wide Holograms](#region-wide-holograms)
- [Individual Block Holograms](#individual-block-holograms)
- [Examples](#examples)

---

## 🔧 Built-in Placeholders

### Region Hologram Placeholders

These placeholders are available in region-wide hologram configurations:

| Placeholder | Description | Example Output |
|------------|-------------|----------------|
| `{title}` | The hologram title from config | `Regenerating Blocks` |
| `{region}` | The region name | `mine1` |
| `{page}` | Current page number | `1` |
| `{totalPages}` | Total number of pages | `3` |
| `{blockId}` | The block's display name | `Diamond Ore` |
| `{x}` | Block X coordinate | `100` |
| `{y}` | Block Y coordinate | `64` |
| `{z}` | Block Z coordinate | `-200` |
| `{time}` | Formatted time remaining | `5m 30s` |

### Individual Block Hologram Placeholders

These placeholders are available in individual block hologram configurations:

| Placeholder | Description | Example Output |
|------------|-------------|----------------|
| `{time}` | Formatted time remaining | `5m 30s` |
| `{seconds}` | Raw seconds remaining | `330` |

---

## 🔌 PlaceholderAPI Integration

**Both region holograms and individual block holograms support PlaceholderAPI placeholders!**

### Available BlockRevive Placeholders

#### Player Statistics
- `%blockrevive_player_blocks_mined%` - Total blocks mined by player
- `%blockrevive_player_blocks_mined_formatted%` - Formatted with commas (1,234)
- `%blockrevive_player_current_region%` - Region name player is currently in

#### Region Statistics
- `%blockrevive_region_<name>_blocks%` - Total blocks in region
- `%blockrevive_region_<name>_regenerating%` - Blocks currently regenerating
- `%blockrevive_region_<name>_available%` - Blocks available to mine
- `%blockrevive_region_<name>_percentage%` - Percentage available (0-100)
- `%blockrevive_region_<name>_paused%` - Whether region is paused (true/false)
- `%blockrevive_region_<name>_world%` - World name of the region

#### Global Statistics
- `%blockrevive_total_regions%` - Total number of regions
- `%blockrevive_total_regenerating%` - Total regenerating blocks across all regions
- `%blockrevive_total_blocks_mined%` - Total blocks mined by all players
- `%blockrevive_total_blocks_mined_formatted%` - Formatted total (1,234,567)

> **Note:** Replace `<name>` with your actual region name (e.g., `mine1`)

---

## 🏗️ Region-Wide Holograms

Region-wide holograms display all regenerating blocks in a centralized location.

### Configuration Location

Configure in your region file: `plugins/BlockRevive/regions/<region-name>.yml`

### Configuration Structure

```yaml
hologramConfig:
  # Hologram location
  location:
    world: world
    x: 100.5
    y: 80.0
    z: -200.5

  # Display settings
  title: "&6&l⛏ MINING ZONE ⛏"
  subtitle: "&7Region: {region}"
  itemsPerPage: 5
  
  # Visual settings
  titleColor: "GOLD"
  subtitleColor: "GRAY"
  textColor: "WHITE"
  timeColor: "GREEN"
  borderColor: "DARK_GRAY"
  
  backgroundAlpha: 100
  textScale: 1.0
  seeThrough: false
  shadow: true
  showBorders: true
  compactMode: false
  lineSpacing: 0
  borderWidth: 15

  # Custom format strings (supports PlaceholderAPI!)
  format:
    titleLine: "  {title}"
    subtitleLine: "  {region}"
    blockLine: "&f{blockId} &7- X:{x} Y:{y} Z:{z} &a{time}"
    paginationLine: "&7Page {page}/{totalPages} &8(Right-click to cycle)"
```

### Where You Can Use Placeholders

You can use **both built-in placeholders AND PlaceholderAPI placeholders** in these format strings:

1. **titleLine** - The title/header line
2. **subtitleLine** - The subtitle line (usually shows region name)
3. **blockLine** - Each regenerating block's line
4. **paginationLine** - The pagination footer

---

## 🎯 Individual Block Holograms

Individual block holograms appear above each regenerating block.

### Configuration Location

Configure in:
- **Global config:** `plugins/BlockRevive/config.yml` (under `hologram:`)
- **Per-region:** `plugins/BlockRevive/regions/<region-name>.yml` (under `hologramConfig.individualHolograms:`)

### Configuration Structure

```yaml
# In config.yml (global settings)
hologram:
  enabled: true
  show-on-look: false
  format: "&e⏱ Respawn in: &f{time}"
  height-offset: 1.5
  background-alpha: 64
  text-scale: 1.0
  see-through: false
  shadow: true

# In region file (per-region override)
hologramConfig:
  individualHolograms:
    enabled: true
    showOnLook: false
    format: "&e⏱ Respawn in: &f{time}"
    heightOffset: 1.5
    backgroundAlpha: 64
    textScale: 1.0
    seeThrough: false
    shadow: true
```

### Where You Can Use Placeholders

You can use **both built-in placeholders AND PlaceholderAPI placeholders** in the `format` string.

---

## 💡 Examples

### Example 1: Region Hologram with Stats

Show region availability percentage and total regenerating blocks:

```yaml
hologramConfig:
  title: "&6&l⛏ MINE STATUS ⛏"
  subtitle: "&7Available: &a%blockrevive_region_mine1_percentage%%"
  
  format:
    titleLine: "  {title}"
    subtitleLine: "  {subtitle} &8| &7Regenerating: &c%blockrevive_region_mine1_regenerating%"
    blockLine: "&f{blockId} &7- X:{x} Y:{y} Z:{z} &a{time}"
    paginationLine: "&7Page {page}/{totalPages} &8| &7Total Blocks: &b%blockrevive_region_mine1_blocks%"
```

**Result:**
```
  ⛏ MINE STATUS ⛏
  Available: 85.5% | Regenerating: 145
╠═════════════════╣
Diamond Ore - X:100 Y:64 Z:-200 5m 30s
Gold Ore - X:102 Y:64 Z:-198 4m 15s
Iron Ore - X:98 Y:65 Z:-202 3m 45s
Coal Ore - X:101 Y:63 Z:-199 2m 10s
Emerald Ore - X:99 Y:66 Z:-201 1m 5s
╠═════════════════╣
Page 1/3 | Total Blocks: 1000
╚═════════════════╝
```

---

### Example 2: Region Hologram with Global Stats

Show server-wide mining statistics:

```yaml
hologramConfig:
  title: "&6&lMINING HUB"
  subtitle: "&7Total Mined: &b%blockrevive_total_blocks_mined_formatted%"
  
  format:
    titleLine: "  {title}"
    subtitleLine: "  {subtitle}"
    blockLine: "&f{blockId} &8(&7{x}, {y}, {z}&8) &a{time}"
    paginationLine: "&7Page {page}/{totalPages} &8| &cAll Regions: %blockrevive_total_regenerating% regenerating"
```

**Result:**
```
  MINING HUB
  Total Mined: 1,234,567
╠═════════════════╣
Diamond Ore (100, 64, -200) 5m 30s
Gold Ore (102, 64, -198) 4m 15s
╠═════════════════╣
Page 1/2 | All Regions: 847 regenerating
╚═════════════════╝
```

---

### Example 3: Individual Hologram with Region Info

Show which region the block belongs to:

```yaml
# In region file
hologramConfig:
  individualHolograms:
    format: "&e⏱ {time} &8| &7Mine: &6%blockrevive_player_current_region%"
```

**Result:**
```
⏱ 5m 30s | Mine: mine1
```

---

### Example 4: Individual Hologram with Availability

Show how many blocks are available in the region:

```yaml
hologram:
  format: "&a{time} &8| &7Available: &f%blockrevive_region_mine1_available%/%blockrevive_region_mine1_blocks%"
```

**Result:**
```
5m 30s | Available: 855/1000
```

---

### Example 5: Compact Region Hologram

Minimal, clean display:

```yaml
hologramConfig:
  title: "&6⛏ {region}"
  compactMode: true
  showBorders: false
  
  format:
    titleLine: "{title} &8(&a%blockrevive_region_mine1_percentage%%&8)"
    subtitleLine: ""
    blockLine: "&f{blockId} &7{time}"
    paginationLine: "&8[{page}/{totalPages}]"
```

**Result:**
```
⛏ mine1 (87.5%)
Diamond Ore 5m 30s
Gold Ore 4m 15s
Iron Ore 3m 45s
[1/2]
```

---

### Example 6: Multi-line Individual Hologram

Use `|` to separate lines in individual holograms:

```yaml
hologram:
  format: "&6&l⛏ MINE ⛏|&e⏱ {time}|&7Available: &a%blockrevive_region_mine1_available%"
```

**Result:**
```
⛏ MINE ⛏
⏱ 5m 30s
Available: 855
```

---

### Example 7: Dynamic Region Display

Show if region is paused:

```yaml
hologramConfig:
  format:
    subtitleLine: "&7{region} &8[%blockrevive_region_mine1_paused%]"
    blockLine: "&f{blockId} &7{time} &8(World: %blockrevive_region_mine1_world%)"
```

---

### Example 8: Player-Specific Stats

Show player mining statistics on individual blocks:

```yaml
# Requires PlaceholderAPI
hologram:
  format: "&e⏱ {time}|&7You've mined: &b%blockrevive_player_blocks_mined%"
```

**Result:**
```
⏱ 5m 30s
You've mined: 1,234
```

---

## 🎨 Color Codes

Use `&` color codes in all format strings:

| Code | Color | Code | Color |
|------|-------|------|-------|
| `&0` | Black | `&8` | Dark Gray |
| `&1` | Dark Blue | `&9` | Blue |
| `&2` | Dark Green | `&a` | Green |
| `&3` | Dark Aqua | `&b` | Aqua |
| `&4` | Dark Red | `&c` | Red |
| `&5` | Dark Purple | `&d` | Light Purple |
| `&6` | Gold | `&e` | Yellow |
| `&7` | Gray | `&f` | White |

### Formatting Codes

| Code | Effect |
|------|--------|
| `&l` | **Bold** |
| `&o` | *Italic* |
| `&n` | <u>Underline</u> |
| `&r` | Reset formatting |

---

## 📝 Tips & Best Practices

1. **Test PlaceholderAPI placeholders** with `/papi parse me <placeholder>` before using them
2. **Keep individual holograms short** - they appear above blocks and can be distracting if too long
3. **Use compact mode** for region holograms in busy areas
4. **Multi-line holograms** use `|` as a separator in the format string
5. **Region-specific overrides** take priority over global settings
6. **Pagination** automatically appears when you have more blocks than `itemsPerPage`
7. **Show-on-look mode** only displays individual holograms when players look at the block

---

## ❓ Need Help?

If you have questions about using placeholders in holograms:

1. Check if PlaceholderAPI is installed: `/papi version`
2. Test your placeholder: `/papi parse me %blockrevive_region_mine1_available%`
3. Reload your config: `/blockrevive reload`
4. Check console for any errors

**Example Testing Flow:**
```
1. /papi parse me %blockrevive_region_mine1_available%
   → Output: 855

2. Edit region file with: 
   subtitle: "&7Available: &a%blockrevive_region_mine1_available%"

3. /blockrevive reload

4. Check your hologram - it should now show "Available: 855"
```

---

*Last Updated: v1.0.5 - PlaceholderAPI Integration*

