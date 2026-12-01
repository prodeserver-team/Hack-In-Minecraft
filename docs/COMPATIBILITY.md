# Compatibility notes

## Current target

- Minecraft / Eaglercraft: 1.12.2
- Base: Galactic Client 8.0.0 HTML client
- Runtime: compiled Eaglercraft WASM-GC

## Browser requirements

The WASM-GC runtime needs both WasmGC and JSPI. See the Browser compatibility page for version requirements.

## Important distinction

A Forge 1.12.2 mod JAR is not automatically compatible with an Eaglercraft HTML client. Renaming a JAR to ZIP, placing it beside the HTML file, or adding a decorative menu does not port the mod.

The HAVOOK feature list is a porting target, not proof that those features already run in Eaglercraft.

## Safe development constraints

- Keep the original Galactic Client file unchanged.
- Work on copies and use separate experimental builds.
- Do not overwrite or delete existing repository files without checking their current contents and obtaining approval.
- Test each feature in the actual target client before describing it as working.
- Do not distribute third-party client code or assets unless their license and redistribution permissions have been checked.

## Current status

Version 0.1.1 includes a HIM branding layer and experimental basic controls. They have not yet been validated in a live gameplay session. Advanced HAVOOK modules remain unimplemented.
