# SleimHUD — The Consortium Edition

A combat-focused flight HUD with multiple variants for different seat types. Features radar with enemy/friendly filtering, weapon group widgets, shield management, alien core AR waypoints, and target tracking. Customized for The Consortium MyDU server.

## Available Variants

| File | Seat Type | Description |
|------|-----------|-------------|
| `SleimCmdSeatHUD.conf` | Command Seat | Full flight + combat HUD |
| `SleimGunnerHUD.conf` | Gunner Seat | Combat-focused with weapon tracking |
| `SleimGunnerHUD3ID.conf` | Gunner Seat | Gunner HUD with 3-letter ID system |
| `SleimRemoteHUD.conf` | Remote Controller | Remote piloting HUD |
| `WarpScanner.conf` | Command Seat | Warp-focused with scanner features |

## Installation

SleimHUD conf files are self-contained — no external files needed.

### Step 1: Choose Your Variant

Pick the `.conf` file that matches your seat type (see table above). You can install multiple variants for different seats.

### Step 2: Copy to Autoconf Directory

```
<chosen>.conf  -->  <DU Install>/Game/data/lua/autoconf/custom/<chosen>.conf
```

For example:
```
SleimCmdSeatHUD.conf  -->  C:\ProgramData\Dual Universe\Game\data\lua\autoconf\custom\SleimCmdSeatHUD.conf
```

### Step 3: Activate In-Game

1. Right-click the appropriate seat (cockpit, gunner seat, or remote controller)
2. Go to **Advanced** > **Select autoconf**
3. Choose the SleimHUD variant you installed

### Required Linked Elements

**Command Seat / WarpScanner:**
- Core Unit
- Radar
- Shield Generator (optional)
- Transponder (for ally detection)

**Gunner Seat:**
- Core Unit
- Radar
- Weapons
- Shield Generator (optional)
- Transponder

**Remote Controller:**
- Core Unit
- Radar

### Default Install Path

```
C:\ProgramData\Dual Universe\Game\data\lua\autoconf\custom\
```

### Key Bindings

- **L-Shift**: Toggle AR overlay (planets, alien cores)
- **Alt+C**: Toggle radar widget (enemy/friendly filter)
- Lua chat commands for target search

### Consortium-Specific Features

- Alien core AR waypoints: Grampys Alpha, Beta, Gamma, Zeta
- Speed target ranges up to 50,000 km/h (server max)
- Safe zone radius: 64,000,000 meters
- Custom waypoints cleared (add your own in `src/customWaypoints.lua` if rebuilding)

### Adding Custom Waypoints

If you want to add AR waypoints, edit `src/customWaypoints.lua` before building. The format is:
```lua
{ name = "Location Name", pos = "::pos{0,0,x,y,z}", color = "orange" },
```
Note: Editing the `.conf` files directly for waypoint changes is also possible — search for `customWaypoints` in the conf file.
