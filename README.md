# Gel87 – Fully Adjustable Characters for Baldur's Gate Enhanced Edition

Break the boundaries of Baldur's Gate's class system.

Combine classes, kits, abilities, spontaneous spellcasting, and shapeshifting to create unique characters beyond traditional dual-class and multiclass restrictions. Customize character statistics, abilities, proficiencies, and class features through in-game dialogue menus.

The mod is designed to provide extensive character customization and new gameplay possibilities without being limited by the traditional class system of the Infinity Engine.

## Main Features

- Change your character's kit during gameplay.
- Add kits as scripted overlays.
- Combine multiple kit overlays on a single character.
- Dual-class into kits.
- Retain kit features after dual-classing.
- Add spontaneous Sorcerer spellcasting to other classes.
- Create unconventional multiclass combinations.
- Customize character statistics, abilities, and proficiencies.
- Access additional custom kits.
- Access scaling Werewolf and Greater Werewolf transformations.
- Optional item upgrades, spell changes, and gameplay enhancements.
- Modular WeiDU installation with optional components.

## Example Class Combinations

The following are examples of character combinations made possible through the mod:

- Thief / Mage / Cleric
- Fighter / Thief / Mage / Cleric
- Barbarian / Assassin / Mage / Talos & Helm / Shapeshifter Druid
- Ranger / Cleric / Sorcerer
- Ranger / Sorcerer
- Monk / Sorcerer
- Shaman / Sorcerer
- Barbarian / Shaman / Sorcerer
- Paladin / Dragon Disciple
- Fighter / Sorcerer
- Stalker / Talos
etc, total freedom.

These combinations are not necessarily native engine multiclasses. Many are achieved through a combination of native classes, scripted kit overlays, innate abilities, and custom progression systems.

## Supported Games

- Baldur's Gate: Enhanced Edition (BGEE)
- Baldur's Gate: Siege of Dragonspear (SoD)
- Baldur's Gate II: Enhanced Edition (BG2EE)
- Enhanced Edition Trilogy (EET)

Some optional components are game-specific and will only be available when the required game or resources are detected.

## Mod Compatibility

The mod has been tested with vanilla gameplay and with the following modifications, both individually and in combination:

- IWDification
- Sword Coast Stratagems (SCS)
- Rogue Rebalancing (RR)
- The Tweaks Anthology (CDTweaks)

### Important Installation Order

For installations using both IWDification and Sword Coast Stratagems, the following installation procedure is recommended:

1. Install your other modifications.
2. Install Gel87 – Fully Adjustable Characters.
3. Reinstall IWDification.
4. Reinstall Sword Coast Stratagems.

This is necessary to avoid a known projectile-related crash involving the way IWDification manually adds the projectile for Mordenkainen's Force Missiles.

Compatibility with every possible mod combination cannot be guaranteed.

## Installation

1. Download the latest version from the GitHub repository or Releases section.
2. Extract the archive into your Baldur's Gate game directory.
3. Run `setup-GelThiefKitChange.exe`.
4. Select the components you wish to install.
5. Follow the WeiDU installation instructions.

The mod consists of multiple optional components, allowing you to choose which gameplay changes and additional features you want.

## Core Systems

The mod is primarily controlled through in-game dialogue menus. Additional custom kits can also be selected during character creation.

There are four main systems:

| Resource | Function |
|---|---|
| `GelNDia.CRE/BCS/DLG` | Kit Changer |
| `GelTDia.CRE/BCS/DLG` | Potion of Customization |
| `GelSDia.CRE/BCS/DLG` | Sorcerer Spellcasting System |
| `GelKitP.BCS` | Character Progression and Feature Management |

### 1. Kit Changer – GelNDia

The Kit Changer is summoned through the character's CLAB table and provides access to an in-game dialogue menu for managing classes and kits.

Available features include:

