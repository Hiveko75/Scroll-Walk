**Unofficial port** of [Scroll-Walk](https://github.com/Naw7k/Scroll-Walk) by Naw7k to Minecraft 26.3 (Fabric). Not affiliated with or supported by Naw7k — please don't report issues with this build upstream.

### Requirements
- Minecraft 26.3, Fabric Loader, Fabric API
- Cloth Config (26.3); Mod Menu (26.3) only to open the settings screen

### Changes since 1.2+26.3-hiveko.3
- Turning the mod off (Mod Enabled) puts the walking speed back to normal. Before, the last scrolled speed stayed until the mod was turned on again; a slower speed that was saved with a world is set back too.
- The Scroll Step slider shows what one notch of the mouse wheel changes, in the same "x" as the speed limits (0.2x by default; it showed "2%").
- The settings screen and the speedometer can be translated: their texts come from the language files (English and Hungarian) instead of being written into the code.
- Mod Menu is optional: the game starts without it. It is only needed to open the settings screen.

### Changes since 1.2+26.3-hiveko.2
- The walking speed key is **Caps Lock** by default (was Left Alt, which clashes with other mods that use Alt). A key you already set stays as it is.

### Changes in 1.2+26.3-hiveko.2
- The walking speed key is a normal key binding: **Walking speed (hold + mouse wheel)** in Options → Controls → Key Binds (category Scroll Walk), Caps Lock by default. The original reads Left and Right Alt directly, which cannot be changed and clashes with other mods that use Alt. A mouse button works too.
- English and Hungarian names for the key binding.

### Port
- Ported to Minecraft 26.3: input uses the new SDL-based layer (GLFW was removed in 26.3).
- Updated dependencies (Cloth Config 26.3.159, Mod Menu 21.0.0).

Client-side only.

License: MIT (same as Scroll-Walk).
