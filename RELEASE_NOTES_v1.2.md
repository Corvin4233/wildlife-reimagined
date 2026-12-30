# Wildlife Reimagined v1.2 — a more natural wildlife update

This is a substantial visual and animation update that includes the improvements made after the public v1.0.2 release. Thank you to everyone who tests the pack and shares feedback. Small details make a big difference when animals move through the world.

## What's new

### More natural movement
- Reworked the walking cycle for horses, donkeys, mules, skeleton horses, zombie horses, llamas and trader llamas, including young animals.
- Walking cadence and stride length now follow the animal's movement. The hoof's grounded and swinging phases are handled separately to reduce sliding across the ground.
- Added a separate gallop for fast ridden horses and related adult animals, with longer strides, staggered footfalls and gradual speed-based transitions. The gallop only applies to adult ridden animals.
- Slightly lengthened the slow ridden stride cycle of the other equine models, while retaining the original faster gallop and unmounted walk.
- Refined the skeleton horse separately, with a longer stride, articulated upper and lower bones and an independent hoof hinge so the hoof stays flat during the planted phase. Both adult and young models are covered.
- Refined shoulder, hip, knee, hock and lower-leg profiles on horses, donkeys, mules and zombie horses, with continuous shapes and coat-matched details. The bodies have slightly fuller fur at the chest, flanks and hips to match the upper legs, without adding overlapping coat layers.
- Corrected the upper leg pivot on horses, donkeys, mules and zombie horses (including young animals). The shoulder and hip attachment now remains far steadier through a stride, while the hoof target, planted phase and cycle length are maintained.
- Matched saddle and armor movement to the corrected leg and body joints.
- Refined the upper leg attachment on horse-type animals to reduce visible gaps during movement while preserving the improved walking animation.
- Connected the mane from the forelock to the neck on adult and young horses, donkeys, mules and zombie horses.

### More realistic animal details
- Improved cow coat patches and horse markings, including smoother transitions across the back and rear.
- Gold-colored bells for tamed cats and wolves, independent of the dyed collar color.
- Closed visible gaps in wolf collars.
- Reworked Happy Ghast harness straps with buckles, holes and stitching.
- Improved attachment of fur tufts on goats, llamas, trader llamas and camels, including relevant young and undead variants.

### Redesigned armor
- Horse armor has sculpted, rounded plates, chainmail, textile underlayers, leather straps, buckles and fitted leg guards. Six materials, including dyeable leather.
- Added individually placed leather harness straps and fasteners to the horse armor plates, for more believable attachment and finer surface details.
- Added visible independent leather fasteners for both rear plates, with buckles and connections to the existing side straps. Their routes stay clear of the moving hind legs in the checked poses.
- The design also supports skeleton horses and zombie horses.
- Nautilus armor follows the rounded shell contour, with a subtle spiral motif integrated into more detailed metallic surfaces rather than a protruding 3D spiral. All five materials and relevant undead variants are included.
- Armor stays fitted to the animal and works alongside its saddle where supported.

## Bug fixes

- Fixed abrupt, unnatural patch transitions across cow and horse model faces.
- Corrected discolored belly areas on red and brown mooshrooms.
- Closed gaps in wolf collars and addressed detached-looking fur on goats, llamas and camels.
- Reduced foot sliding and improved stride cadence across the equine and llama families.
- Fixed the gap between horse-type forelock and neck mane, and refined the shoulder and hip connections during movement.
- Corrected misaligned armor on horses and Nautilus.
- Reworked the particularly rapid skeleton horse footfalls and leg articulation; refined the transitions at the horse family’s leg joints and reduced upper joint swing.
- Corrected potential intersections between rear armor strap geometry and moving hind legs; preserved armor clearance while refining body shape.
- Fixed small overlapping animated chicken wing-feather surfaces that could flicker.

## Compatibility and testing

- Minecraft Java Edition **26.3**, client-side resource pack.
- Tested with Fabric, Entity Model Features (EMF) and Entity Texture Features (ETF). Both EMF and ETF are required.
- The pack covers **42 animal types**, with young animals, variants and equipment where applicable.
- The animation update was checked in controlled in-game walk sequences, including a real mounted horse test. In the controlled comparison of 14 adult and young equine/llama models, measured relative hoof drift decreased by approximately 55%.
- The revised skeleton horse was checked using real walk and mounted sequences, including young animals; the measured ordinary walking cycle frequency decreased by around 40%, and fast ridden cycle frequency by around 33%.
- Additional model/texture validation and in-game checks were carried out. Shader performance, unusual terrain, and other mod combinations may differ. Please report any issue with your Minecraft version, mods and a screenshot or short clip if available.

## Installation

1. Download the release ZIP and keep it intact.
2. Put it into your Minecraft resourcepacks folder.
3. Remove or disable any older Wildlife Reimagined version and activate the new ZIP above other packs.
4. Make sure EMF and ETF are installed.

Wildlife Reimagined is an primarily AI-created, human-directed and play-tested project, free to use for personal gameplay. Suggestions and bug reports are welcome via GitHub Issues or **corvin.wildlife@icloud.com**.


## Download integrity

SHA-256: b533ff845ff005ac02e043a64c23cd6e54b3cc9f75c58e40a68980bc65cca3ff (7,343,850 bytes).
