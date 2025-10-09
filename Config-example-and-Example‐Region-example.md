## Config 


`# BlockRevive Plugin Configuration`

`# Time in seconds before a block regenerates back to its original state`
`# This is the default time used if no specific time is set for a block type`
`regeneration-time: 30`

`# Auto-save interval (in minutes)`
`# Automatically save regenerating block data every X minutes to prevent data loss on server crashes`
`# When the server restarts, blocks that were regenerating will be restored to their bedrock state`
`# and continue regenerating from where they left off`
`# Set to 0 to disable auto-save (not recommended)`
`auto-save-interval: 5`

`# Global per-block regeneration times (in seconds)`
`# These override the default regeneration-time for specific block types GLOBALLY`
`# Each region can have its own block times - see /plugins/BlockRevive/regions/<regionName>.yml`
`# Region-specific times take priority over these global settings`
`# Format: MATERIAL_NAME: time_in_seconds`
`block-regeneration-times:`
  `DIAMOND_ORE: 60`
  `DEEPSLATE_DIAMOND_ORE: 60`
  `EMERALD_ORE: 90`
  `DEEPSLATE_EMERALD_ORE: 90`
  `ANCIENT_DEBRIS: 120`
  `GOLD_ORE: 45`
  `DEEPSLATE_GOLD_ORE: 45`
  `IRON_ORE: 30`
  `DEEPSLATE_IRON_ORE: 30`
  `# Crop regeneration times (how long until they regrow)`
  `WHEAT: 45`
  `CARROTS: 45`
  `POTATOES: 45`
  `BEETROOTS: 45`
  `NETHER_WART: 60`
  `SWEET_BERRY_BUSH: 50`
  `COCOA: 55`
  `SUGAR_CANE: 40`
  `BAMBOO: 35`
  `CACTUS: 40`
  `MELON: 50`
  `PUMPKIN: 50`
  `# Add more blocks as needed`
  `# STONE: 10`
  `# COAL_ORE: 20`


`# ============================================================`
`# CROP HANDLING SETTINGS`
`# ============================================================`
`# Special handling for crops and plants that grow over time`
`crop-handling:`
  `# Enable special crop handling (recommended for food farms)`
  `enabled: true`

  `# PROGRESSIVE GROWTH SYSTEM ✨`
  `# When enabled, crops will visually grow through their stages during regeneration`
  `# Example: Wheat starts at age 0 (seeds) and grows to age 7 (fully grown) over the timer`
  `progressive-growth: true`

  `# List of materials considered "crops" for special handling`
  `# These blocks will use the crop-specific settings above`
  `crop-materials:`
    `- WHEAT`
    `- CARROTS`
    `- POTATOES`
    `- BEETROOTS`
    `- NETHER_WART`
    `- SWEET_BERRY_BUSH`
    `- COCOA`
    `- SUGAR_CANE`
    `- BAMBOO`
    `- CACTUS`
    `- MELON`
    `- PUMPKIN`
    `- MELON_STEM`
    `- PUMPKIN_STEM`
    `- TORCHFLOWER_CROP`
    `- PITCHER_CROP`
    `# Add custom crops here as needed`

`# Whether to show particles when a block is regenerating`
`show-particles: true`

`# Particle effect settings`
`particle-effects:`
  `# Show particles when a block breaks (before turning to bedrock)`
  `break-enabled: true`
  `break-particle: BLOCK  # Particle type when block breaks (auto-matches block type)`
  `break-amount: 20              # Number of particles to spawn`

  `# Show particles when a block regenerates (returns to original state)`
  `regenerate-enabled: true`
  `regenerate-particle: HAPPY_VILLAGER  # Particle type when block regenerates`
  `regenerate-amount: 15                 # Number of particles to spawn`

  `# Show particles while block is regenerating (bedrock state)`
  `bedrock-enabled: true`
  `bedrock-particle: SMOKE          # Particle type shown on bedrock`
  `bedrock-amount: 3                    # Particles per tick`
  `bedrock-interval: 20                 # Ticks between particle spawns (20 = 1 second)`

  `# Available particle types (Minecraft 1.21+):`
  `# HAPPY_VILLAGER - Green sparkles (recommended for regeneration)`
  `# HEART - Red hearts`
  `# FLAME - Fire particles`
  `# SMOKE - Gray smoke`
  `# ENCHANT - Enchanting symbols`
  `# WITCH - Purple particles`
  `# BLOCK - Block breaking particles (auto-matches block type)`
  `# DUST - Colored dust particles`
  `# PORTAL - Purple portal particles`
  `# END_ROD - White beam particles`
  `# TOTEM_OF_UNDYING - Golden particles`
  `# CLOUD - White cloud particles`
  `# FIREWORK - Colorful explosion particles`

