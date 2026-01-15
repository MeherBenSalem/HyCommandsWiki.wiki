# HyCommands

Essential utility plugin for Hytale servers. Teleportation, homes, warps, and messaging with a simple permission system.

## Features

- **Home System** - Personal homes with permission-based limits
- **Warp System** - Server warps with per-warp access control
- **Spawn & Back** - Spawn teleport and location history
- **Private Messaging** - `/msg`, `/tell`, `/whisper`
- **Broadcast** - Server announcements
- **MOTD & Announcements** - Customizable join messages and scheduled broadcasts
- **Warmups & Cooldowns** - Configurable delays

## Installation

1. Drop `HyCommands-x.x.x.jar` into your server's `mods` folder
2. Start server to generate config
3. Edit `mods/HyCommands/hycommands.json` as needed
4. Configure permissions in `permissions.json`

## Quick Start

```json
// permissions.json example
{
  "groups": {
    "Default": [
      "hycommands.home.use",
      "hycommands.home.set",
      "hycommands.home.limit.3",
      "hycommands.spawn.use",
      "hycommands.msg"
    ],
    "OP": ["*"]
  }
}
```

## Documentation

- [Commands Reference](https://github.com/MeherBenSalem/HyCommandsWiki/wiki/Commands)
- [Permissions Guide](https://github.com/MeherBenSalem/HyCommandsWiki/wiki/Permissions)
- [Configuration Guide](https://github.com/MeherBenSalem/HyCommandsWiki/wiki/)

---

## Changelog

### v1.2.0

**New Features:**
- Added `/msg`, `/tell`, `/whisper` private messaging commands
- Added MOTD system - customizable join messages
- Added scheduled announcements system
- Added per-warp permissions (`hycommands.warp.use.<warpname>`)
- Added permission-based home limits (`hycommands.home.limit.N`)

**Fixes:**
- Fixed crash when using `/home` at large distances
- Fixed player home config not loading when overloaded
- Fixed sleep percentage feature not working
- Fixed color codes showing as raw hex text in teleport messages
- Fixed variant commands (/home, /sethome without args) bypassing permissions
