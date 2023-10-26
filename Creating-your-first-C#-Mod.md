This is **NOT** a tutorial on C#

# Setup

It is recommended to use Visual Studio (Windows & Mac, free) or Rider (Windows, Mac & Linux, paid)
- Visual Studio at https://www.visualstudio.com/downloads
- Rider at https://www.jetbrains.com/rider

# Creating a new Project

## Visual Studio

STUB install guide here

## Rider

![image](https://github.com/pipliz/ColonySurvival/assets/24603524/4ee365ef-6475-4bc6-a281-a1325f92b703)

Go to `New Solution` -> Select `Class Library` in the `.Net/.Net Core` category -> Make sure you target `netstandard 2.0/2.1`

# Your first script

A simple starter script

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

// The namespace can be any! It's recommended to format it as YourName.ModName
namespace MyMods.ThisMod
{
    // This attribute declares this `Main` class is a mod and will be loaded when enabled
    [ModLoader.ModManager]
    public static class Main
    {
        // Your code here...
    }
}
```