`# Whether to play a sound when a block regenerates`
`play-sound: true`

`# Whether blocks drop items when mined in regeneration regions`
`drop-items: true`

`# Whether to drop experience when mining blocks in regeneration regions`
`drop-experience: true`

`# Whether OP players should bypass regeneration`
`# false = OPs experience regeneration (blocks turn to bedrock and regenerate)`
`# true = OPs can break blocks normally without regeneration`
`# Note: Players with the 'blockrevive.bypass' permission will always bypass regardless of this setting`
`ops-bypass-regeneration: false`

`# Prevent players from placing blocks in regeneration regions`
`prevent-block-placement: true`

`# Region Visualization Settings`
`# How long (in seconds) the region outline particles should last`
`visualization-duration: 10`

`# Hologram Settings`
`# Display a hologram above regenerating blocks showing countdown timer`
`hologram:`
  `# Enable/disable individual block holograms (countdown above each regenerating block)`
  `# If disabled, regeneration info will only show in the centralized region hologram`
  `# This reduces visual clutter and improves performance`
  `enabled: true`

  `# Show holograms only when player looks at the block (reduces visual clutter)`
  `# true = Hologram appears only when you look at the regenerating block`
  `# false = Hologram is always visible above regenerating blocks`
  `show-on-look: false`

  `# Maximum distance (in blocks) to show hologram when looking at block`
  `# Only used when show-on-look is true`
  `look-distance: 10`

  `# Height offset above the block (in blocks)`
  `height-offset: 1.5`

  `# Text format (supports & color codes)`
  `# Placeholders: {time} - formatted time (e.g., "30s", "1m 30s"), {seconds} - raw seconds`
  `format: "&e⏱ Respawn in: &f{time}"`

  `# Text scale (1.0 is normal size)`
  `text-scale: 1.0`

  `# Background transparency (0-255, where 0 is fully transparent and 255 is fully opaque)`
  `background-alpha: 64`

  `# Whether the text can be seen through blocks`
  `see-through: false`

  `# Whether the text has a shadow`
  `shadow: true`

`# Messages`
`messages:`
  `region-created: "&aRegion created successfully! Config file created at regions/{region}.yml"`
  `region-removed: "&aRegion removed successfully!"`
  `region-not-found: "&cRegion not found!"`
  `no-permission: "&cYou don't have permission to do that!"`
  `position-set: "&aPosition {position} set at {location}"`
  `block-regenerating: "&7This block will regenerate in {time} seconds..."`
  `cannot-place: "&cYou cannot place blocks in regeneration region '{region}'!"`
  `cannot-break-regenerating: "&cYou cannot break this crop while it's regenerating!"`

`# Enable debug logging (shows detailed information in console)`
`# Set to false to disable all debug messages for cleaner logs`
`debug: false`

**updated 10/10/2025**

## Example-region

# ============================================================
# EXAMPLE REGION CONFIGURATION FILE
# ============================================================
# This is an example of what a region configuration file looks like.
# When you create a region with /blockrevive create <name>,
# a file like this is automatically created at:
# /plugins/BlockRevive/regions/<regionName>.yml
#
# Copy this file and rename it to match your region name if needed.
# ============================================================

# Region name (automatically set when region is created)
name: example-region

# World UUID (automatically set when region is created)
world: 00000000-0000-0000-0000-000000000000

# Total number of blocks cached in this region (automatically updated)
block-count: 0

# ============================================================
# PERMISSION REQUIREMENT
# ============================================================
# Set to true to require players to have a specific permission
# to mine blocks in this region.
#
# When enabled, players MUST have the permission:
#   blockrevive.region.<regionname>
#
# Example: For a region named "iron_mine", players need:
#   blockrevive.region.iron_mine
#
# This works IN ADDITION to WorldGuard permissions.
# Players need BOTH WorldGuard build permission AND this
# region permission to break blocks.
#
# Set to false or remove this line to allow anyone with
# WorldGuard build permission to mine here.
# ============================================================
requiresPermission: false

