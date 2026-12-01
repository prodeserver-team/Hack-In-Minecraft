# Hack In Minecraft 0.1.0-beta

**Created by PRODESERVER**  
Target: supplied Galactic Client 8.0.0 HTML / Eaglercraft 1.12.2 WASM-GC.

## Included in the first package

- Branded page title, loading screen logo and favicon
- F7 ClickGUI
- Full Bright visual canvas filter
- Auto Sprint keyboard simulation
- Auto Walk keyboard simulation while pointer lock is active
- Auto Sneak keyboard simulation while pointer lock is active
- Active HUD with module list and approximate browser frame rate
- Panic Off control

## Test status

JavaScript syntax was checked with Node.js, the HTML injection was checked, and the ZIP archive passed its integrity test. Gameplay behavior has not yet been verified in a live browser session. In particular, synthetic keyboard events may be ignored by some input paths.

## Not included yet

HAVOOK ESP modules, Fly, Elytra Boost, Trigger Bot, Chest ESP, Mob ESP, Player ESP, Item ESP, Hitman Radar, Trajectories and other advanced modules are not implemented in this build. They require game-state/render hooks that have not been established for this WASM-GC client.

## Package

The distributable ZIP is named `Hack-In-Minecraft-WASM-GC-0.1.0.zip`. It includes a separate modified HTML copy, source JavaScript, logo, favicon and documentation. The originally supplied Galactic HTML is left unchanged.
