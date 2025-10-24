## BlockRevive Plugin Permissions

| Permission            | Description                                                                 | Default | Usage/Effect                                                                                   |
|-----------------------|-----------------------------------------------------------------------------|---------|------------------------------------------------------------------------------------------------|
| `blockrevive.admin`   | Allows managing regeneration regions and using all plugin commands/tools.    | op      | Required for `/blockrevive` commands, region management, and selection tool usage.             |
| `blockrevive.bypass`  | Allows breaking/placing blocks in regeneration regions without restrictions. | op      | Lets users bypass block protection and regeneration mechanics in all regions.                  |
| `blockrevive.region.(region)`   | Allow players to mine in certain regions (if configured).                               | custom  | Only users with the region’s specific permission can mine in that region, overrides WorldGuard when true in custom region file.|

## Details

- **blockrevive.admin**:  
  Grants full administrative access to plugin features. Users with this permission can use all `/blockrevive` subcommands (create, remove, list, set positions, info, reload, paste, schematics, wand) and manage regeneration regions.

- **blockrevive.bypass**:  
  Allows users to interact with blocks in regeneration regions without triggering protection or regeneration. Used for staff or trusted players who need unrestricted access.

<img width="693" height="196" alt="image" src="https://github.com/user-attachments/assets/9ba37745-c06f-4e16-af53-498dbdac0c1a" />


- **Region-specific permissions**:  
  If a region is configured to require a specific permission, only players with that permission can mine in that region. This overrides WorldGuard restrictions and provides fine-grained access control.

