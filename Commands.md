# Commands Reference

All commands available in HyCommands.

---

## Home System

Personal home locations with configurable limits.

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/home [name]` | Teleport to a home (default: "home" or first set) | `hycommands.home.use` |
| `/sethome [name]` | Set a home at current location | `hycommands.home.set` |
| `/delhome [name]` | Delete a home | `hycommands.home.delete` |
| `/homes` | List all your homes | `hycommands.home.list` |

**Home Limits:** Controlled via `hycommands.home.limit.N` permissions.

---

## Warp System

Server-wide warp points.

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/warp <name>` | Teleport to a warp | `hycommands.warp.use` + `hycommands.warp.use.<name>` |
| `/setwarp <name>` | Create a warp | `hycommands.warp.create` |
| `/delwarp <name>` | Delete a warp | `hycommands.warp.delete` |

**Per-Warp Permissions:** Players need `hycommands.warp.use.<warpname>` or `hycommands.warp.bypass`.

---

## Utility Commands

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/spawn` | Teleport to world spawn | `hycommands.spawn.use` |
| `/back` | Return to previous location | `hycommands.back.use` |
| `/broadcast <message>` | Send message to all players | `hycommands.broadcast` |
| `/msg <player> <message>` | Private message | `hycommands.msg` |

**Aliases:**
- `/msg` → `/tell`, `/whisper`, `/w`
- `/broadcast` → `/bc`, `/announce`

---

## Teleport Requests

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/tpa <player>` | Request to teleport to a player | `hycommands.tpa` |
| `/tpahere <player>` | Request a player to teleport to you | `hycommands.tpahere` |
| `/tpaccept` | Accept a teleport request | `hycommands.tpaccept` |
| `/tpdeny` | Deny a teleport request | `hycommands.tpdeny` |

---

## Admin Commands

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/hycommands reload` | Reload configuration from disk | `hycommands.admin.reload` |

---

## Configuration

All settings are in `mods/HyCommands/hycommands.json`:

- **Warmups**: Delay before teleport (movement cancels)
- **Cooldowns**: Time between command uses
- **Home limits**: Default limit if no permission set
- **Messages**: Customizable text with `&` color codes
- **MOTD**: Join messages
- **Announcements**: Scheduled broadcasts
