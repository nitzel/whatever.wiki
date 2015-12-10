#Cloning & Opening the project

## Prerequisites
- Epic Games Launcher
  - Unreal Engine `v4.10.1` (newer may work, too)
- Visual Studio 2015 (e.g. community)
- Cloned project
- Copied `StarterContent` to `whatever/Content/StarterContent`

## Opening the project
1. Try opening the project file (`NotWhatever.uproject`)
  - If you get an error message, that some .dll is missing, say you want UE Editor to build it
2. If 1. failed
  - Righclick (`NotWhatever.uproject`) and select `Generate Visual Studio project files`
  - Open the Solution-file (`NotWhatever.sln`) with VS2015
  - Compile the two projects in the right (right click, build) with target `Development Editor, Win64`


***

#### Good Luck