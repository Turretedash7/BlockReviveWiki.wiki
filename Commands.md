### Basic Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/blockrevive wand` | Get the region selection wand | `blockrevive.admin` |
| `/blockrevive pos1` | Set the first position | `blockrevive.admin` |
| `/blockrevive pos2` | Set the second position | `blockrevive.admin` |
| `/blockrevive create <name>` | Create a new region | `blockrevive.admin` |
| `/blockrevive remove <name>` | Delete a region | `blockrevive.admin` |
| `/blockrevive list` | List all regions | `blockrevive.admin` |
| `/blockrevive info <name>` | Show region information | `blockrevive.admin` |
| `/blockrevive view <name>` | Visualize region boundaries with particles | `blockrevive.admin` |
| `/blockrevive reload` | Reload configuration | `blockrevive.admin` |

### Block Management Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/blockrevive blocks <name>` | List all block types in a region | `blockrevive.admin` |
| `/blockrevive settime <region> <block> <seconds>` | Set regeneration time for a specific block type | `blockrevive.admin` |
| `/blockrevive rescan <name>` | Rescan and update cached blocks in a region (requires region to be paused) | `blockrevive.admin` |
| `/blockrevive pause <name>` | Pause regeneration and restore all blocks (safe for editing) | `blockrevive.admin` |
| `/blockrevive resume <name>` | Resume regeneration in a paused region | `blockrevive.admin` |
| `/blockrevive sethologram <name>` | Set centralized hologram location for a region | `blockrevive.admin` |
| `/blockrevive save` | Manually save all regenerating blocks and regions | `blockrevive.admin` |

### Permission Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/blockrevive permission <region> <enable\|disable>` | Enable/disable permission requirement for a region | `blockrevive.admin` |

### Schematic Commands (Requires WorldEdit/FAWE)

| Command | Description | Permission |
|---------|-------------|------------|
| `/blockrevive schematics` | List available schematics | `blockrevive.admin` |
| `/blockrevive paste <schematic> <region>` | Paste schematic and create region | `blockrevive.admin` |