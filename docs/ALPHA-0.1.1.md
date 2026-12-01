# Hack In Minecraft 0.1.1-beta

**Created by PRODESERVER**  
Target: supplied Galactic Client 8.0.0 HTML / Eaglercraft 1.12.2 WASM-GC.

## Included in this package

- Branded page title, loading screen logo and favicon
- Floating HIM launcher button (click to open ClickGUI)
- F6 / F7 keyboard shortcuts, including Mac fn + F7
- Full Bright visual canvas filter
- Auto Sprint keyboard simulation
- Auto Walk keyboard simulation while pointer lock is active
- Auto Sneak keyboard simulation while pointer lock is active
- Active HUD with module list and approximate browser frame rate
- Panic Off control

## Test status

The JavaScript syntax has been checked and the ZIP archive passes its integrity test. The browser has not yet been tested on the user's MacBook Air, and gameplay behavior has not yet been verified in a live game session. Synthetic keyboard events may be ignored by some input paths.

## Not included yet

HAVOOK ESP modules, Fly, Elytra Boost, Trigger Bot, Chest ESP, Mob ESP, Player ESP, Item ESP, Hitman Radar, Trajectories and other advanced modules are not implemented in this build. They require game-state/render hooks that have not been established for this WASM-GC client.

## Browser requirements

The game engine requires both WasmGC and JSPI. See BROWSER-COMPATIBILITY.md.

## Package

The distributable ZIP is named Hack-In-Minecraft-WASM-GC-0.1.1.zip. It includes a separate modified HTML copy, source JavaScript, logo, favicon and documentation. The originally supplied Galactic HTML is left unchanged.
