# API Documentation

BlockRevive provides a comprehensive API for developers to integrate with the plugin. Access region data, manage regeneration, track player statistics, and interact with the rewards system.

---

## Table of Contents
- [Getting Started](#getting-started)
- [Maven/Gradle Setup](#mavengradle-setup)
- [API Instance](#api-instance)
- [Region Management](#region-management)
- [Block Regeneration](#block-regeneration)
- [Randomized Block Regeneration](#randomized-block-regeneration)
- [Region Groups](#region-groups)
- [Player Statistics](#player-statistics)
- [Rewards System](#rewards-system)
- [Events](#events)
- [Utilities](#utilities)
- [Examples](#examples)

---

## Getting Started

### Maven Setup

Add the JitPack repository and BlockRevive dependency to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Turretedash7</groupId>
        <artifactId>BlockRevive</artifactId>
        <version>1.0.8</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle Setup

Add the JitPack repository and BlockRevive dependency to your `build.gradle`:

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.Turretedash7:BlockRevive:1.0.8'
}
```

### Plugin Dependency

Add BlockRevive as a dependency in your `plugin.yml`:

```yaml
depend: [BlockRevive]
# or
softdepend: [BlockRevive]
```

---

## API Instance

### Get the API Instance

```java
import com.blockrevive.api.BlockReviveAPI;

// Get the API instance
BlockReviveAPI api = BlockReviveAPI.getInstance();

if (api != null) {
    // API is available
} else {
    // BlockRevive is not loaded or disabled
}
```

### Check API Version

```java
String version = api.getAPIVersion();
// Returns: "1.3.0"
```

---

## Region Management

### Get a Region by Name

```java
import com.blockrevive.model.RegenerationRegion;
import java.util.Optional;

Optional<RegenerationRegion> region = api.getRegion("iron_mine");
if (region.isPresent()) {
    RegenerationRegion ironMine = region.get();
    // Work with the region
}
```

### Get Region at Location

```java
import org.bukkit.Location;

Location location = player.getLocation();
Optional<RegenerationRegion> region = api.getRegionAt(location);

if (region.isPresent()) {
    player.sendMessage("You are in region: " + region.get().getName());
}
```

### Check if Location is in a Region

```java
boolean inRegion = api.isInRegion(block.getLocation());
if (inRegion) {
    // Block is in a regeneration region
}
```

### Get All Regions

```java
import java.util.Collection;

Collection<RegenerationRegion> regions = api.getAllRegions();
for (RegenerationRegion region : regions) {
    String name = region.getName();
    // Process each region
}
```

### Create a Region

```java
Location pos1 = new Location(world, 100, 64, 100);
Location pos2 = new Location(world, 150, 100, 150);

boolean success = api.createRegion("custom_mine", pos1, pos2);
if (success) {
    // Region created successfully
}
```

### Remove a Region

```java
boolean removed = api.removeRegion("old_mine");
if (removed) {
    // Region removed successfully
}
```

---

## Block Regeneration

### Schedule Block Regeneration

```java
import org.bukkit.block.Block;
import org.bukkit.block.data.BlockData;

Block block = location.getBlock();
BlockData originalData = block.getBlockData().clone();

api.scheduleBlockRegeneration(block, originalData);
```

### Cancel Block Regeneration

```java
api.cancelBlockRegeneration(block.getLocation());
```

### Check if Block is Regenerating

```java
boolean regenerating = api.isBlockRegenerating(block.getLocation());
if (regenerating) {
    // Block is currently scheduled to regenerate
}
```

### Get Regeneration Time Remaining

```java
long timeRemaining = api.getRegenerationTimeRemaining(block.getLocation());
if (timeRemaining > 0) {
    long seconds = timeRemaining / 1000;
    player.sendMessage("Block regenerates in " + seconds + " seconds");
} else {
    // Block is not regenerating
}
```

### Force Regenerate Block

```java
boolean regenerated = api.forceRegenerate(block.getLocation());
if (regenerated) {
    // Block was regenerated immediately
}
```

---

## Randomized Block Regeneration

Randomized block regeneration allows blocks in a region to regenerate as **different materials from a weighted pool**, rather than always regenerating as their original type. This prevents camping of high-value blocks and creates a dynamic mining experience.

### Check if Randomized Regeneration is Enabled

```java
boolean isEnabled = api.isRandomizedRegenerationEnabled("mining_area");
if (isEnabled) {
    System.out.println("Mining area uses randomized regeneration!");
}
```

### Enable/Disable Randomized Regeneration

```java
// Enable randomized regeneration for a region
boolean success = api.setRandomizedRegeneration("mining_area", true);
if (success) {
    System.out.println("Randomized regeneration enabled!");
}

// Disable it
api.setRandomizedRegeneration("mining_area", false);
```

### Add Blocks to Random Pool

```java
import org.bukkit.Material;

// Add common blocks with high weights
api.addRandomBlock("mining_area", Material.STONE, 60.0);
api.addRandomBlock("mining_area", Material.COBBLESTONE, 20.0);

// Add rare ores with low weights
api.addRandomBlock("mining_area", Material.DIAMOND_ORE, 2.0);
api.addRandomBlock("mining_area", Material.EMERALD_ORE, 1.0);
```

### Get Random Block Pool

```java
import com.blockrevive.model.WeightedBlockPool;

Optional<WeightedBlockPool> pool = api.getRandomBlockPool("mining_area");
pool.ifPresent(p -> {
    System.out.println("Pool has " + p.size() + " block types");
    System.out.println("Total weight: " + p.getTotalWeight());
    
    // Get probability for a specific material
    double diamondChance = p.getPercentage(Material.DIAMOND_ORE);
    System.out.println("Diamond chance: " + diamondChance + "%");
});
```

### Get Random Block from Pool

```java
Optional<Material> randomBlock = api.getRandomBlockFromPool("mining_area");
randomBlock.ifPresent(material -> {
    System.out.println("Selected random material: " + material.name());
});
```

### Example: Dynamic Mining Region

```java
public void setupDynamicMine(String regionName) {
    BlockReviveAPI api = BlockReviveAPI.getInstance();
    
    // Enable randomized regeneration
    api.setRandomizedRegeneration(regionName, true);
    
    // Create a balanced mining pool
    api.addRandomBlock(regionName, Material.STONE, 50.0);       // 50% chance
    api.addRandomBlock(regionName, Material.COAL_ORE, 20.0);    // 20% chance
    api.addRandomBlock(regionName, Material.IRON_ORE, 15.0);    // 15% chance
    api.addRandomBlock(regionName, Material.COPPER_ORE, 8.0);   // 8% chance
    api.addRandomBlock(regionName, Material.GOLD_ORE, 5.0);     // 5% chance
    api.addRandomBlock(regionName, Material.DIAMOND_ORE, 2.0);  // 2% chance
    
    System.out.println("Dynamic mining region '" + regionName + "' configured!");
}
```

### Example: VIP Mining Region with Better Odds

```java
public void setupVIPMine(String regionName) {
    BlockReviveAPI api = BlockReviveAPI.getInstance();
    api.setRandomizedRegeneration(regionName, true);
    
    // VIP mine has better odds for rare ores
    api.addRandomBlock(regionName, Material.STONE, 40.0);        // 40% chance
    api.addRandomBlock(regionName, Material.IRON_ORE, 25.0);     // 25% chance
    api.addRandomBlock(regionName, Material.GOLD_ORE, 20.0);     // 20% chance
    api.addRandomBlock(regionName, Material.DIAMOND_ORE, 12.0);  // 12% chance
    api.addRandomBlock(regionName, Material.EMERALD_ORE, 3.0);   // 3% chance
    
    System.out.println("VIP mining region with enhanced odds created!");
}
```

### Example: Event Mine with Time-Limited Bonuses

```java
public void startMiningEvent(String regionName) {
    BlockReviveAPI api = BlockReviveAPI.getInstance();
    
    // Temporarily boost rare ore chances for event
    api.setRandomizedRegeneration(regionName, true);
    api.addRandomBlock(regionName, Material.STONE, 30.0);
    api.addRandomBlock(regionName, Material.DIAMOND_ORE, 35.0);  // Super high!
    api.addRandomBlock(regionName, Material.EMERALD_ORE, 35.0);  // Super high!
    
    Bukkit.broadcastMessage("§6§lMINING EVENT STARTED! Diamond & Emerald chance boosted!");
    
    // Schedule event end after 1 hour (72000 ticks)
    Bukkit.getScheduler().runTaskLater(plugin, () -> {
        endMiningEvent(regionName);
    }, 72000L);
}

public void endMiningEvent(String regionName) {
    // Restore normal configuration
    // Load saved configuration and reapply...
    
    Bukkit.broadcastMessage("§cMining event ended! Odds returned to normal.");
}
```

---

## Region Groups

### Get a Group by Name

```java
import com.blockrevive.model.RegionGroup;

Optional<RegionGroup> group = api.getGroup("premium_mines");
if (group.isPresent()) {
    RegionGroup premiumGroup = group.get();
    // Work with the group
}
```

### Get All Groups

```java
Collection<RegionGroup> groups = api.getAllGroups();
```

### Create a Group

```java
boolean created = api.createGroup("vip_group");
```

### Delete a Group

```java
boolean deleted = api.deleteGroup("old_group");
```

---

## Player Statistics

Player statistics require **PlaceholderAPI** to be installed.

### Check if Statistics are Available

```java
boolean available = api.isPlaceholderAPIEnabled();
if (available) {
    // Can use statistics methods
}
```

### Get Player Blocks Mined

```java
import java.util.UUID;

UUID playerUuid = player.getUniqueId();
int blocksMined = api.getPlayerBlocksMined(playerUuid);
player.sendMessage("You have mined " + blocksMined + " blocks!");
```

### Increment Player Blocks Mined

```java
// Manually add blocks to player's statistics
api.incrementPlayerBlocksMined(player.getUniqueId());
```

### Get Total Blocks Mined (All Players)

```java
int totalBlocks = api.getTotalBlocksMined();
```

### Reset Player Statistics

```java
// Reset a specific player's stats
api.resetPlayerStats(player.getUniqueId());

// Reset all players' stats
api.resetAllStats();
```

### Save Player Statistics

```java
// Force save statistics (auto-saves periodically)
api.savePlayerStats();
```

---

## Rewards System

The rewards system allows you to track player progress and manage mining rewards.

### Check if Rewards System is Available

```java
boolean rewardsEnabled = api.isRewardSystemEnabled();
if (rewardsEnabled) {
    // Can use rewards methods
}
```

### Get Player's Current Tier

```java
UUID playerUuid = player.getUniqueId();
String rewardId = "stone_miner";

int currentTier = api.getPlayerCurrentTier(playerUuid, rewardId);
// Returns: 1, 2, 3, etc.
```

### Get Player's Reward Progress

```java
// Get blocks mined for a specific reward
int progress = api.getPlayerRewardProgress(playerUuid, "stone_miner");
player.sendMessage("Progress: " + progress + " blocks mined");
```

### Check if Player Claimed a Tier

```java
String rewardId = "stone_miner";
int tier = 1;

boolean claimed = api.hasPlayerClaimedTier(playerUuid, rewardId, tier);
if (claimed) {
    // Player has already claimed this tier
}
```

### Check if Player Can Claim a Tier

```java
boolean canClaim = api.canPlayerClaimTier(playerUuid, "stone_miner", 1);
if (canClaim) {
    // Player has met requirements and can claim
}
```

### Add Reward Progress

```java
// Manually add blocks to a specific reward
String rewardId = "stone_miner";
int amount = 10;

api.addRewardProgress(playerUuid, rewardId, amount);
```

### Reset Player Rewards

```java
// Reset a specific reward
api.resetPlayerReward(playerUuid, "stone_miner");

// Reset all rewards for a player
api.resetPlayerRewards(playerUuid);
```

### Check if Reward Exists

```java
boolean exists = api.rewardExists("stone_miner");
if (exists) {
    // Reward is configured
}
```

### Get All Reward IDs

```java
import java.util.Set;

Set<String> rewardIds = api.getAllRewardIds();
for (String rewardId : rewardIds) {
    // Process each reward
}
```

---

## Events

BlockRevive fires custom events that you can listen to in your plugin.

### BlockRegenerationEvent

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
        
        // Cancel regeneration if needed
        if (someCondition) {
            event.setCancelled(true);
        }
    }
}
```

**Event Properties:**
- `getBlock()` - The block being regenerated
- `getOriginalBlockData()` - The block data being restored
- `getRegion()` - The region the block is in
- `isCancelled()` / `setCancelled(boolean)` - Cancel the regeneration

---

### RegionBlockBreakEvent

Called when a player breaks a block in a regeneration region (before regeneration is scheduled).

```java
import com.blockrevive.api.events.RegionBlockBreakEvent;

@EventHandler
public void onRegionBlockBreak(RegionBlockBreakEvent event) {
    Player player = event.getPlayer();
    Block block = event.getBlock();
    RegenerationRegion region = event.getRegion();
    
    // Cancel the break event
    if (someCondition) {
        event.setCancelled(true);
    }
}
```

**Event Properties:**
- `getPlayer()` - The player who broke the block
- `getBlock()` - The block that was broken
- `getRegion()` - The region the block is in
- `isCancelled()` / `setCancelled(boolean)` - Cancel the break

---

### RegionCreateEvent

Called when a new regeneration region is created.

```java
import com.blockrevive.api.events.RegionCreateEvent;

@EventHandler
public void onRegionCreate(RegionCreateEvent event) {
    RegenerationRegion region = event.getRegion();
    Player creator = event.getCreator(); // May be null if created via API
    
    if (creator != null) {
        creator.sendMessage("Created region: " + region.getName());
    }
    
    // Cancel region creation
    if (someCondition) {
        event.setCancelled(true);
    }
}
```

**Event Properties:**
- `getRegion()` - The region being created
- `getCreator()` - The player creating the region (may be null)
- `isCancelled()` / `setCancelled(boolean)` - Cancel the creation

---

### RegionDeleteEvent

Called when a regeneration region is deleted.

```java
import com.blockrevive.api.events.RegionDeleteEvent;

@EventHandler
public void onRegionDelete(RegionDeleteEvent event) {
    RegenerationRegion region = event.getRegion();
    Player deleter = event.getDeleter(); // May be null if deleted via API
    
    // Cancel region deletion
    if (someCondition) {
        event.setCancelled(true);
    }
}
```

**Event Properties:**
- `getRegion()` - The region being deleted
- `getDeleter()` - The player deleting the region (may be null)
- `isCancelled()` / `setCancelled(boolean)` - Cancel the deletion

---

## Utilities

### Reload Configuration

```java
api.reload();
// Reloads config, regions, groups (but NOT rewards.yml)
```

### Check Integration Status

```java
// Check if FAWE/WorldEdit is available
boolean faweEnabled = api.isFaweEnabled();

// Check if Nexo is available
boolean nexoEnabled = api.isNexoEnabled();

// Check if PlaceholderAPI is available
boolean papiEnabled = api.isPlaceholderAPIEnabled();
```

### Database Information

```java
// Check if database is connected
boolean dbEnabled = api.isDatabaseEnabled();

// Get database type
String dbType = api.getDatabaseType();
// Returns: "MySQL" or "None"

// Check if database was enabled in config (even if connection failed)
boolean dbEnabledInConfig = api.isDatabaseEnabledInConfig();
```

---

## Examples

### Example 1: Custom Region Creation Tool

```java
import com.blockrevive.api.BlockReviveAPI;
import org.bukkit.Location;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;

public class CustomRegionCommand implements CommandExecutor {
    
    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!(sender instanceof Player)) return false;
        Player player = (Player) sender;
        
        BlockReviveAPI api = BlockReviveAPI.getInstance();
        if (api == null) {
            player.sendMessage("BlockRevive is not loaded!");
            return true;
        }
        
        if (args.length < 1) {
            player.sendMessage("Usage: /customregion <name>");
            return true;
        }
        
        String regionName = args[0];
        Location loc = player.getLocation();
        
        // Create a 50x50x50 region centered on player
        Location pos1 = loc.clone().add(-25, -25, -25);
        Location pos2 = loc.clone().add(25, 25, 25);
        
        boolean success = api.createRegion(regionName, pos1, pos2);
        if (success) {
            player.sendMessage("§aCreated region: " + regionName);
        } else {
            player.sendMessage("§cFailed to create region!");
        }
        
        return true;
    }
}
```

---

### Example 2: Custom Block Break Handler

```java
import com.blockrevive.api.BlockReviveAPI;
import com.blockrevive.api.events.RegionBlockBreakEvent;
import org.bukkit.block.Block;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class CustomBlockListener implements Listener {
    
    @EventHandler
    public void onRegionBlockBreak(RegionBlockBreakEvent event) {
        Player player = event.getPlayer();
        Block block = event.getBlock();
        
        BlockReviveAPI api = BlockReviveAPI.getInstance();
        if (api == null) return;
        
        // Give bonus rewards for VIP players
        if (player.hasPermission("myplugin.vip")) {
            // Add extra progress to rewards
            api.addRewardProgress(player.getUniqueId(), "stone_miner", 2);
            player.sendMessage("§6VIP Bonus: +1 extra block credit!");
        }
        
        // Track custom statistics
        int totalMined = api.getPlayerBlocksMined(player.getUniqueId());
        if (totalMined % 100 == 0) {
            player.sendMessage("§aMilestone: " + totalMined + " blocks mined!");
        }
    }
}
```

---

### Example 3: Reward Progress Checker

```java
import com.blockrevive.api.BlockReviveAPI;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;

import java.util.UUID;

public class RewardProgressCommand implements CommandExecutor {
    
    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!(sender instanceof Player)) return false;
        Player player = (Player) sender;
        
        BlockReviveAPI api = BlockReviveAPI.getInstance();
        if (api == null || !api.isRewardSystemEnabled()) {
            player.sendMessage("§cRewards system is not available!");
            return true;
        }
        
        UUID uuid = player.getUniqueId();
        
        player.sendMessage("§6§lYour Reward Progress:");
        player.sendMessage("");
        
        // Check each reward
        for (String rewardId : api.getAllRewardIds()) {
            int currentTier = api.getPlayerCurrentTier(uuid, rewardId);
            int progress = api.getPlayerRewardProgress(uuid, rewardId);
            boolean canClaim = api.canPlayerClaimTier(uuid, rewardId, currentTier);
            
            String status = canClaim ? "§a✔ Ready to claim!" : "§7In progress";
            
            player.sendMessage("§e" + rewardId + " §7(Tier " + currentTier + ")");
            player.sendMessage("  §7Progress: §f" + progress + " blocks");
            player.sendMessage("  §7Status: " + status);
            player.sendMessage("");
        }
        
        return true;
    }
}
```

---

### Example 4: Custom Regeneration Control

```java
import com.blockrevive.api.BlockReviveAPI;
import com.blockrevive.api.events.BlockRegenerationEvent;
import org.bukkit.Material;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class CustomRegenerationListener implements Listener {
    
    @EventHandler
    public void onBlockRegenerate(BlockRegenerationEvent event) {
        BlockReviveAPI api = BlockReviveAPI.getInstance();
        if (api == null) return;
        
        // Don't regenerate diamond ore during night time
        if (event.getOriginalBlockData().getMaterial() == Material.DIAMOND_ORE) {
            long time = event.getBlock().getWorld().getTime();
            if (time >= 13000 && time <= 23000) { // Night time
                event.setCancelled(true);
                
                // Reschedule for later
                api.scheduleBlockRegeneration(event.getBlock(), event.getOriginalBlockData());
            }
        }
    }
}
```

---

### Example 5: Region Statistics Display

```java
import com.blockrevive.api.BlockReviveAPI;
import com.blockrevive.model.RegenerationRegion;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;

import java.util.Collection;

public class RegionStatsCommand implements CommandExecutor {
    
    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        BlockReviveAPI api = BlockReviveAPI.getInstance();
        if (api == null) {
            sender.sendMessage("§cBlockRevive is not loaded!");
            return true;
        }
        
        Collection<RegenerationRegion> regions = api.getAllRegions();
        
        sender.sendMessage("§6§lRegion Statistics:");
        sender.sendMessage("§7Total Regions: §f" + regions.size());
        sender.sendMessage("");
        
        for (RegenerationRegion region : regions) {
            String name = region.getName();
            String world = region.getWorld().getName();
            boolean paused = region.isPaused();
            
            sender.sendMessage("§e" + name + " §7(" + world + ")");
            sender.sendMessage("  §7Status: " + (paused ? "§cPaused" : "§aActive"));
            sender.sendMessage("");
        }
        
        return true;
    }
}
```

---

### Example 6: Reward Leaderboard

```java
import com.blockrevive.api.BlockReviveAPI;
import org.bukkit.Bukkit;
import org.bukkit.OfflinePlayer;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;

import java.util.*;

public class RewardLeaderboardCommand implements CommandExecutor {
    
    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        BlockReviveAPI api = BlockReviveAPI.getInstance();
        if (api == null || !api.isPlaceholderAPIEnabled()) {
            sender.sendMessage("§cStatistics are not available!");
            return true;
        }
        
        // Create leaderboard
        Map<UUID, Integer> playerStats = new HashMap<>();
        for (OfflinePlayer player : Bukkit.getOfflinePlayers()) {
            int blocks = api.getPlayerBlocksMined(player.getUniqueId());
            if (blocks > 0) {
                playerStats.put(player.getUniqueId(), blocks);
            }
        }
        
        // Sort by blocks mined
        List<Map.Entry<UUID, Integer>> sorted = new ArrayList<>(playerStats.entrySet());
        sorted.sort((a, b) -> b.getValue().compareTo(a.getValue()));
        
        // Display top 10
        sender.sendMessage("§6§lTop 10 Miners:");
        sender.sendMessage("");
        
        int rank = 1;
        for (Map.Entry<UUID, Integer> entry : sorted) {
            if (rank > 10) break;
            
            OfflinePlayer player = Bukkit.getOfflinePlayer(entry.getKey());
            int blocks = entry.getValue();
            
            sender.sendMessage("§e#" + rank + " §f" + player.getName() + " §7- §a" + blocks + " blocks");
            rank++;
        }
        
        return true;
    }
}
```

---

## Best Practices

### Performance Tips

1. **Cache API Instance**: Don't call `getInstance()` repeatedly
   ```java
   // Good
   private final BlockReviveAPI api = BlockReviveAPI.getInstance();
   
   // Bad
   BlockReviveAPI.getInstance().getRegion("test");
   BlockReviveAPI.getInstance().getRegion("test2");
   ```

2. **Check Availability**: Always check if API is available before using
   ```java
   if (api != null && api.isRewardSystemEnabled()) {
       // Safe to use rewards methods
   }
   ```

3. **Use Optional Properly**: Handle empty optionals gracefully
   ```java
   api.getRegion("name").ifPresent(region -> {
       // Work with region
   });
   ```

### Error Handling

Always handle potential null values and empty optionals:

```java
BlockReviveAPI api = BlockReviveAPI.getInstance();
if (api == null) {
    // BlockRevive not loaded
    return;
}

Optional<RegenerationRegion> region = api.getRegion("test");
if (!region.isPresent()) {
    // Region not found
    return;
}

// Safe to use
RegenerationRegion r = region.get();
```

### Thread Safety

Most API methods are thread-safe, but avoid calling from async tasks when possible:

```java
// Good - synchronous
api.createRegion("test", pos1, pos2);

// Avoid - asynchronous
Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
    // Don't create/modify regions from async tasks
});
```

---

## API Version History

| Version | Changes |
|---------|---------|
| 1.3.0 | The event API now actually fires. `BlockRegenerationEvent`, `RegionBlockBreakEvent`, `RegionCreateEvent` and `RegionDeleteEvent` were documented from the start but were never called, so any addon listening for them did nothing. All four now fire and all four honour cancellation. `cancelBlockRegeneration()` now restores the original block instead of leaving a permanent placeholder. `getInstance()` returns `null` when BlockRevive is absent instead of throwing, so the documented soft-dependency check works. `getAllRegions()` and `getAllGroups()` return unmodifiable copies rather than the plugin's live internal collections |
| 1.2.0 | Added Randomized Block Regeneration API methods |
| 1.1.0 | Added Rewards System API methods |
| 1.0.0 | Initial API release |

---

## License

BlockRevive API is provided under the same license as the main plugin. Check the [LICENSE](https://github.com/Turretedash7/BlockRevive/blob/main/LICENSE) file for details.

---

*Last updated for BlockRevive v1.0.8 (API v1.3.0)*
