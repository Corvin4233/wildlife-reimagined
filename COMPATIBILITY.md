# Compatibility

## Minecraft Java 26.3
Resource pack format 97.1. Tested with Fabric Loader 0.20.1, Fabric API 0.170.0+26.3, Entity Model Features 3.3.17 and Entity Texture Features 7.2.11. The pack itself contains only client-side assets, not a mod JAR.

No additional resource pack or shader is required. Place Wildlife above any other packs that modify the same animals, with Minecraft default resources at the bottom.

No OptiFine/OptiFabric alongside EMF. Shared horse armour textures remain supplied by the underlying resource pack/game; Wildlife adds its own relevant models and saddle textures.

The v1.0.2 full native regression covered all 42 animal types and 32 juvenile model types in 140 observed states. A targeted test used Iris 1.12.3, Sodium 0.9.4 and Distant Horizons 3.5.0 together with shaders disabled. The original full native tests used an isolated integrated server and software OpenGL. Photon Ultra failed to compile on that test graphics driver, not on an entity model; no shader/FPS guarantee is made. Multiplayer compatibility follows the client-only architecture, but an external server was not independently tested. Servers that override or enforce packs can change the result. Versions after Java 26.3 are not declared supported without further verification.

### Troubleshooting
- Check that the ZIP is activated above other animal packs and EMF/ETF are installed.
- Reload resources (F3+T).
- Reproduce in a separate creative world with only the required dependencies.
- If reporting a problem, provide game/EMF/ETF version, the affected animal and state, and a screenshot plus a relevant log excerpt, without account tokens or personal information.
- Deactivating Wildlife does not change world data.

### Deutsch
Die ZIP nicht entpacken. In den Ressourcenpaketordner legen, EMF und ETF installieren und Wildlife oberhalb konkurrierender Tierpacks aktivieren. Keine zusätzlichen Ressourcenpakete oder Shader erforderlich. Keine serverseitige Installation notwendig. Ab 26.4 noch nicht technisch geprüft. Bei Fehlern F3+T, dann in einer separaten Kreativwelt ohne andere Tierpacks testen.
