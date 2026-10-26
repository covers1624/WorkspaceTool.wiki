## NeoForge
NeoForge is the primiary framework supported by WorkspaceTool.

Each framework generally supports multiple versions. 

When creating a workspace for a particular minecraft version, always select the highest available version that is _less_ than or equal the current version you are using. For example, `1.21.2` or `1.21.3` you would pick `1.21.1`.

The following NeoForge frameworks exist:
- `neoforge:1.21`, `neoforge:1.21.1` - NeoForge for Minecraft `1.21` through to `1.21.3`
- `neoforge:1.21.4` - Neoforge for Minecraft `1.21.4` through to `1.21.9`
- `neoforge:1.21.10` - NeoForge for Minecraft `1.21.10` _and above_.


## What about 26.x??
Use `neoforge:1.21.10` as the framework.

## Legacy versions

WorkspaceTool 0.5 has incredibly limited support for legacy versions. This may be expanded in the future for preservation reasons, but will not be actively developed.

- `neoforge_legacy:1.20.1` - NeoForge and MinecraftForge for 1.20.1. This has NOT been tested on 1.20.4, it _may_ work. (Exists because KingLemming asked me to <3)

If you need support for older environments, back to 1.12.2, you may use WorkspaceTool 0.4, however, its an entirely different application, please speak to me on Discord if you want assistance with this.

NOTE: WorkspaceTool is able to import _any_ userdev mod, it is Not limited to the supported set of frameworks. You can directly import 1.7.10 ForgeGradle 2.3 projects into modern versions for porting.