## Main Configuration

```yaml
# BlockRevive Plugin Configuration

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
```

## Crop Handling Settings

```yaml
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
```

## Visual & Audio Settings

```yaml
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
```

## Gameplay Settings

```yaml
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
```

## Hologram Settings

```yaml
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
```

## Messages & Debug

```yaml
# Messages
messages:
  region-created: "&aRegion created successfully! Config file created at regions/{region}.yml"
  region-removed: "&aRegion removed successfully!"
  region-not-found: "&cRegion not found!"
  no-permission: "&cYou don't have permission to do that!"
  position-set: "&aPosition {position} set at {location}"
  block-regenerating: "&7This block will regenerate in {time} seconds..."
  cannot-place: "&cYou cannot place blocks in regeneration region '{region}'!"
  cannot-break-regenerating: "&cYou cannot break this crop while it's regenerating!"

# Enable debug logging (shows detailed information in console)
# Set to false to disable all debug messages for cleaner logs
debug: false
```
