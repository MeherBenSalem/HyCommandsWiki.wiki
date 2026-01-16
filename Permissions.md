# Permissions Guide

HyCommands uses a simple, straightforward permission system.

## Home System

| Permission | Description |
| :--- | :--- |
| `hycommands.home.use` | Teleport to homes (`/home`) |
| `hycommands.home.set` | Set homes (`/sethome`) |
| `hycommands.home.delete` | Delete homes (`/delhome`) |
| `hycommands.home.list` | List homes (`/homes`) |
| `hycommands.home.limit.<number>` | Limit number of homes (e.g. `hycommands.home.limit.5`) |
| `hycommands.home.limit.unlimited` | Unlimited homes |
| `hycommands.home.unlimited` | Unlimited homes (alias) |

### Admin Home Commands

| Permission | Description |
| :--- | :--- |
| `hycommands.admin.home` | Teleport to other players' homes (`/adminhome`) |
| `hycommands.admin.homes` | List other players' homes (`/adminhomes`) |

---

## Warp System

| Permission | Description |
| :--- | :--- |
| `hycommands.warp.use` | Base permission to use `/warp` |
| `hycommands.warp.use.<name>` | Access to specific warp (e.g., `hycommands.warp.use.spawn`) |
| `hycommands.warp.bypass` | Bypass per-warp restrictions |
| `hycommands.warp.create` | Create warps (`/setwarp`) |
| `hycommands.warp.delete` | Delete warps (`/delwarp`) |
| `hycommands.warps` | List available warps (`/warps`) |

---

## Teleport Requests

| Permission | Description |
| :--- | :--- |
| `hycommands.tpa` | Request teleport (`/tpa`) |
| `hycommands.tpahere` | Request player to teleport to you (`/tpahere`) |
| `hycommands.tpaccept` | Accept requests (`/tpaccept`) |
| `hycommands.tpdeny` | Deny requests (`/tpdeny`) |

---

## Random Teleport (RTP)

| Permission | Description |
| :--- | :--- |
| `hycommands.rtp` | Teleport to a random location (`/rtp`) |

---

## Spawn System

| Permission | Description |
| :--- | :--- |
| `hycommands.spawn.use` | Teleport to spawn (`/spawn`) |
| `hycommands.setspawn` | Set the spawn location (`/setspawn`) |

---

## Utility Commands

| Permission | Description |
| :--- | :--- |
| `hycommands.back.use` | Return to previous location (`/back`) |
| `hycommands.broadcast` | Broadcast messages (`/broadcast`) |
| `hycommands.msg` | Send private messages (`/msg`, `/tell`, `/whisper`) |
| `hycommands.sleeppercent` | Check sleep status (`/sleeppercent`) |

---

## Admin

| Permission | Description |
| :--- | :--- |
| `hycommands.admin.reload` | Reload configuration (`/hycommands reload`) |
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
      "hycommands.warps",
      "hycommands.spawn.use",
      "hycommands.msg",
      "hycommands.tpa",
      "hycommands.tpaccept",
      "hycommands.tpdeny"
    ],
    "VIP": [
      "hycommands.home.limit.10",
      "hycommands.warp.bypass",
      "hycommands.back.use",
      "hycommands.rtp"
    ],
    "Admin": [
      "hycommands.home.limit.unlimited",
      "hycommands.warp.create",
      "hycommands.warp.delete",
      "hycommands.setspawn",
      "hycommands.broadcast",
      "hycommands.admin.reload",
      "hycommands.admin.home",
      "hycommands.admin.homes"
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
