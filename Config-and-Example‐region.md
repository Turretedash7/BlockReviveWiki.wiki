## Main Configuration

> **New in v1.0.8 — your settings survive updates.** Dropping in a new jar used to leave
> `config.yml` untouched, so any setting added by that version existed only internally:
> you could not see it or change it, and none of the new explanatory comments appeared.
>
> BlockRevive now merges the two on startup. New keys and comments arrive, **your existing
> values are kept**, settings that no longer exist are removed and logged, and your
> previous file is saved alongside as `config.yml.v<n>.bak`. A `config-version` key records
> what has been applied so it only runs once. Nothing needs doing by hand.

```yaml
# BlockRevive Plugin Configuration

# Tracks which version of this file you have so the plugin can add new settings
# when you update the jar. Your own values are always kept and the previous file
# is saved alongside as config.yml.v<n>.bak. Do not edit this by hand.
config-version: 1

# ============================================================
# LANGUAGE SETTINGS
# ============================================================
# Choose the language for plugin messages
# Available languages: en (English), es (Spanish), fr (French), de (German)
# Language files are located in plugins/BlockRevive/lang/
# To create a custom language, copy lang_en.yml and translate it
language: en

# ============================================================
# DATABASE SETTINGS
# ============================================================
# Database support for improved performance and scalability
# When enabled, all data will be stored in MySQL instead of YAML files
# This is recommended for servers with many regions or high player counts
database:
  # Enable database storage (requires restart to take effect)
  enabled: false

  # MySQL settings
  mysql:
    host: localhost
    port: 3306
    database: blockrevive
    username: root
    password: ''

# Time in seconds before a block regenerates back to its original state
# This is the default time used if no specific time is set for a block type
regeneration-time: 30

# Auto-save interval (in minutes)
# Automatically save regenerating block data every X minutes to prevent data loss on server crashes
# When the server restarts, blocks that were regenerating will be restored to their bedrock state
# and continue regenerating from where they left off
# Set to 0 to disable auto-save (not recommended)
auto-save-interval: 5

# Global per-block regeneration times (in seconds)
# These override the default regeneration-time for specific block types GLOBALLY
# Each region can have its own block times - see /plugins/BlockRevive/regions/<regionName>.yml
# Region-specific times take priority over these global settings
# Format: MATERIAL_NAME: time_in_seconds
block-regeneration-times:
  DIAMOND_ORE: 60
  DEEPSLATE_DIAMOND_ORE: 60
  EMERALD_ORE: 90
  DEEPSLATE_EMERALD_ORE: 90
  ANCIENT_DEBRIS: 120
  GOLD_ORE: 45
  DEEPSLATE_GOLD_ORE: 45
  IRON_ORE: 30
  DEEPSLATE_IRON_ORE: 30
  # Crop regeneration times (how long until they regrow)
  WHEAT: 45
  CARROTS: 45
  POTATOES: 45
  BEETROOTS: 45
  NETHER_WART: 60
  SWEET_BERRY_BUSH: 50
  COCOA: 55
  SUGAR_CANE: 40
  BAMBOO: 35
  CACTUS: 40
  MELON: 50
  PUMPKIN: 50
  # Add more blocks as needed
  # STONE: 10
  # COAL_ORE: 20


# ============================================================
# CROP HANDLING SETTINGS
# ============================================================
# Special handling for crops and plants that grow over time
crop-handling:
  # Enable special crop handling (recommended for food farms)
  enabled: true

  # PROGRESSIVE GROWTH SYSTEM ✨
  # When enabled, crops will visually grow through their stages during regeneration
  # Example: Wheat starts at age 0 (seeds) and grows to age 7 (fully grown) over the timer
  progressive-growth: true

  # List of materials considered "crops" for special handling
  # These blocks will use the crop-specific settings above
  crop-materials:
    - WHEAT
    - CARROTS
    - POTATOES
    - BEETROOTS
    - NETHER_WART
    - SWEET_BERRY_BUSH
    - COCOA
    - SUGAR_CANE
    - BAMBOO
    - CACTUS
    - MELON
    - PUMPKIN
    - MELON_STEM
    - PUMPKIN_STEM
    - TORCHFLOWER_CROP
    - PITCHER_CROP
    # Add custom crops here as needed

# Whether to show particles when a block is regenerating
show-particles: true

# Particle effect settings
particle-effects:
  # Show particles when a block breaks (before turning to bedrock)
  break-enabled: true
  break-particle: BLOCK  # Particle type when block breaks (auto-matches block type)
  break-amount: 20              # Number of particles to spawn

  # Show particles when a block regenerates (returns to original state)
  regenerate-enabled: true
  regenerate-particle: HAPPY_VILLAGER  # Particle type when block regenerates
  regenerate-amount: 15                 # Number of particles to spawn

  # Show particles while block is regenerating (bedrock state)
  bedrock-enabled: true
  bedrock-particle: SMOKE          # Particle type shown on bedrock
  bedrock-amount: 3                    # Particles per tick
  bedrock-interval: 20                 # Ticks between particle spawns (20 = 1 second)

  # Available particle types (Minecraft 1.21+):
  # HAPPY_VILLAGER - Green sparkles (recommended for regeneration)
  # HEART - Red hearts
  # FLAME - Fire particles
  # SMOKE - Gray smoke
  # ENCHANT - Enchanting symbols
  # WITCH - Purple particles
  # BLOCK - Block breaking particles (auto-matches block type)
  # DUST - Colored dust particles
  # PORTAL - Purple portal particles
  # END_ROD - White beam particles
  # TOTEM_OF_UNDYING - Golden particles
  # CLOUD - White cloud particles
  # FIREWORK - Colorful explosion particles

# Whether to play a sound when a block regenerates
play-sound: true

# Whether blocks drop items when mined in regeneration regions
drop-items: true

# Whether to drop experience when mining blocks in regeneration regions
drop-experience: true

# Whether OP players should bypass regeneration
# false = OPs experience regeneration (blocks turn to bedrock and regenerate)
# true = OPs can break blocks normally without regeneration
# Note: Players with the 'blockrevive.bypass' permission will always bypass regardless of this setting
ops-bypass-regeneration: false

# Prevent players from placing blocks in regeneration regions
prevent-block-placement: true

# Region Visualization Settings
# How long (in seconds) the region outline particles should last
visualization-duration: 10

# Hologram Settings
# Display a hologram above regenerating blocks showing countdown timer
hologram:
  # Enable/disable individual block holograms (countdown above each regenerating block)
  # If disabled, regeneration info will only show in the centralized region hologram
  # This reduces visual clutter and improves performance
  enabled: true

  # Show holograms only when player looks at the block (reduces visual clutter)
  # true = Hologram appears only when you look at the regenerating block
  # false = Hologram is always visible above regenerating blocks
  show-on-look: false

  # Maximum distance (in blocks) to show hologram when looking at block
  # Only used when show-on-look is true
  look-distance: 10

  # Height offset above the block (in blocks)
  height-offset: 1.5

  # Text format (supports & color codes)
  # Placeholders: {time} - formatted time (e.g., "30s", "1m 30s"), {seconds} - raw seconds
  format: "&e⏱ Respawn in: &f{time}"

  # Text scale (1.0 is normal size)
  text-scale: 1.0

  # Background transparency (0-255, where 0 is fully transparent and 255 is fully opaque)
  background-alpha: 64

  # Whether the text can be seen through blocks
  see-through: false

  # Whether the text has a shadow
  shadow: true


# ============================================================
# MINING REWARDS
# ============================================================
rewards:
  # Master switch for the mining rewards module.
  # When false: the rewards GUI will not open, /blockrevive rewards is refused,
  # mining progress is not tracked and no unlock notifications are sent.
  # Nothing in rewards.yml is read while this is off.
  enabled: true

# Enable debug logging (shows detailed information in console)
# Set to false to disable all debug messages for cleaner logs
debug: false
```


