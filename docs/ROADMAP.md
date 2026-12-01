# Development roadmap

**Project:** Hack In Minecraft  
**Author:** PRODESERVER  
**Target:** Eaglercraft / Minecraft 1.12.2  
**Base client:** Galactic Client 8.0.0

## Planned modules

The following modules are requested and are not yet implemented or verified in this repository:

- Active List
- Auto Fish
- Auto Sneak
- Auto Sprint
- Auto Walk
- Chest ESP
- Elytra Boost
- Fast Place
- Fly
- Full Bright
- Health Tags
- Item ESP
- Mob ESP
- Hitman Radar
- Parkour
- Safe Walk
- Trajectories
- Trigger Bot
- Player ESP

## Planned interface and quality-of-life features

- ClickGUI
- Customizable HUD
- Configurable keybinds
- Save and load settings
- Module search
- Notifications
- Friend list
- Configuration profiles

## Development order

1. Confirm the exact Galactic Client build and its runtime format.
2. Identify a safe extension point compatible with its WASM-GC runtime.
3. Build and test one small module without changing the original client.
4. Add the GUI and settings persistence.
5. Port and test modules individually.
6. Publish tested builds separately from source and documentation.

## Acceptance rule

A feature is marked complete only after it has been implemented and tested in the target Eaglercraft 1.12.2 client. A visible button or menu entry alone does not count as a working module.
