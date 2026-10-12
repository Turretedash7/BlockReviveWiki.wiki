# Welcome to BlockRevive Wiki

<div align="center">

**A powerful block regeneration plugin with mining rewards for Minecraft servers**

[![Version](https://img.shields.io/badge/version-1.0.8-blue.svg)](https://github.com/Turretedash7/BlockRevive/releases)
[![Minecraft](https://img.shields.io/badge/minecraft-1.21+-green.svg)](https://www.spigotmc.org/)

</div>

---

## 🌟 What is BlockRevive?

BlockRevive is an advanced regeneration plugin that makes blocks turn to bedrock when mined and automatically regenerate after a configurable time. Perfect for mining servers, survival servers, and prison servers where you want renewable resources!

### ✨ Key Features

- **⏱️ Automatic Block Regeneration** - Blocks turn to bedrock and regenerate over time
- **🎯 Region-Based System** - Create unlimited regeneration regions with custom settings
- **🎁 Mining Rewards** - Progressive reward system with multi-tier challenges
- **🎲 Randomized Regeneration** - Blocks can come back as random materials from a weighted pool
- **🔧 Per-Block Timers** - Configure different regeneration times for each block type
- **🌍 WorldGuard Integration** - Seamless compatibility with WorldGuard regions
- **📦 Nexo Support** - Full support for custom blocks from Nexo
- **🗄️ Database Storage** - MySQL support for large servers with persistent data
- **🎨 Customizable GUI** - Beautiful rewards GUI with custom textures support
- **🌐 Multi-Language** - Translations for English, German, Spanish, French
- **📊 PlaceholderAPI** - Track player statistics with placeholders
- **💎 Vault Integration** - Give money rewards through any economy plugin

---

## 📚 Documentation

### Getting Started
- **[Installation Guide](#installation)** - How to install and set up BlockRevive
- **[Quick Start Tutorial](#quick-start)** - Create your first regeneration region in 5 minutes
- **[Config and Example Region](https://github.com/Turretedash7/BlockReviveWiki/wiki/Config-and-Example‐region)** - Complete configuration guide

### Core Features
- **[Commands](https://github.com/Turretedash7/BlockReviveWiki/wiki/Commands)** - All available commands and usage
- **[Permissions](https://github.com/Turretedash7/BlockReviveWiki/wiki/Permissions)** - Permission nodes and setup
- **[Rewards System](https://github.com/Turretedash7/BlockReviveWiki/wiki/Rewards)** - Mining rewards and progression system
- **[Placeholders](https://github.com/Turretedash7/BlockReviveWiki/wiki/Placeholders)** - PlaceholderAPI integration

### Advanced Topics
- **[API Documentation](https://github.com/Turretedash7/BlockReviveWiki/wiki/API)** - Integrate BlockRevive with your plugins
- **[Database Setup](Database-Setup)** - MySQL configuration for large servers
- **[Nexo Integration](Nexo-Integration)** - Using custom blocks from Nexo

### Support
- **[FAQ](#faq)** - Frequently asked questions
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Report a Bug](https://github.com/Turretedash7/BlockRevive/issues)** - GitHub issue tracker

---

## 🚀 Installation

### Requirements

| Requirement | Version | Status |
|------------|---------|--------|
| **Minecraft (Paper)** | 1.21+ | Required |
| **Java** | 17+ | Required |
| **WorldEdit/FAWE** | Latest | Optional |
| **WorldGuard** | Latest | Optional |
| **Nexo** | Latest | Optional |
| **PlaceholderAPI** | Latest | Optional |
| **Vault** | Latest | Optional |

### Installation Steps

1. **Download** the latest BlockRevive JAR from [Releases](https://github.com/Turretedash7/BlockRevive/releases)
2. **Place** the JAR file in your server's `plugins/` folder
3. **Restart** your server (do not use `/reload`)
4. **Configure** settings in `plugins/BlockRevive/config.yml`
5. **Create** your first region with `/blockrevive wand`

**That's it!** BlockRevive is now running on your server.

---

## ⚡ Quick Start

Get your first regeneration region up and running in 5 minutes!

### Step 1: Get the Selection Tool

```
/blockrevive wand
```

You'll receive an enchanted Blaze Rod - the Region Selection Wand.

### Step 2: Select Your Area

- **Left-click** a block to set the first corner (Position 1)
- **Right-click** a block to set the second corner (Position 2)

### Step 3: Create the Region

```
/blockrevive create my_first_mine
```

**Done!** Your region is now active. Any blocks broken inside will regenerate automatically.

### Step 4: Configure Block Times (Optional)

```
/blockrevive settime my_first_mine IRON_ORE 30
/blockrevive settime my_first_mine DIAMOND_ORE 60
```

### Step 5: Set Up Rewards (Optional)

Edit `plugins/BlockRevive/rewards.yml` to create mining challenges, or use the default examples.

Players can view rewards with:
```
/blockrevive rewards
```

### 🎉 You're All Set!

Your players can now mine in the region, and blocks will automatically regenerate!

---

## 🛡️ What's New in v1.0.8

### Stability Release — Full Codebase Audit

No new features this time. v1.0.8 is the result of auditing the entire codebase, and it
fixes a security hole, several ways blocks could be left as permanent bedrock, silent
destruction of item rewards, and a bug that made ordinary chests unusable.

**If you run v1.0.7 or earlier, you should update.**

**Security**
- Any player could run `/blockrevive rewards reset` and `reload` — no permission was
  checked at all. Both now require `blockrevive.admin`.

**Blocks stuck as bedrock**
- `/blockrevive group disable` and `rescan` left blocks permanently as bedrock, and a
  rescan then saved that bedrock as the region's real content
- Crops froze mid-growth after a cancel
- A server crash lost every pending block — the save file was deleted right after reading
- One error could stop regeneration server-wide until a restart

**Chests no longer lock up**
- Ordinary chests randomly became unusable and opened the rewards menu. Any double chest
  holding arrows or barriers in the bottom row was mistaken for the rewards GUI.
- `blockrevive.rewards` is now actually enforced — denying it previously did nothing
- New `rewards.enabled` setting switches the whole rewards module off

**Rewards**
- Item rewards were silently deleted when inventory space ran low
- Reward data could be wiped by a crash during the autosave, letting everyone re-claim
  every tier
- **Nexo custom blocks now count toward rewards.** `blocks-mined-required` accepted Nexo
  ids in the docs, but matching only ever used the vanilla block underneath, so those
  tiers never progressed.

**Breaking and protection**
- Breaks cancelled by protection plugins still paid rewards and still bedrocked the block
- Installing WorldGuard blocked all non-OP mining, even with no WorldGuard regions
- Any block placed in a region after scanning became an infinite resource

**Other**
- Break particles never rendered at all
- `requiresPermission` in `regions/<name>.yml` was ignored
- Crops dropped nothing when broken in a region
- Hologram entities leaked into the world permanently
- `config.yml` now updates itself on new versions, keeping your settings and backing up
  the old file

See the [full changelog](https://github.com/Turretedash7/BlockRevive/releases/tag/v1.0.8)
for the complete list.

---

## 🎲 Randomized Block Regeneration (added in v1.0.7)

Blocks can regenerate as **a random material from a weighted pool** instead of always
coming back as what they were. Stops players camping a known diamond block, and makes a
mine feel different every cycle.

It is **per region** and **off by default**. Configure it in `regions/<region>.yml`:

```yaml
randomized-regeneration:
  enabled: true

  block-pool:
    - material: STONE
      weight: 50.0
    - material: COAL_ORE
      weight: 15.0
    - material: IRON_ORE
      weight: 10.0
    - material: DIAMOND_ORE
      weight: 1.5
    - material: EMERALD_ORE
      weight: 0.5
```

Weights are relative, not percentages — a weight of `50.0` against a total of `77.0` means
roughly 65% of the time. Decimals are allowed, so you can make something genuinely rare.

**Important:** the region's cache always keeps the **original** block types. Randomized
blocks are never written back to it, so `/blockrevive reset <region>` can always put the
mine back exactly as you built it.

**Setting it up on an existing region:**

1. `/blockrevive pause <region>`
2. Build or fix the region as you want it stored
3. `/blockrevive rescan <region>`
4. Enable `randomized-regeneration` in `regions/<region>.yml`
5. `/blockrevive reload`
6. `/blockrevive resume <region>`

That order matters — it makes sure the cache holds the real originals before randomisation
starts, so a reset later still works.

**Good for:** public mining servers (fair distribution), rank-based mines (different odds
per rank), event mines, and themed regions.

---

## 🎁 Mining Rewards System (added in v1.0.6)

### Brand New Mining Rewards System!

A complete progression system that rewards players for mining blocks!

**Highlights:**
- ✅ Multi-tier rewards with progressive difficulty
- ✅ Give items, money, execute commands, or send messages
- ✅ Track all blocks or specific types (vanilla + Nexo)
- ✅ Beautiful interactive GUI (`/blockrevive rewards`)
- ✅ Permission-based rewards for VIP/donators
- ✅ Full multi-language support

**New Commands:**
```
/blockrevive rewards               - Open rewards GUI
/blockrevive rewards reload        - Reload rewards config
/blockrevive rewards reset <player> <reward|all>  - Reset rewards
```

**API Updates (v1.1.0):**
- Added 11 new reward system methods for developers
- Enhanced player progress tracking
- Reward tier management

---

## 📖 Common Use Cases

### 🏔️ Mining Server
Create renewable mining regions where ores regenerate automatically. Players mine, blocks turn to bedrock, and regenerate after X seconds.

**Perfect for:** Mining-focused servers, resource worlds

### 🏆 Prison Server
Set up progressive mines with different ranks. Higher rank = better ores and faster regeneration.

**Perfect for:** Prison servers with rank progression

### 💎 Donor Perks
Use region permissions to create VIP-only mines with better ores and rewards.

**Perfect for:** Monetization, donor perks

### 🎮 Survival Server
Create a public mine that never runs out of resources while preserving the vanilla experience elsewhere.

**Perfect for:** Survival servers, economy servers

### 🏅 Progression System
Use the rewards system to create mining challenges with items, money, and rank upgrades.

**Perfect for:** RPG servers, progression-based gameplay

---

## 🎯 Key Concepts

### Regions
Regions are 3D areas where block regeneration is active. Each region has:
- Custom regeneration times per block type
- Optional permission requirements
- Individual pause/resume states
- Custom hologram settings

[Learn More About Regions](https://github.com/Turretedash7/BlockReviveWiki/wiki/Config-and-Example‐region)

### Rewards
The rewards system tracks player mining progress and grants rewards when tiers are completed:
- Multiple tiers per reward (1, 2, 3, etc.)
- Track specific blocks or all blocks
- Give items, money, commands, messages
- Permission-based access control

[Learn More About Rewards](https://github.com/Turretedash7/BlockReviveWiki/wiki/Rewards)

### Permissions
Control who can:
- Access admin commands (`blockrevive.admin`)
- Mine in specific regions (`blockrevive.region.<name>`)
- View certain rewards (`blockrevive.reward.<name>`)
- Bypass regeneration (`blockrevive.bypass`)

[Learn More About Permissions](https://github.com/Turretedash7/BlockReviveWiki/wiki/Permissions)

---

## 🔧 Configuration Preview

### Global Settings (config.yml)
```yaml
default-regeneration-time: 60  # Default time in seconds
bedrock-while-regenerating: true  # Turn blocks to bedrock
enable-database: false  # Use MySQL for storage
enable-holograms: true  # Show timer holograms
```

### Region Settings (regions/my_mine.yml)
```yaml
world: world
min: {x: 100, y: 64, z: 100}
max: {x: 150, y: 100, z: 150}

blocks:
  STONE: 30  # 30 seconds
  IRON_ORE: 45
  DIAMOND_ORE: 120
```

### Reward Settings (rewards.yml)
```yaml
rewards:
  stone_miner:
    name: "&e&lStone Miner"
    tiers:
      1:
        blocks-required: 100
        rewards:
          - type: ITEM
            material: DIAMOND_PICKAXE
            amount: 1
          - type: MONEY
            amount: 1000
```

[View Full Configuration Guide](https://github.com/Turretedash7/BlockReviveWiki/wiki/Config-and-Example‐region)

---

## 🤝 Integration & Compatibility

### Supported Plugins

| Plugin | Purpose | Integration |
|--------|---------|-------------|
| **WorldGuard** | Region protection | ✅ Full support - respects build permissions |
| **WorldEdit/FAWE** | Schematics | ✅ Import/export regions as schematics |
| **Nexo** | Custom blocks | ✅ Track and regenerate custom blocks |
| **PlaceholderAPI** | Statistics | ✅ Player stats and progress placeholders |
| **Vault** | Economy | ✅ Money rewards through any economy plugin |
| **LuckPerms** | Permissions | ✅ Per-region and per-reward permissions |

### API for Developers

BlockRevive provides a comprehensive API for plugin developers:

```java
BlockReviveAPI api = BlockReviveAPI.getInstance();

// Get region at location
Optional<RegenerationRegion> region = api.getRegionAt(location);

// Check player progress
int progress = api.getPlayerRewardProgress(uuid, "stone_miner");

// Create custom regions
api.createRegion("custom", pos1, pos2);
```

[View API Documentation](https://github.com/Turretedash7/BlockReviveWiki/wiki/API)

---

## 💬 FAQ

### Q: Do blocks regenerate if the server restarts?
**A:** Yes! Regeneration data is saved to disk. When the server restarts, blocks continue regenerating from where they left off.

### Q: Can I use this with WorldGuard regions?
**A:** Absolutely! BlockRevive respects WorldGuard permissions and can work alongside WG regions.

### Q: Does this work with custom blocks from Nexo?
**A:** Yes! Full support for Nexo custom blocks - they regenerate just like vanilla blocks.

### Q: Can I have different regeneration times per region?
**A:** Yes! Each region has its own configuration file where you can set custom times per block type.

### Q: How do rewards work?
**A:** Players mine blocks → earn progress → unlock tiers → claim rewards through the GUI. Fully automatic tracking!

### Q: Does this work on 1.21+?
**A:** Yes! BlockRevive is built for Paper/Spigot 1.21 and newer versions.

### Q: Can I disable the rewards system?
**A:** Yes, simply don't give players access to `/blockrevive rewards` or remove the rewards.yml file.

[More Questions? Check Full FAQ](FAQ) Coming soon

---

## 🆘 Support & Community

### Need Help?

- 📖 **[Read the Wiki](https://github.com/Turretedash7/BlockReviveWiki/wiki)** - Comprehensive documentation
- 🐛 **[Report a Bug](https://discord.com/invite/q5EYCPDzaW)** - Report on Discord
- 💡 **[Request a Feature](https://discord.com/invite/q5EYCPDzaW)** - Request on Discord
- 💬 **[Discord Server](#)** - For support ([if available](https://discord.com/invite/q5EYCPDzaW))
---

## 📝 Quick Links

### Documentation
- [Installation](#installation)
- [Commands](https://github.com/Turretedash7/BlockReviveWiki/wiki/Commands)
- [Configuration](https://github.com/Turretedash7/BlockReviveWiki/wiki/Config-and-Example‐region)
- [Rewards System](https://github.com/Turretedash7/BlockReviveWiki/wiki/Rewards)
- [API](https://github.com/Turretedash7/BlockReviveWiki/wiki/API)

### Resources
- [Modrinth](https://modrinth.com/plugin/blockrevive)
- [Spigot](https://www.spigotmc.org/resources/blockrevive.129391/)
- [Polymart](https://polymart.org/product/8566/blockrevive)
- [BuiltByBit](https://builtbybit.com/resources/blockrevive.79346/)

### Support
- [Wiki Home](https://github.com/Turretedash7/BlockReviveWiki/wiki)
- [Discord](https://discord.com/invite/q5EYCPDzaW)

---

<div align="center">

**Made with ❤️ by [Turretedash7](https://github.com/Turretedash7)**

*Happy Mining! ⛏️*

</div>