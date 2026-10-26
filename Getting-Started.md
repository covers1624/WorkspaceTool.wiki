## Setting it up
To get started, create a folder _somewhere_, this will be your workspace you open with Intellij. For me I use the Minecraft Version. `1.20.1`, `26.1`, `26.x` for example.

Your workspace will generally be structured like so, you may use folders to logically group your mods, or you may place them direcly in the workspace folder. It is recommended that these are seperate git clones or worktrees, for each of your mods.
```
<your workspace>
├── .idea/
├── .wstool/
├── <Group 1>/
│   ├── <Mod 1>/
│   └── <Mod 2>/
├── <Group 2>/
│   ├── <Mod 3>/
│   └── <Mod 4>/
├── <Mod 5>/
├── <Neo/Forge>/ - Managed by WorkspaceTool
├── workspace.yml
└── wt-wrapper-5.0.x.x.jar
```

## Installation
 download the latest available version of the wstool wrapper jar [here](https://maven.covers1624.net/service/rest/repository/browse/maven-hosted/net/covers1624/WorkspaceTool/wt-wrapper/). 

Workspace tool runs as a dynamically updated application, the wrapper serves as a bootstrapper, downloads the latest version if one is available, and automatically finds a compatible JRE on your system to use, or if one is missing will download an Eclipse Temurin build to use.

You do not need to regularly update the wrapper, all `0.5.x.x` wrappers are capable of updating and launching Workspace Tool.

You will run WorkspaceTool from the command line, or via the Terminal window in Intellij, `java -jar wt-wrapper-0.5.x.x.jar`, it will read the current working directory as your workspace, attempting to find a `workspace.yml`.

## Your initial `workspace.yml`

WorkspaceTool configures your wrokspace via a `workspace.yml` in the root of your workspace, this is where you will declare what folders are to be included as mods, what run configurations you wish to have, what Neo/Forge commit to use.

```yml
# The frameworks to configure, Currently only a _single_ framework may be used at a time.
frameworks:
  - type: 'neoforge:1.21.10'                           # Framework types may support multiple Neo versions!
    path: 'NeoForge'                                   # Optional
    url:  'https://github.com/neoforged/NeoForge'      # Optional, you may declare a different repo, or a PR.
    branch: '1.21.x'                                   # The _local_ branch name to use, this does not effect what gets cloned.
    commit: '6cb49467014c294e6cd6adae618d516a27c17cb5' # The specific NeoForge commit you wish to use.
    parchment: '1.21.11-2025.12.20'                    # Optional, if you wish to see parchment names and javadoc.


# The modules to import. Your mods. This supports a limited set of glob syntax.
modules:
 - 'Group 1/**'
 - 'Group 2/**'
 - 'Mod 5'

workspace:
  type: 'intellij' # Currently only Intellij is supported.
  # libraryLinkingMode: 'USE_HARD_LINKS' # Optional, See Advanced Configuration.
  compilerHeapMemory: 2048 # Kinda Optional. Intellij by default uses quite a small amount of heap for the compiler, this can sometimes not be enough, depends on the workspace size.
  runs:
    # ... See the Configuring Runs wiki section.
```
