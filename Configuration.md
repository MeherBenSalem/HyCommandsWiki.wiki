# Configuration Guide

All settings are stored in `mods/HyCommands/hycommands.json`.

---

## General

| Option | Default | Description |
| :--- | :--- | :--- |
| `debugMode` | `false` | Enable debug logging |

---

## Messages

Customizable messages with `&` color codes. Placeholders: `{time}`, `{player}`.

```json
"messages": {
  "prefix": "&8[&bHyCommands&8] &7",
  "noPermission": "&cYou lack the permissions to execute this command.",
  "cooldown": "&cPlease wait {time}s before using this command again.",
  "warmup": "&eTeleporting in {time}s... Stay still.",
  "warmupMoved": "&cMovement detected! Teleport cancelled.",
  "playerNotFound": "&cPlayer not found or offline."
}
```

---

## Home System

```json
"homes": {
  "enabled": true,
  "defaultLimit": 3,
  "warmupSeconds": 3,
  "cooldownSeconds": 60
}
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `enabled` | `true` | Enable home commands |
| `defaultLimit` | `3` | Default home limit (if no permission set) |
| `warmupSeconds` | `3` | Delay before teleport |
| `cooldownSeconds` | `60` | Time between uses |

---

## Warp System

```json
"warps": {
  "enabled": true,
  "warmupSeconds": 3,
  "cooldownSeconds": 10,
  "locations": {}
}
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `enabled` | `true` | Enable warp commands |
| `warmupSeconds` | `3` | Delay before teleport |
| `cooldownSeconds` | `10` | Time between uses |
| `locations` | `{}` | Warps (auto-populated via `/setwarp`) |

---

## Spawn & Back

```json
"teleport": {
  "spawn": {
    "enabled": true,
    "warmupSeconds": 3,
    "cooldownSeconds": 60
  },
  "back": {
    "enabled": true,
    "saveOnDeath": true,
    "historySize": 5,
    "warmupSeconds": 0,
    "cooldownSeconds": 120
  }
}
```

### Spawn
| Option | Default | Description |
| :--- | :--- | :--- |
| `warmupSeconds` | `3` | Delay before teleport |
| `cooldownSeconds` | `60` | Time between uses |

### Back
| Option | Default | Description |
| :--- | :--- | :--- |
| `saveOnDeath` | `true` | Save death location for `/back` |
| `historySize` | `5` | Number of locations to remember |
| `warmupSeconds` | `0` | Delay before teleport |
| `cooldownSeconds` | `120` | Time between uses |

---

## RTP (Random Teleport)

```json
"rtp": {
  "enabled": true,
  "minRadius": 200,
  "maxRadius": 5000,
  "cooldownSeconds": 300,
  "warmupSeconds": 5,
  "retries": 10
}
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `minRadius` | `200` | Minimum distance from spawn |
| `maxRadius` | `5000` | Maximum distance from spawn |
| `retries` | `10` | Attempts to find safe location |

---

## Private Messaging

```json
"msg": {
  "enabled": true,
  "allowServer": true,
  "bracketColor": "&8",
  "labelColor": "&d",
  "nameColor": "&f",
  "msgColor": "&7",
  "serverPrefixColor": "&c"
}
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `allowServer` | `true` | Allow console to send messages |
| `*Color` | Various | Color codes for message parts |

---

## Broadcast

```json
"broadcast": {
  "prefix": "Broadcast",
  "prefixColor": "&c",
  "bracketColor": "&8",
  "msgColor": "&e"
}
```

---

## Welcome System

### MOTD (Message of the Day)

```json
"welcome": {
  "motd": {
    "enabled": true,
    "lines": [
      "&6Welcome to the server, &f{player}&6!",
      "&7There are &f{online}&7 players online.",
      "&7Type &f/help &7for commands."
    ]
  }
}
```

**Placeholders:** `{player}`, `{online}`

### Join Message

```json
"welcome": {
  "joinMessage": {
    "enabled": true,
    "format": "&8[&a+&8] &7{player} joined the server"
  }
}
```

### Scheduled Announcements

```json
"welcome": {
  "announcements": {
    "enabled": true,
    "intervalSeconds": 300,
    "messages": [
      "&6[Tip] &fUse /help to see available commands!",
      "&6[Tip] &fType /home to teleport to your home!",
      "&6[Tip] &fUse /rtp to teleport to a random location!"
    ]
  }
}
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `intervalSeconds` | `300` | Time between announcements (5 min) |
| `messages` | List | Rotates through these messages |

---

## World Settings

```json
"world": {
  "sleep": {
    "enabled": true,
    "percentageRequired": 50
  },
  "spawns": {}
}
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `sleep.percentageRequired` | `50` | % of players needed to skip night |
| `spawns` | `{}` | Custom spawn points per world |

---

## Color Codes

| Code | Color |
| :--- | :--- |
| `&0` | Black |
| `&1` | Dark Blue |
| `&2` | Dark Green |
| `&3` | Cyan |
| `&4` | Dark Red |
| `&5` | Purple |
| `&6` | Gold |
| `&7` | Gray |
| `&8` | Dark Gray |
| `&9` | Blue |
| `&a` | Green |
| `&b` | Aqua |
| `&c` | Red |
| `&d` | Pink |
| `&e` | Yellow |
| `&f` | White |

---

## Formatting Codes

| Code | Effect |
| :--- | :--- |
| `&l` | **Bold** |
| `&o` | *Italic* |
| `&r` | Reset (back to white, no formatting) |

**Example:** `"&6&lWelcome! &rEnjoy your stay."` → **bold gold "Welcome!"** then normal "Enjoy your stay."

**Note:** `&n` (underline) and `&m` (strikethrough) are parsed but not rendered as Hytale doesn't support them.

