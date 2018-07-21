nexus:

1. Create your mod DLL. It doesn't have to reference anything in QModManager or any of its DLLs.
2. Create a file named "mod.json" with the following format:
```
{
  "Id": "<ModName>",
  "DisplayName": "...",
  "Author": "...",
  "Version": "1.0.0",
  "Enable": true,
  "AssemblyName": "<ModName>.dll",
  "EntryMethod": "<Your.Entry.Point>",
  "Config": {
    ...
  }
}﻿
```
Where <ModName> is the name of your mod and your DLL. Feel free to fill out the author, version, etc.
3. Run the game