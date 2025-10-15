# BlockRevive API Documentation

## Overview

BlockRevive provides a comprehensive API for other plugins to interact with its regeneration system. This includes managing regions, controlling block regeneration, and listening to custom events.

## Getting Started

### Adding BlockRevive as a Dependency

#### Maven
```xml
<dependency>
    <groupId>com.blockregen</groupId>
    <artifactId>BlockRevive</artifactId>
    <version>1.0.1-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

#### Gradle
```gradle
dependencies {
    compileOnly 'com.blockregen:BlockRevive:1.0.1-SNAPSHOT'
}
```

### Add to plugin.yml
```yaml
depend: [BlockRevive]
# or for soft dependency:
softdepend: [BlockRevive]
```

## Accessing the API

### Getting the API Instance

```java
import com.blockrevive.api.BlockReviveAPI;

// Method 1: Static getInstance (recommended)
BlockReviveAPI api = BlockReviveAPI.getInstance();
if (api != null) {
    // API is available
}

// Method 2: Through plugin instance
BlockRevivePlugin plugin = (BlockRevivePlugin) Bukkit.getPluginManager().getPlugin("BlockRevive");
if (plugin != null && plugin.isEnabled()) {
    BlockReviveAPI api = plugin.getAPI();
}
```

## API Features

### 1. Region Management

#### Get a Region by Name
```java
Optional<RegenerationRegion> region = api.getRegion("mining_area");
region.ifPresent(r -> {
    System.out.println("Region has " + r.getBlockCount() + " blocks");
});
```

#### Get All Regions
```java
Collection<RegenerationRegion> regions = api.getAllRegions();
for (RegenerationRegion region : regions) {
    System.out.println("Region: " + region.getName());
}
```

#### Get Region at Location
```java
Location location = player.getLocation();
Optional<RegenerationRegion> region = api.getRegionAt(location);
if (region.isPresent()) {
    player.sendMessage("You are in region: " + region.get().getName());
}
```

#### Create a New Region
```java
Location pos1 = new Location(world, 100, 64, 100);
Location pos2 = new Location(world, 150, 80, 150);

boolean success = api.createRegion("my_region", pos1, pos2);
if (success) {
    System.out.println("Region created successfully!");
}
```

#### Delete a Region
```java
boolean deleted = api.removeRegion("my_region");
if (deleted) {
    System.out.println("Region removed!");
}
```

#### Check if Location is in a Region
```java
if (api.isInRegion(block.getLocation())) {
    player.sendMessage("This block is in a regeneration region!");
}
```

### 2. Block Regeneration Control

#### Schedule Block Regeneration
```java
Block block = location.getBlock();
BlockData originalData = block.getBlockData();

// This will turn the block to bedrock and schedule regeneration
api.scheduleBlockRegeneration(block, originalData);
```

#### Cancel Block Regeneration
```java
api.cancelBlockRegeneration(location);
```

#### Check if Block is Regenerating
```java
if (api.isBlockRegenerating(location)) {
    player.sendMessage("This block is currently regenerating!");
}
```

#### Get Remaining Time
```java
long remainingMillis = api.getRegenerationTimeRemaining(location);
if (remainingMillis > 0) {
    long seconds = remainingMillis / 1000;
    player.sendMessage("Block will regenerate in " + seconds + " seconds");
}
```

#### Force Regenerate Immediately
```java
boolean regenerated = api.forceRegenerate(location);
if (regenerated) {
    player.sendMessage("Block regenerated immediately!");
}
```

### 3. Region Groups

#### Get a Group
```java
Optional<RegionGroup> group = api.getGroup("mining_zones");
group.ifPresent(g -> {
    System.out.println("Group has " + g.getRegionCount() + " regions");
});
```

#### Get All Groups
```java
Collection<RegionGroup> groups = api.getAllGroups();
```

#### Create a Group
```java
boolean created = api.createGroup("new_group");
```

#### Delete a Group
```java
boolean deleted = api.deleteGroup("old_group");
```

### 4. Region Information

#### Working with RegenerationRegion Objects
```java
RegenerationRegion region = api.getRegion("mining_area").orElse(null);
if (region != null) {
    // Get region info
    String name = region.getName();
    UUID worldUuid = region.getWorldUuid();
    int blockCount = region.getBlockCount();
    boolean paused = region.isPaused();
    
    // Check if location is in region
    boolean contains = region.contains(someLocation);
    
    // Get block type counts
    Map<String, Integer> blockCounts = region.getBlockTypeCounts();
    
    // Get Nexo blocks if any
    Set<String> nexoBlocks = region.getNexoBlockIds();
    int nexoBlockCount = region.getNexoBlockCount();
    
    // Pause/unpause region
    region.setPaused(true);  // Stop regeneration
    region.setPaused(false); // Resume regeneration
}
```

### 5. Utility Methods

#### Reload Configuration
```java
api.reload();
```

#### Check Feature Availability
```java
if (api.isFaweEnabled()) {
    System.out.println("WorldEdit/FAWE schematics are available!");
}

