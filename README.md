# Wildlife Reimagined

![Wildlife Reimagined cover — actual pack model renders](wildlife-cover.jpg)

**A client-side animal overhaul for Minecraft Java 26.3.**

Bring a little more life into the blocky wilderness. Wildlife Reimagined redesigns 42 animal and animal-like mob types with bespoke pixel textures, more detailed 3D models and species-specific movement. It preserves the Minecraft aesthetic while drawing inspiration from real wildlife and medieval fantasy.

**[Explore the full photo gallery — all 42 animals](GALLERY.md)** · **[Download the resource pack](https://github.com/Corvin4233/wildlife-reimagined/releases/tag/v1.0.1)**

## Featured animals

| [![Wolf](animals/wolf.jpg)](animals/wolf.jpg) | [![Fox](animals/fox.jpg)](animals/fox.jpg) | [![Horse](animals/horse.jpg)](animals/horse.jpg) |
|:---:|:---:|:---:|
| **Wolf** | **Fox** | **Horse** |
| [![Bee](animals/bee.jpg)](animals/bee.jpg) | [![Parrot](animals/parrot.jpg)](animals/parrot.jpg) | [![Sniffer](animals/sniffer.jpg)](animals/sniffer.jpg) |
| **Bee** | **Parrot** | **Sniffer** |

All six images are renders of actual models from the resource pack. [View every animal and the real in-game photos](GALLERY.md).

## Download

Open the repository’s **Releases** section and download `Wildlife_Reimagined_v1.0.1.zip`. Keep the ZIP intact. No additional downloads are bundled with this resource pack.

| | |
|---|---|
| Version | v1.0.1 |
| Minecraft Java | 26.3 |
| Loader | Fabric (tested) |
| Required | Entity Model Features (EMF), Entity Texture Features (ETF) |
| Server | Client-side only; no server-side mod required |
| Shader support | Separate from the resource pack; see test limitations |

## Features

- 42 redesigned animals, including four undead mounts/animal variants, plus 32 baby model types.
- Species-specific geometry: fur, layered feathers, articulated wings, horns, tails, fins and shells.
- Natural coat variations using ETF, with stable individual texture assignments.
- Original supplementary EMF animations for breathing, ears, tails, limbs and other available species-specific states. Native movement and gameplay logic remain intact.
- New broad, natural-looking cow markings and Paint/Pinto-inspired horse markings in v1.0.1.
- Keeps blocks, items, GUI, villagers, illagers and other unrelated mobs untouched.

[Farm and woodland overview](gallery-1-farm-and-woodland.jpg) · [Wildlife and insects overview](gallery-2-wildlife.jpg) · [Aquatic and fantasy overview](gallery-3-aquatic-and-fantasy.jpg)

## All 42 included animal types

**Farm and woodland — 14:** Wolf, Fox, Cat, Ocelot, Sheep, Cow, Mooshroom, Pig, Horse, Donkey, Mule, Goat, Rabbit, Chicken.

**Wildlife and insects — 14:** Bee, Polar bear, Panda, Frog†, Tadpole†, Turtle, Dolphin, Axolotl, Parrot†, Bat†, Camel, Armadillo, Llama, Trader llama.

**Aquatic and fantasy — 14:** Cod†, Salmon†, Pufferfish†, Tropical fish†, Squid, Glow squid, Nautilus, Sniffer, Strider, Happy ghast (including ghastling), Skeleton horse, Zombie horse, Camel husk†, Zombie nautilus†.

† No separate baby model in Minecraft Java 26.3. The other 32 have a corresponding juvenile model. [Full English/German animal checklist](ANIMALS.md).

## Young animals and variants

![Young animals, part 1](gallery-4-young-animals.jpg)

![Young animals, part 2](gallery-5-young-animals.jpg)

[See the updated cow markings](gallery-6-cow-patterns.jpg) · [See the horse markings](gallery-7-horse-patterns.jpg)

## Actual in-game screenshots

The gallery above contains studio renders of the pack's models, not screenshots. The following images were captured in an actual Minecraft Java 26.3 test client with EMF/ETF and Wildlife Reimagined only, with default Minecraft environment textures and shaders disabled. The screenshots depict the released v1.0.1 assets.

![Foxes in game](ingame-fox.png)

[Chickens](ingame-chickens.png) · [Bees](ingame-bees.png) · [Parrots](ingame-parrots.png) · [Glow squid](ingame-glow-squid.png) · [Sniffers](ingame-sniffers.png) · [v1.0.1 in-game farm animal test montage](ingame-v1.0.1.jpg)

## Installation

1. Install Minecraft Java Edition 26.3 and the [Fabric Loader](https://fabricmc.net/use/installer/).
2. Install [Entity Model Features](https://modrinth.com/mod/entity-model-features/version/UUP6jAsn) and [Entity Texture Features](https://modrinth.com/mod/entitytexturefeatures/version/Zr5HBjAL), with the required [Fabric API](https://modrinth.com/mod/fabric-api/version/uim1dISX).
3. Open Options → Resource Packs → Open Pack Folder. Put the intact Wildlife ZIP in the folder.
4. Activate Wildlife. Place it above any competing animal packs, while keeping the original game resources below it. Remove or deactivate older versions of Wildlife.
5. Reload resources with F3+T if needed.

No additional animation pack or shader is required. No game files, dependency mods, shader packs, music or other resource packs are redistributed here.

## Testing and limitations

The v1.0 release was tested in a native Minecraft Java 26.3 Fabric client in two resource-pack configurations: all 42 animal categories, 140 observed specimen states per setup, no reported model/animation audit errors in those runs. The v1.0.1 update changes 12 texture files and the display version, leaving all other 1,123 ZIP entries byte-for-byte identical. The follow-up native test covered 70 horse coat/marking/age combinations and six cow biome/age states, with zero EMF animation exceptions or audit findings.

An additional clean-client v1.0.1 test with only the required Fabric dependencies and Wildlife active covered eight animal types and 30 observed states; 11 in-game screenshots were captured with no reported animation/model audit errors.

Not every possible behaviour or mod combination has been tested. The software OpenGL test renderer could not compile Photon Ultra, so shader compatibility and performance are not guaranteed. External multiplayer servers and newer Minecraft versions have not been independently verified. This pack does not change entity AI, hitboxes or server data.

- [Complete animal coverage](ANIMALS.md)
- [Compatibility and troubleshooting](COMPATIBILITY.md)
- [Release history](CHANGELOG.md)
- [Credits and AI disclosure](CREDITS.md)

## AI disclosure

This project was **primarily created with generative AI (ChatGPT)**. The project owner directed the concept, selected the visual style, reviewed previews, requested revisions and tested the resource pack in their game. AI produced the procedural pixel-art/texture generator, model and animation definitions, testing tools and documentation. The images marked “model previews” are renders of the actual generated model files, not imagined gameplay. In-game examples are genuine screenshots.

## Usage and feedback

The pack is free to download and use for personal, non-commercial Minecraft gameplay. See [Usage terms](USAGE.md). Suggestions and bug reports are welcome through the repository's Issues tracker. Tell us what animal, version and behaviour you would like to improve; please keep reports respectful.

## Contact

Publisher: **Corvin (Corvin4233)**. Contact: [corvin.wildlife@icloud.com](mailto:corvin.wildlife@icloud.com). Suggestions and bug reports are welcome via Issues.

## Disclaimer

**Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.** Minecraft is used only to identify the compatible game. All third-party products and marks belong to their respective owners.
