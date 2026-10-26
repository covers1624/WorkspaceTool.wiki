## Configuring the wrapper

You may adjust the version of WorkspaceTool used, or the Maven files are fetched from via `.wstool/wrapper.properties` in your workspace directory. 
```
artifact=net.covers1624.WorkspaceTool:core:0.5.+
mirror=https://proxy-maven.covers1624.net/
```

Set `artifact` to a specific build to pin it. 

Set `mirror` to an alternate mirror, as long as it has access to all the dependencies WorkspaceTool needs, see one of the json files published by the [core module](https://maven.covers1624.net/service/rest/repository/browse/maven-hosted/net/covers1624/WorkspaceTool/core/).

The wrapper will currently not load any build not signed by my gpg key `C4C9 FB12 B104 92F9 24CE  067B 2BB3 AE30 4B1F DE87`

## Changing the Workspace Tool system folder

By default this directory is `~/.wstool`, in your user directory. This can be changed with the `WSTOOL_SYS_FOLDER` environment variable.

WorkspaceTool stores various things here, any jdks it needs to provision, Minecraft assets, all libraries and installations of WorkspaceTool.


## Adjusting the library linking mode
By default, dependencies used by Neo/Forge and your mods will attempt to be hard-linked into your workspace, this can be changed via your `workspace.yml` file under the `workspace` section.

Set `libraryLinkingMode` to one of:
- `USE_HARD_LINKS` (the default), If your Gradle home folder, and your workspace directories are on the same file system, a hard-link will be created.
- `DISABLED` - No attempts will be made to link libraries into your workspace, all modules will directly use Gradle paths.
- `FORCE_BROKEN_SYMLINKS` (NOT recommended), If you wish to use symlinks. These are NOT recommended, and exist mostly for the test framework to make use of. They will not provide any protection against your Gradle cache expiring, and will probably not work on Windows.

Hard linking is highly recommended, this allows you to be protected from Gradle's cache expiry as opposed to directly storing a copy of the files.