if (api.isNexoEnabled()) {
    System.out.println("Nexo custom blocks are supported!");
}
```

#### Get API Version
```java
String version = api.getAPIVersion();
System.out.println("BlockRevive API version: " + version);
```

### 6. PlaceholderAPI & Statistics

#### Check if PlaceholderAPI is Available
```java
if (api.isPlaceholderAPIEnabled()) {
    System.out.println("PlaceholderAPI integration is active!");
}
```

#### Get Player Mining Statistics
```java
import java.util.UUID;

UUID playerUuid = player.getUniqueId();

// Get blocks mined by a specific player
int blocksMined = api.getPlayerBlocksMined(playerUuid);
player.sendMessage("You've mined " + blocksMined + " blocks!");

// Get total blocks mined by all players
int totalMined = api.getTotalBlocksMined();
System.out.println("Total blocks mined on server: " + totalMined);
```

#### Increment Player Statistics
```java
// Manually increment a player's mining count
// (This is automatically done by BlockRevive, but you can use it for custom tracking)
api.incrementPlayerBlocksMined(playerUuid);
```

#### Reset Statistics
```java
// Reset stats for a specific player
api.resetPlayerStats(playerUuid);
player.sendMessage("Your mining statistics have been reset!");

// Reset all player statistics
api.resetAllStats();
System.out.println("All player statistics have been reset!");
```

#### Save Statistics
```java
// Force save player statistics to file
// (Statistics are auto-saved periodically, but you can force a save)
api.savePlayerStats();
```

#### Example: Rewards Based on Mining Count
```java
public void checkMiningRewards(Player player) {
    int blocksMined = api.getPlayerBlocksMined(player.getUniqueId());
    
    if (blocksMined >= 1000 && !player.hasPermission("mine.reward.1000")) {
        player.sendMessage("§6Congratulations! You've mined 1,000 blocks!");
        player.getInventory().addItem(new ItemStack(Material.DIAMOND, 10));
        // Give permission so they don't get reward again
        // (Use your permission plugin's API)
    }
    
    if (blocksMined >= 10000) {
        player.sendMessage("§6§lMining Master! 10,000 blocks mined!");
    }
}
```

#### Example: Leaderboard System
```java
import org.bukkit.Bukkit;
import java.util.*;
import java.util.stream.Collectors;

public class MiningLeaderboard {
    
    private final BlockReviveAPI api;
    
    public MiningLeaderboard(BlockReviveAPI api) {
        this.api = api;
    }
    
    public void displayLeaderboard(Player viewer) {
        // Collect all player stats
        Map<UUID, Integer> playerStats = new HashMap<>();
        
        for (Player onlinePlayer : Bukkit.getOnlinePlayers()) {
            UUID uuid = onlinePlayer.getUniqueId();
            int mined = api.getPlayerBlocksMined(uuid);
            if (mined > 0) {
                playerStats.put(uuid, mined);
            }
        }
        
        // Sort by blocks mined (descending)
        List<Map.Entry<UUID, Integer>> sortedStats = playerStats.entrySet().stream()
            .sorted(Map.Entry.<UUID, Integer>comparingByValue().reversed())
            .limit(10)
            .collect(Collectors.toList());
        
        // Display leaderboard
        viewer.sendMessage("§6§l=== TOP MINERS ===");
        int rank = 1;
        for (Map.Entry<UUID, Integer> entry : sortedStats) {
            Player player = Bukkit.getPlayer(entry.getKey());
            String name = player != null ? player.getName() : "Unknown";
            viewer.sendMessage("§e#" + rank + " §f" + name + " §7- §a" + entry.getValue() + " blocks");
            rank++;
        }
    }
}
```

## Custom Events

BlockRevive fires several custom events that you can listen to:

### 1. BlockRegenerationEvent
Called when a block is about to regenerate.

```java
import com.blockrevive.api.events.BlockRegenerationEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MyListener implements Listener {
    
    @EventHandler
    public void onBlockRegenerate(BlockRegenerationEvent event) {
        Block block = event.getBlock();
        BlockData originalData = event.getOriginalBlockData();
        RegenerationRegion region = event.getRegion();
        
        // Cancel the regeneration if needed
        if (someCondition) {
            event.setCancelled(true);
        }
        
        // Do something when block regenerates
        block.getWorld().strikeLightningEffect(block.getLocation());
    }
}
```

### 2. RegionBlockBreakEvent
Called when a player breaks a block in a regeneration region (before regeneration is scheduled).

```java
import com.blockrevive.api.events.RegionBlockBreakEvent;

