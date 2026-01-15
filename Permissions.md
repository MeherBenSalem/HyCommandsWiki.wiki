# Permissions Guide

HyCommands uses a simple, straightforward permission system.

## Home System

| Permission | Description |
| :--- | :--- |
| `hycommands.home.use` | Teleport to homes (`/home`) |
| `hycommands.home.set` | Set homes (`/sethome`) |
| `hycommands.home.delete` | Delete homes (`/delhome`) |
| `hycommands.home.list` | List homes (`/homes`) |

### Home Limits

Control how many homes a player can set. If multiple limit permissions are granted, the **highest** is used.

| Permission | Limit |
| :--- | :--- |
| `hycommands.home.limit.1` | 1 home |
| `hycommands.home.limit.2` | 2 homes |
| `hycommands.home.limit.3` | 3 homes |
| `hycommands.home.limit.5` | 5 homes |
| `hycommands.home.limit.10` | 10 homes |
| `hycommands.home.limit.15` | 15 homes |
| `hycommands.home.limit.20` | 20 homes |
| `hycommands.home.limit.25` | 25 homes |
| `hycommands.home.limit.30` | 30 homes |
| `hycommands.home.limit.50` | 50 homes |
| `hycommands.home.limit.100` | 100 homes |
| `hycommands.home.limit.unlimited` | Unlimited |
| `hycommands.home.unlimited` | Unlimited (alternative) |

**Note:** If no limit permission is set, the config default is used.

---

## Warp System

| Permission | Description |
| :--- | :--- |
| `hycommands.warp.use` | Base permission to use `/warp` |
| `hycommands.warp.use.<name>` | Access to specific warp (e.g., `hycommands.warp.use.spawn`) |
| `hycommands.warp.bypass` | Bypass per-warp restrictions |
| `hycommands.warp.create` | Create warps (`/setwarp`) |
| `hycommands.warp.delete` | Delete warps (`/delwarp`) |

### Per-Warp Access

Players need **both**:
1. `hycommands.warp.use` (base permission)
2. `hycommands.warp.use.<warpname>` (specific warp)

Or they can have `hycommands.warp.bypass` to access all warps.

---

## Utility Commands

| Permission | Description |
| :--- | :--- |
| `hycommands.spawn.use` | Use `/spawn` |
| `hycommands.back.use` | Use `/back` |
| `hycommands.broadcast` | Use `/broadcast` |
| `hycommands.msg` | Use `/msg`, `/tell`, `/whisper` |

---

## Wildcards

| Permission | Description |
| :--- | :--- |
| `*` | Full server operator access |

---

## Example permissions.json

```json
{
  "groups": {
    "Default": [
      "hycommands.home.use",
      "hycommands.home.set",
      "hycommands.home.list",
      "hycommands.home.limit.2",
      "hycommands.warp.use",
      "hycommands.warp.use.spawn",
      "hycommands.spawn.use",
      "hycommands.msg"
    ],
    "VIP": [
      "hycommands.home.use",
      "hycommands.home.set",
      "hycommands.home.delete",
      "hycommands.home.list",
      "hycommands.home.limit.10",
      "hycommands.warp.use",
      "hycommands.warp.bypass",
      "hycommands.spawn.use",
      "hycommands.back.use",
      "hycommands.msg"
    ],
    "Admin": [
      "hycommands.home.limit.unlimited",
      "hycommands.warp.create",
      "hycommands.warp.delete",
      "hycommands.broadcast"
    ],
    "OP": ["*"]
  },
  "users": {
    "uuid-here": {
      "groups": ["VIP"]
    }
  }
}
```
