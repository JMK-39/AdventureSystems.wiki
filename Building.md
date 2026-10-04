**English** | [简体中文](开发与构建)

# Development and builds

Run `gradlew buildAll` to build all three enabled nodes (Forge 1.20.1, NeoForge 1.21.1 and NeoForge 26.1.2). Source is shared under Stonecutter; Forge releases come from reobfJar and NeoForge releases from jar. Release names are adventuresystems-<loader>-<minecraft>-<version>.jar; output defaults to build/libs or output_mods_dir. The existing local mod pool is preferred before fixed official coordinates.

Use `AdventureText.translatable` for styled translations and `AdventureText.literal` for custom colored text. Edit authored text in `src/main/resources/assets/adventuresystems/lang`. Runtime formatting parses the active language template and caches its structure; language JSON contains only public authored keys. Preserve `Component` while drawing or clipping rather than flattening it with `getString()`. `gradlew buildAll` runs the 1.20.1 and 1.21.1 text checks for bilingual composition, colors, nested arguments, clipping, serialization, language switching and exact key parity.

[Tutorial](Tutorial) · [Home](Home)

## Text inside fixed areas

Keep styled `Component` values intact. Use KineticGraphics `scrollingText`, `scrollingTextCentered` or `scrollingTextRight` with a width calculated from the next control or panel edge, leaving four pixels of clearance. The Core API clips and scrolls overflowing text; do not flatten it or shorten translations. Item buttons reserve a separate icon area. Check English and Chinese at 854×480 and a larger window with automatic GUI scale.

The opt-in `:1.21.1-neoforge:guiValidationJar` task builds a separate screenshot fixture. It requires `-Dadventuresystems.guiValidation=true`, supports phase/page/output filters and never enters release JARs. It uses unsaved drafts; run it only with a copied test world and backed-up settings. The 26.1.2 stand-in JUnit harness remains disabled; building that node is not a GUI runtime test.