@EventHandler
public void onRegionBlockBreak(RegionBlockBreakEvent event) {
    Player player = event.getPlayer();
    Block block = event.getBlock();
    RegenerationRegion region = event.getRegion();
    
    // Cancel the event to prevent regeneration
    if (!player.hasPermission("custom.permission")) {
        event.setCancelled(true);
        player.sendMessage("You don't have permission to mine here!");
    }
    
    // Give custom rewards
    player.getInventory().addItem(new ItemStack(Material.DIAMOND));
}
```

### 3. RegionCreateEvent
Called when a new region is created.

```java
import com.blockrevive.api.events.RegionCreateEvent;

@EventHandler
public void onRegionCreate(RegionCreateEvent event) {
    RegenerationRegion region = event.getRegion();
    Player creator = event.getCreator(); // May be null if created via API/console
    
    // Cancel region creation
    if (region.getBlockCount() > 10000) {
        event.setCancelled(true);
        if (creator != null) {
            creator.sendMessage("Region is too large!");
        }
    }
    
    // Log to database or do custom setup
    System.out.println("New region created: " + region.getName());
}
```

### 4. RegionDeleteEvent
Called when a region is deleted.

```java
import com.blockrevive.api.events.RegionDeleteEvent;

@EventHandler
public void onRegionDelete(RegionDeleteEvent event) {
    RegenerationRegion region = event.getRegion();
    Player deleter = event.getDeleter(); // May be null
    
    // Prevent deletion
    if (region.getName().equals("spawn_area")) {
        event.setCancelled(true);
        return;
    }
    
    // Cleanup custom data
    cleanupDatabase(region.getName());
}
```

## Complete Example Plugin

Here's a complete example showing various API usages:

```java
package com.example.blockreviveaddon;

import com.blockrevive.api.BlockReviveAPI;
import com.blockrevive.api.events.BlockRegenerationEvent;
import com.blockrevive.api.events.RegionBlockBreakEvent;
import com.blockrevive.model.RegenerationRegion;
import org.bukkit.Location;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

public class BlockReviveAddon extends JavaPlugin implements Listener {
    
    private BlockReviveAPI api;
    
    @Override
    public void onEnable() {
        // Get API instance
        api = BlockReviveAPI.getInstance();
        
        if (api == null) {
            getLogger().severe("BlockRevive API not found! Disabling...");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        
        // Register events
        getServer().getPluginManager().registerEvents(this, this);
        
        getLogger().info("Successfully hooked into BlockRevive API v" + api.getAPIVersion());
    }
    
    @EventHandler
    public void onRegionBlockBreak(RegionBlockBreakEvent event) {
        Player player = event.getPlayer();
        RegenerationRegion region = event.getRegion();
        
        // Give bonus rewards in specific regions
        if (region.getName().equalsIgnoreCase("bonus_mine")) {
            player.sendMessage("§6Bonus rewards activated!");
            // Add custom rewards logic here
        }
    }
    
    @EventHandler
    public void onBlockRegenerate(BlockRegenerationEvent event) {
        // Add special effects when blocks regenerate
        Location loc = event.getBlock().getLocation();
        loc.getWorld().createExplosion(loc, 0, false, false);
        
        // Cancel regeneration for specific block types
        if (event.getOriginalBlockData().getMaterial() == Material.DIAMOND_ORE) {
            event.setCancelled(true);
        }
    }
    
    // Command to check regeneration status
    public void checkRegenerationStatus(Player player, Location location) {
        if (api.isBlockRegenerating(location)) {
            long timeRemaining = api.getRegenerationTimeRemaining(location);
            long seconds = timeRemaining / 1000;
            player.sendMessage("§aBlock will regenerate in " + seconds + " seconds");
        } else {
            player.sendMessage("§cThis block is not regenerating");
        }
    }
    
    // Create a custom region programmatically
    public void createCustomRegion(Player player) {
        Location pos1 = player.getLocation().clone().add(-10, -5, -10);
        Location pos2 = player.getLocation().clone().add(10, 5, 10);
        
        boolean success = api.createRegion("custom_region_" + System.currentTimeMillis(), pos1, pos2);
        
        if (success) {
            player.sendMessage("§aRegion created successfully!");
        } else {
            player.sendMessage("§cFailed to create region!");
        }
    }
}
```

## Best Practices

1. **Always check if API is available**: The API instance may be null if BlockRevive is not loaded.

2. **Use Optional patterns**: Many methods return `Optional<>` to handle cases where entities don't exist.

3. **Listen to events**: Use BlockRevive's custom events instead of checking manually when possible.

4. **Respect cancellations**: If you cancel an event, be aware of the implications on the regeneration system.

5. **Handle null values**: Some event properties (like `creator` or `deleter`) may be null.

## Support & Issues

If you encounter any issues with the API:
- Check that you're using the correct version
- Ensure BlockRevive is loaded before your plugin
- Report issues on the GitHub repository

## API Version
Current API Version: **1.0.0**  
Compatible with BlockRevive: **1.0.1+**

