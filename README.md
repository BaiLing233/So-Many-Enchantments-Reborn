# So Many Enchantments Reborn

Minecraft 1.21.1 includes 148 enchantment definitions. Inhibition is available only with Spore Addon on NeoForge. Each level protects 5% of melee damage from adaptation, up to 25% at level V. Champion Bane bypasses defensive champion affixes by default. Set `miscellaneous.champion_bane_bypass_defenses` to `false` in `config/somanyenchantments.json` and restart to keep only the star-based bonus. Minecraft 1.20.1 includes 146. Champion Bane requires a compatible Champions API. Install the matching file on both client and server.

- Minecraft 1.20.1 (Java 17) — use somanyenchantments-1.20.1-1.0.0.jar for either Forge or NeoForge. Tested with Forge 47.3.0 and NeoForge 47.1.106, with and without Champions Unofficial 2.1.6.9. Rush requires a compatible mace item on this version.
- Minecraft 1.21.1 (Java 21) — choose somanyenchantments-1.0.0-neoforge.jar or somanyenchantments-1.0.0-fabric.jar. Fabric requires Fabric API. This build adds Rune: Frost Purification, a treasure enchantment that converts 25% of melee damage per level into freezing damage, reaching 100% at level IV. It conflicts with other runes.

The port preserves the somanyenchantments namespace. It includes configurable treasure and trading settings, English and Simplified Chinese descriptions, and combat integration with First Aid Reborn on NeoForge 1.21.1.

## Authors

[Original project](https://www.curseforge.com/minecraft/mc-mods/so-many-enchantments) by ShelterRin and Kitani Rikka. Port and maintenance by BaiLing233.

## Source and licensing

Extract the matching source ZIP. For 1.20.1, see README.md and run gradlew.bat build with JDK 17. For 1.21.1, follow BUILDING.txt. The port is MIT licensed. The included CFPAOrg translation material retains CC BY-NC-SA 4.0. See LICENSE-NOTICE.txt and translations/NOTICE.txt in the source package.

