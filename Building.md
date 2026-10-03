**English** | [简体中文](开发与构建)

# Development and builds

Run `gradlew buildAll` to build both enabled nodes. Source is shared under Stonecutter; Forge releases come from reobfJar and NeoForge releases from jar. Release names are adventuresystems-<loader>-<minecraft>-<version>.jar; output defaults to build/libs or output_mods_dir. The existing local mod pool is preferred before fixed official coordinates.

Use `AdventureText.translatable` for styled translations and `AdventureText.literal` for custom colored text. Edit authored text in `src/main/resources/assets/adventuresystems/lang`. Runtime formatting parses the active language template and caches its structure; language JSON contains only public authored keys. Preserve `Component` while drawing or clipping rather than flattening it with `getString()`. `gradlew buildAll` runs both nodes' text checks for bilingual composition, colors, nested arguments, clipping, serialization, language switching and exact key parity.

[Tutorial](Tutorial) · [Home](Home)
