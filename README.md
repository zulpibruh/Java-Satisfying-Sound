# Java Satisfying Port

**An unofficial port of Oreville Studios' Super Satisfying Sound Bedrock resource pack to Minecraft Java Edition.**

Java Satisfying Port aims to bring the satisfying audio experience of Bedrock Edition's *Super Satisfying Sound* to Minecraft Java Edition, recreating as much of the original sound experience as possible within the limitations of Java's resource pack system.

---

## About the Project

**Java Satisfying Port** is an unofficial community-made port of [Super Satisfying Sound](https://www.minecraft.net/) by **Oreville Studios**, originally developed for Minecraft Bedrock Edition.

The goal of this project is to make the original sound experience accessible to Java Edition players by adapting its sound assets and configurations to work with Java's resource pack format.

This project focuses on preserving the original audio experience while ensuring compatibility with the vanilla Java Edition resource pack system wherever possible.

## Features

### Successfully Ported

- **Block Sounds:** Stone, wood, bamboo wood, cherry wood, Nether wood, deepslate, glass, wool, sand, gravel, grass, basalt, calcite, copper, metal, anvil, chiseled bookshelf, shelf, doors, trapdoors, buttons, pressure plates, levers, and more.
- **Item & Weapon Sounds:** Bow, crossbow, spyglass, armor equip sounds (including copper), and spear sounds across material tiers from copper to netherite.
- **Ambient & Environmental Sounds:** Rain, fire, lava, water, portals, lightning, beacons, furnaces, campfires, and more.

### Validation

The converted resource pack has undergone reference validation:

- 0 missing `.ogg` file references.
- 0 invalid volume or pitch values.

## Installation

1. Download the latest release from the [Releases](../../releases) page.
2. Locate your Minecraft Java Edition resource packs folder.
3. Place the downloaded resource pack `.zip` file inside the `resourcepacks` folder.
4. Launch Minecraft Java Edition.
5. Navigate to **Options → Resource Packs**.
6. Enable **Java Satisfying Port**.
7. Enjoy!

## Recommended Mods & Resource Packs

For an enhanced audio experience, the following mods and resource packs are recommended:

### Mods

- [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered)
- [Sounds](https://modrinth.com/mod/sound)

### Resource Packs

- [Enhanced Audio (Sound Pack)](https://modrinth.com/resourcepack/enhanced-audio)

### Compatibility Note

When using **Enhanced Audio** alongside **Super Satisfying Sound**, you may encounter an issue where rain sounds do not play during rainy weather.

**Workaround:**

Make sure that **Super Satisfying Sound is positioned below Enhanced Audio** in your resource pack load order.

## Known Limitations

Some Bedrock Edition features rely on Molang expressions and entity behavior systems that are not supported by vanilla Java Edition resource packs.

The following features cannot be fully replicated without additional mods or custom implementations:

- Armor damage sounds that dynamically vary depending on the material worn.
- Weapon swing animations tied to the currently held item.
- Death poof effects.
- XP orb spawning behavior.
- Item-swapping animations in the hotbar.

These limitations are caused by differences between the Bedrock and Java Edition systems, rather than missing sound assets in the conversion.

## Credits & Acknowledgements

- **Oreville Studios** – Original creator of *Super Satisfying Sound* for Minecraft Bedrock Edition.
- **Minecraft** – Original game and sound implementation.
- **Community & Mod Developers** – For the tools and additional audio enhancements that help improve the Java Edition experience.

All credit for the original resource pack and its creative work belongs to its respective creator.

## Disclaimer

**Java Satisfying Port is an unofficial, community-made project.**

This project is not affiliated with, endorsed by, sponsored by, or officially associated with Oreville Studios or Mojang Studios.

*Super Satisfying Sound* is an original work created by Oreville Studios. This project is an unofficial port intended to adapt its audio experience for Minecraft Java Edition.

I do not claim ownership of the original work, nor do I intend to take credit for the original creator's efforts.

**This project is completely non-commercial. I do not receive any financial profit, revenue, or compensation from distributing this port.**

If Oreville Studios contacts me regarding this project or requests its removal, including through a repository takedown request, I fully respect their rights as the original creators and will comply accordingly.

This project is shared for community and educational purposes only.
