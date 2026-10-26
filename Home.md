Welcome to the WorkspaceTool wiki!

Workspace Tool is mostly a personal project, but others are free to use it and submit issues they encounter. If you have questions, I would prefer a DM on discord, or in the [ChickenBones Mods discord](https://discord.gg/9nr3qyC), otherwise you can open an issue if you would prefer.

## What is Workspace Tool?
Wstool provides the ability to stitch unmodifed Minecraft Mod 'Userdev' projects together along side Neo/Forge (NeoDev) in source form.

This provides you with a complete 'base edit' workspace, you are free to edit, format, alter vanilla and Neo/Forge code, these changes are obviously not shipped. But can provide very powerful debugging and reverse enginerring experience when working on complex features, new additions, or fixing bugs.

Your mods do not need to be altered, any mods which depend on eachother will have their Maven dependencies replaced with Module dependencies in the built workspace.

WorkspaceTool is able to import _any_ userdev Neo/Forge project into _any_ workspace. You DO NOT need to update Gradle or any mod development plugins in order to import for porting. Just update the Neo/Forge version you are targetting and think about Gradle after your mod is compiling. As long as your Gradle setup is functional for the old version, WorkspaceTool can import it.

## How??
Well, a lot of Gradle tooling black magic. Wstool effectively implements the same Gradle import features as Intellij, but probably more buggy and incomplete.

## Why not just use `includeBuild`??
To my knowledge, this would require altering every project added to the workspace, as well as neo. `includeBuild` also does not solve the issue of run configurations, interface injections, or access transformers. It would also be particulary difficult to expand this solution to multi-loader environments (which are a TODO item).