# ============================================================
# BLOCK REGENERATION TIMES
# ============================================================
# Edit the times below to customize how long each block type
# takes to regenerate in THIS SPECIFIC REGION.
#
# Format: BLOCK_TYPE: time_in_seconds
#
# - Set a positive number (e.g., 60) for custom regeneration time
# - Set to -1 to remove custom time and use global default
# - If a block type is not listed here, it uses:
#   1. Global setting from config.yml (if defined)
#   2. Default time from config.yml (regeneration-time: 30)
#
# After editing, reload with: /blockrevive reload
# ============================================================

# ============================================================
# CENTRALIZED HOLOGRAM LOCATION (OPTIONAL)
# ============================================================
# Set a location to display a centralized hologram for this region
# that shows all regenerating blocks in a paginated list.
#
# To set this location, use the command in-game:
# /blockrevive sethologram <regionName>
#
# The hologram will appear at your current location.
# Once set, the location will be saved below automatically.
#
# Format (automatically saved when you use the command):
# hologram-location:
#   world: world_uuid_here
#   x: 100.5
#   y: 64.0
#   z: 200.5

# ============================================================
# HOLOGRAM CUSTOMIZATION (OPTIONAL)
# ============================================================
# Customize the appearance of the region hologram display.
# These settings control colors, title, and pagination.
#
# After editing, reload with: /blockrevive reload
# ============================================================
hologramConfig:
  # === CENTRALIZED REGION HOLOGRAM (Shows list of all regenerating blocks) ===

  # Custom title displayed at the top of the hologram
  title: "Regeneration Zone"

  # Color for the main title text
  # Valid colors: AQUA, BLACK, BLUE, DARK_AQUA, DARK_BLUE, DARK_GRAY,
  #               DARK_GREEN, DARK_PURPLE, DARK_RED, GOLD, GRAY, GREEN,
  #               LIGHT_PURPLE, RED, WHITE, YELLOW
  titleColor: "GOLD"

  # Color for the subtitle (region name)
  subtitleColor: "WHITE"

  # Color for block coordinate text (X:100 Y:64 Z:200)
  textColor: "WHITE"

  # Color for the time remaining countdown
  timeColor: "GREEN"

  # Color for borders and decorative elements
  borderColor: "AQUA"

  # Number of blocks to show per page (default: 5)
  # If you have more blocks than this, pagination will be enabled
  # Right-click the hologram to cycle through pages
  itemsPerPage: 5

  # === ADVANCED FORMATTING OPTIONS ===

  # Show borders around the hologram
  showBorders: true

  # Width of the hologram borders (number of characters)
  # Smaller values = narrower hologram, larger values = wider hologram
  # Default: 19 (recommended range: 10-30)
  # Examples:
  #   10 = very compact
  #   15 = compact
  #   19 = default
  #   25 = wide
  #   30 = very wide
  borderWidth: 15

  # Border style characters (customize the look of borders)
  # Use any characters you want - Unicode symbols work too!
  # Examples: "═", "─", "━", "-", "=", "~", "▬", "■"
  borderStyle:
    topLeft: "╔"
    topRight: "╗"
    bottomLeft: "╚"
    bottomRight: "╝"
    horizontal: "═"
    vertical: "║"
    leftT: "╠"
    rightT: "╣"

  # Alternative border styles you can copy-paste:
  # Simple style:    topLeft: "+" topRight: "+" horizontal: "-" vertical: "|"
  # Double line:     topLeft: "╔" topRight: "╗" horizontal: "═" vertical: "║"
  # Thick line:      topLeft: "┏" topRight: "┓" horizontal: "━" vertical: "┃"
  # Rounded:         topLeft: "╭" topRight: "╮" horizontal: "─" vertical: "│"
  # Blocks:          topLeft: "■" topRight: "■" horizontal: "■" vertical: "■"

  # Text scale for the hologram (1.0 is normal, 0.5 is half, 2.0 is double)
  textScale: 1.0

  # Background transparency (0-255)
  # 0 = fully transparent (no background)
  # 255 = fully opaque (solid black background)
  backgroundAlpha: 100

  # Whether text can be seen through blocks
  seeThrough: false

  # Whether text has a shadow for better readability
  shadow: true

  # Spacing between lines (add extra newlines)
  # 0 = compact, 1 = normal spacing, 2+ = more spaced out
  lineSpacing: 0

  # Custom format for each line type (advanced users)
  # Use & for color codes. Placeholders:
  # {title} - the title text
  # {region} - the region name
  # {blockId} - block type (e.g., DIAMOND_ORE or nexo:custom_ore)
  # {x} {y} {z} - coordinates
  # {time} - formatted time remaining
  # {page} {totalPages} - pagination info

  format:
    # Format for the title line. (Placeholders: {title})
    titleLine: "  {title}"

    # Format for the subtitle (region name) line. (Placeholders: {region})
    subtitleLine: "  {region}"

    # Format for each block entry
    # Examples:
    #   "&f{blockId} &7({x}, {y}, {z}) &a{time}"
    #   "&b▸ &f{blockId} &8| &a{time}"
    #   "&e⏱ {blockId} &7- &f{time}"
    blockLine: "&f{blockId} &7- X:{x} Y:{y} Z:{z} &a{time}"

    # Format for pagination info at bottom
    # Set to empty string "" to hide pagination
    paginationLine: "&7Page {page}/{totalPages} &8(Right-click to cycle)"

    # Prefix before border (useful for centering or adding icons)
    # Examples: "  " (2 spaces), "&e▸ ", ""
    borderPrefix: ""

  # Compact mode: removes extra spacing and borders for minimal display
  compactMode: false

  # === INDIVIDUAL BLOCK HOLOGRAMS (Countdown above each regenerating block) ===
  # These settings override the global config.yml settings for THIS REGION ONLY

  individualHolograms:
    # Enable/disable individual block holograms in this region
    # Set to null or remove to use global setting from config.yml
    enabled: true

    # Show holograms only when player looks at the block
    # true = Hologram appears only when you look at the regenerating block
    # false = Hologram is always visible above regenerating blocks
    # Set to null or remove to use global setting from config.yml
    showOnLook: false

    # Maximum distance (in blocks) to show hologram when looking at block
    # Only used when showOnLook is true
    # Set to null or remove to use global setting from config.yml
    lookDistance: 10

    # Height offset above the block (in blocks)
    # Set to null or remove to use global setting from config.yml
    heightOffset: 1.5

    # Text format (supports & color codes)
    # Placeholders: {time} - formatted time (e.g., "30s", "1m 30s"), {seconds} - raw seconds
    # Set to null or remove to use global setting from config.yml
    # Examples:
    #   "&e⏱ Respawn in: &f{time}"
    #   "&6⏳ &e{time}"
    #   "&b✦ &f{time} &b✦"
    #   "&c{seconds}s remaining"
    format: "&e⏱ Respawn in: &f{time}"

    # Text scale (1.0 is normal size, 0.5 is half size, 2.0 is double size)
    # Set to null or remove to use global setting from config.yml
    textScale: 1.0

    # Background transparency (0-255)
    # 0 = fully transparent (no background)
    # 255 = fully opaque (solid black background)
    # Set to null or remove to use global setting from config.yml
    backgroundAlpha: 64

    # Whether the text can be seen through blocks
    # true = text is visible through walls
    # false = text is hidden behind blocks
    # Set to null or remove to use global setting from config.yml
    seeThrough: false

    # Whether the text has a shadow for better readability
    # Set to null or remove to use global setting from config.yml
    shadow: true