## Example-Region

```yaml
# BlockRevive Region Configuration File
# Region: example-region
# This file was automatically generated by BlockRevive

# Region name
name: example-region

# World the region is in
world: world

# Region boundaries
pos1:
  x: 100
  y: 64
  z: 100
pos2:
  x: 200
  y: 100
  z: 200

# Whether the region is currently paused (no regeneration)
paused: false

# Region-specific block regeneration times (in seconds)
# These override global config.yml times for this specific region
# Format: BLOCK_TYPE: time_in_seconds
# For Nexo blocks, use the Nexo block ID (e.g., tin_ore, ruby_ore)
# For vanilla blocks, use the Material name (e.g., DIAMOND_ORE, STONE)
block-regeneration-times:
  # Vanilla ore examples
  DIAMOND_ORE: 180
  DEEPSLATE_DIAMOND_ORE: 180
  EMERALD_ORE: 240
  DEEPSLATE_EMERALD_ORE: 240
  GOLD_ORE: 90
  IRON_ORE: 60
  COAL_ORE: 30
  STONE: 15
  
  # Nexo custom block examples (if you have Nexo installed)
  # tin_ore: 45
  # copper_ore: 60
  # ruby_ore: 120
  # sapphire_ore: 150
  
  # Crop examples for farming regions
  WHEAT: 45
  CARROTS: 45
  POTATOES: 45
  BEETROOTS: 45
  NETHER_WART: 60
  SWEET_BERRY_BUSH: 50
  SUGAR_CANE: 40
  BAMBOO: 35
  MELON: 50
  PUMPKIN: 50

# Whether this region requires a specific permission to mine
# false = Anyone with WorldGuard build permission can mine (default)
# true = Players need 'blockrevive.region.example-region' permission to mine (overrides WorldGuard)
requiresPermission: false

# Centralized hologram configuration for this region
hologramConfig:
  # Whether to show a centralized hologram displaying all regenerating blocks
  enabled: true
  
  # Hologram location (set with /blockrevive sethologram <region>)
  location:
    world: world
    x: 150.5
    y: 75.0
    z: 150.5
  
  # Individual hologram settings (per regenerating block)
  individualHolograms:
    # Enable/disable individual block holograms (countdown above each block)
    enabled: true
    
    # Show only when looking at the block
    showOnLook: false
    
    # Max distance to show hologram when looking
    lookDistance: 10
  
  # Hologram appearance customization
  title: "Mining Zone"
  titleColor: "GOLD"
  subtitleColor: "GRAY"
  textColor: "WHITE"
  timeColor: "GREEN"
  borderColor: "AQUA"
  
  # Number of blocks to show per hologram page
  itemsPerPage: 5
  
  # Auto-cycle pages (in seconds, 0 to disable)
  autoPageSwitch: 5

# Total number of blocks cached in this region
totalBlocks: 0

# Number of Nexo custom blocks in this region
nexo-block-count: 0

# Block information (automatically updated, for reference only)
# Format: BLOCK_TYPE: X blocks (Ys set) [NEXO if applicable]
# blocks-info: 

# Notes:
# - This file is automatically created when you create a region
# - Block counts are updated when you use /blockrevive rescan <region>
# - Hologram location is set with /blockrevive sethologram <region>
# - Use /blockrevive settime <region> <block> <seconds> to change regeneration times
# - Region-specific times always override global config.yml times
# - Nexo blocks are marked with [NEXO] in the blocks-info comment
```
