# Mod package

The first experimental package is distributed as `Hack-In-Minecraft-WASM-GC-0.1.0.zip`.

Extract the archive and open `client/Hack-In-Minecraft.html`. Press **F7** after the client loads to open the HIM ClickGUI.

The editable browser-side source is included in the archive at `mod/Hack-In-Minecraft.js`. This is not a Forge JAR and it is not an EaglerLite-API plugin. The current base file is WASM-GC, while the EaglerLite-API patcher currently documents support for JavaScript clients only.

The first version is experimental. Only the modules explicitly listed in `docs/ALPHA-0.1.0.md` are included. Advanced HAVOOK features are not falsely represented as working.