- Change your current kit.
- Add a kit as a scripted overlay.
- Dual-class into a kit.
- Dual-class into a kit while retaining the original kit as an overlay.
- Stack multiple kits as overlays.
- Select additional custom kits.
- Access additional class-specific features.

Kit overlays allow characters to gain scripted kit abilities and progression without necessarily replacing their native class or kit.

This makes it possible to combine features from multiple kits and create characters that would otherwise be impossible within the original class system.

### 2. Potion of Customization – GelTDia

The Potion of Customization provides an in-game dialogue menu for adjusting various character features.

Depending on the installed components, available options include:

- Character statistic adjustments.
- Weapon proficiency adjustments.
- Additional class and kit features.
- Custom abilities. Both single abilities and level scaled packages.
- Teleportation abilities.
- Scaling Werewolf transformations.
- Additional character customization options.

The potion provides access to customization features without requiring external save-game editors.

### 3. Sorcerer Spellcasting System – GelSDia

The Sorcerer system allows spontaneous arcane spellcasting to be added to other character classes.

Unlike simply granting individual innate spells with independent daily uses, this system simulates Sorcerer-style spellcasting through shared spell pools for each spell level.

Features include:

- Spontaneous arcane spellcasting.
- Selection of known spells through dialogue.
- Shared daily spell pools for each spell level.
- Scripted management of available spell casts.
- Restoration of spell casts after resting.
- Spell progression and caster-level scaling.
- Sorcerer High-Level Abilities.
- Support for unconventional class combinations.

This allows characters to retain their original class features while gaining an additional spontaneous arcane spellcasting system.

Examples include Monk/Sorcerer, Shaman/Sorcerer, Fighter/Sorcerer, and Paladin/Dragon Disciple.

### 4. Character Progression – GelKitP.BCS

`GelKitP.BCS` is the central progression and feature management script.

It is used as an override script for Player1 and can also be incorporated into NPC override scripts.

The script manages features such as:

- Scripted kit progression.
- Level-dependent ability distribution.
- Kit overlay abilities.
- Multiclass and dual-class progression.
- Sorcerer spell pool management.
- Scaling shapeshifting abilities.
- Additional character features.

Local variables are used to track progression and prevent abilities from being granted repeatedly.

This system allows multiple class and kit features to coexist beyond the limitations of the native class system.

## Additional Optional Components

The mod also includes various optional gameplay modifications, including:

- Custom items and item upgrades.
- Additional Cromwell upgrade recipes.
- Item usability adjustments.
- Weapon and backstab adjustments.
- Spell modifications.
- Additional class abilities.
- Expanded shapeshifting options.
- Compatibility adjustments for selected third-party mods.

These components can be installed separately according to personal preference.

## Game Balance

This mod is intentionally designed around character freedom rather than strict adherence to the original class balance.

Some combinations can become extremely powerful, particularly when combining multiple kit overlays, spontaneous spellcasting, divine magic, and shapeshifting.

Players are encouraged to select features that suit their preferred difficulty and playstyle.

The mod can be particularly interesting for solo runs, unconventional character builds, and challenging gameplay with Sword Coast Stratagems or Legacy of Bhaal difficulty.

## Development

The mod is an ongoing personal project. Additional features, compatibility improvements, and bug fixes may be introduced over time.

Bug reports, feedback, and suggestions are welcome through the GitHub Issues section.

When reporting an issue, please include:

- Game version.
- Installed mod components.
- Relevant entries from `WeiDU.log`.
- A description of the issue.
- Relevant DEBUG files, if available.

## License

Original code and content created by Gel87 are licensed under the GNU General Public License v3.0 (GPL-3.0).

Baldur's Gate game assets and third-party resources remain the property of their respective copyright holders and are subject to their original licenses and permissions.

This is an unofficial, fan-made modification.

## Author

Created and developed by **Gel87**.

Enjoy experimenting with new character combinations and breaking the traditional boundaries of Baldur's Gate's class system!