block-regeneration-times:
  # === DIAMOND ORES (Most Valuable) ===
  DIAMOND_ORE: 120                    # 2 minutes
  DEEPSLATE_DIAMOND_ORE: 120          # 2 minutes

  # === EMERALD ORES (Very Valuable) ===
  EMERALD_ORE: 180                    # 3 minutes
  DEEPSLATE_EMERALD_ORE: 180          # 3 minutes

  # === ANCIENT DEBRIS (Nether) ===
  ANCIENT_DEBRIS: 300                 # 5 minutes

  # === GOLD ORES (Valuable) ===
  GOLD_ORE: 60                        # 1 minute
  DEEPSLATE_GOLD_ORE: 60              # 1 minute
  NETHER_GOLD_ORE: 45                 # 45 seconds

  # === IRON ORES (Common Valuable) ===
  IRON_ORE: 45                        # 45 seconds
  DEEPSLATE_IRON_ORE: 45              # 45 seconds

  # === COPPER ORES ===
  COPPER_ORE: 30                      # 30 seconds
  DEEPSLATE_COPPER_ORE: 30            # 30 seconds

  # === COAL & COMMON ORES ===
  COAL_ORE: 20                        # 20 seconds
  DEEPSLATE_COAL_ORE: 20              # 20 seconds
  REDSTONE_ORE: 25                    # 25 seconds
  DEEPSLATE_REDSTONE_ORE: 25          # 25 seconds
  LAPIS_ORE: 25                       # 25 seconds
  DEEPSLATE_LAPIS_ORE: 25             # 25 seconds

  # === COMMON BLOCKS (Fast Regeneration) ===
  STONE: 10                           # 10 seconds
  COBBLESTONE: 10                     # 10 seconds
  DEEPSLATE: 10                       # 10 seconds
  ANDESITE: 10                        # 10 seconds
  DIORITE: 10                         # 10 seconds
  GRANITE: 10                         # 10 seconds

  # === NETHER BLOCKS ===
  NETHERRACK: 5                       # 5 seconds
  BLACKSTONE: 15                      # 15 seconds
  BASALT: 15                          # 15 seconds

  # === OTHER BLOCKS ===
  DIRT: 5                             # 5 seconds
  GRAVEL: 8                           # 8 seconds
  SAND: 8                             # 8 seconds

  # === CROPS & PLANTS (Automatically use AIR instead of BEDROCK if enabled in config.yml) ===
  # Crops preserve their exact growth stage when broken
  # Example: Fully-grown wheat (age 7) will regenerate as fully-grown wheat

  # Basic Food Crops
  WHEAT: 45                           # 45 seconds - Wheat stalks
  CARROTS: 45                         # 45 seconds - Carrot crops
  POTATOES: 45                        # 45 seconds - Potato crops
  BEETROOTS: 45                       # 45 seconds - Beetroot crops

  # Nether Crops
  NETHER_WART: 60                     # 60 seconds - Nether wart (grows on soul sand)

  # Bush Crops
  SWEET_BERRY_BUSH: 50                # 50 seconds - Sweet berry bushes (preserve age 0-3)

  # Tree-Attached Crops
  COCOA: 55                           # 55 seconds - Cocoa beans (grows on jungle logs)

  # Tall Growing Plants
  SUGAR_CANE: 40                      # 40 seconds - Sugar cane (each block regenerates separately)
  BAMBOO: 35                          # 35 seconds - Bamboo (each block regenerates separately)
  CACTUS: 40                          # 40 seconds - Cactus (each block regenerates separately)

  # Large Crops (Blocks)
  MELON: 50                           # 50 seconds - Melon blocks
  PUMPKIN: 50                         # 50 seconds - Pumpkin blocks

  # Crop Stems (Optional - usually connected to melons/pumpkins)
  MELON_STEM: 45                      # 45 seconds - Melon stems (preserve growth stage)
  PUMPKIN_STEM: 45                    # 45 seconds - Pumpkin stems (preserve growth stage)

  # New Minecraft Crops (1.20+)
  TORCHFLOWER_CROP: 40                # 40 seconds - Torchflower crops
  PITCHER_CROP: 40                    # 40 seconds - Pitcher plant crops

  # Tip: For crop-heavy regions (like food farms), enable crop-handling in config.yml
  # This makes crops use AIR instead of BEDROCK during regeneration (looks more natural!)

  # === CUSTOM/NEXO BLOCKS (if using Nexo plugin) ===
  # CUSTOM_BLOCK_ID: 60               # Example Nexo block


# ============================================================
# AVAILABLE BLOCKS INFO (Auto-generated, for reference only)
# ============================================================
# This section is automatically generated to show you which
# blocks are present in your region and their counts.
# You can use this to decide which blocks to configure above.
# ============================================================

'# Available blocks in this region (block type: count)': null
'# blocks-info': 'This will be auto-filled when region is created'


# ============================================================
# PRIORITY SYSTEM
# ============================================================
# When a block is broken, the plugin checks regeneration time in this order:
#
# 1. REGION-SPECIFIC TIME (this file)
#    - If the block type is listed above with a positive value, use it
#
# 2. GLOBAL BLOCK-SPECIFIC TIME (config.yml)
#    - If not found above, check config.yml's block-regeneration-times
#
# 3. DEFAULT TIME (config.yml)
#    - If not found in either place, use regeneration-time from config.yml
#
# Example:
#   - DIAMOND_ORE in this file: 120s  -> Uses 120s
#   - GOLD_ORE not in this file       -> Checks config.yml
#   - DIRT not anywhere               -> Uses default (30s)
#
# ============================================================

**updated 10/10/2025**