## When porting, do I need to upgrade NeoForge/Gradle/Plugins before importing?
Nope! Absolutely optional! Infact, I highly recommend against it. I personally find it much easier to first just jump right into porting before having to think about updating Gradle, plugins, versions etc.

THE ONLY exception to this is mods you depend on, not included in the workspace, It may be nessesary to upgrade these dependencies in your project before importing in order to not reference mods for the wrong Minecraft version, or attempt to load them.

## How can I add additional mods for testing?
Just throw them in the `mods` folder in your configured run directory. Neo/Forge will just load them. Alternatively, you may add them as `runtimeOnly` dependencies in Gradle.

