# Browser compatibility — WASM-GC build

The supplied Galactic Client 8.0.0 HTML is a WASM-GC build. Eaglercraft 1.12.2 WASM-GC requires both WebAssembly Garbage Collection (WasmGC) and JavaScript Promise Integration (JSPI). Supporting WasmGC alone is not enough.

As of December 1, 2026, the relevant browser versions support both features:

- Chrome 137 or later
- Firefox 153 or later
- Safari 27 or later
- Edge 137 or later

Older Safari versions may support WasmGC but lack JSPI. If the game shows a blank/black screen, fails during startup, or reports a WebAssembly compile/JSPI error, update the browser or test the same ZIP in an up-to-date Chrome or Firefox.

This compatibility note concerns the original WASM-GC game engine, not the HIM ClickGUI. The HIM launcher button can only appear after the game HTML has started executing.
