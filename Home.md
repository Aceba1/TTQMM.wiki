## How to create a mod for QModManager
### 1. Create a new project in Visual Studio
You must use ".NET Framework" with the target framework of 3.5

![](https://i.imgur.com/zePN1HY.png)

### 2. Write your code 
You can use [Harmony](https://github.com/pardeike/Harmony/wiki) to edit the assembly file at run-time

### 3. Build your project

### 4. Create your mod.json file
Format:
```
{
  "Id": "author.modid",
  "DisplayName": "Display name",
  "Author": "Author",
  "Version": "major.minor.build",
  "Enable": true,
  "AssemblyName": "dllname.dll",
  "EntryMethod": "namespace.class.method",
}﻿
```
Example:
```
{
  "Id": "alexejheroytb.examplemod",
  "DisplayName": "The best example mod so far!",
  "Author": "AlexejheroYTB",
  "Version": "1.2.3",
  "Enable": true,
  "AssemblyName": "ExampleMod.dll",
  "EntryMethod": "ExampleMod.Main.Patch",
}﻿
```

### 5. Put the dll and the json file in a folder

### 6. Put that folder in the QMods folder

### 7. Run the game