In order to use PEAKEmoteLib to create and register custom emotes in a mod, we'll first need to pull it in as a dependency.

## Creating a project

If you haven't already, follow the guides on the community PEAK Modding Wiki for [initial setup](https://peakmodding.github.io/creating-a-mod/initial-setup/) and [creating a project](https://peakmodding.github.io/creating-a-mod/creating-a-project/).

## Adding the PEAKEmoteLib NuGet package

Because PEAKEmoteLib is a direct code-calling API, we'll need to pull it in as a .NET project dependency.

**In the same directory as our `.csproj` file** (usually `/src/YourModName/`), we can add the [PEAKEmoteLib NuGet package](https://www.nuget.org/packages/PEAKEmoteLib/0.1.0/):

```
dotnet add package PEAKEmoteLib
```

Now, open up your `.csproj` file. You should see a new block that looks like this:
```
<ItemGroup>
  <PackageReference Include="PEAKEmoteLib" Version="VERSION.NUMBER.HERE"/>
</ItemGroup>
```

Edit the `PackageReference` line to look like this:
```
<ItemGroup>
  <PackageReference Include="PEAKEmoteLib" Version="VERSION.NUMBER.HERE" Private="False"/>
</ItemGroup>
```

This tells .NET not to copy PEAKEmoteLib stuff to your output folder.

## BepInEx plugin

Next, we need to tell BepInEx that our mod depends on PEAKEmoteLib. This ensures that things all load in the correct order.

In our project's source file where the BepInEx plugin class is defined (usually `Plugin.cs`), we can add a `BepInDependency` attribute:

```c#
[BepInDependency(PEAKEmoteLib.Plugin.Id)]
[BepInAutoPlugin]
public partial class Plugin : BaseUnityPlugin
{ //...
```

For more detailed information, see [https://peakmodding.github.io/creating-a-mod/useful-bepinex-apis/#marking-dependencies](https://peakmodding.github.io/creating-a-mod/useful-bepinex-apis/#marking-dependencies)

## Thunderstore dependency

When you eventually [package and publish](https://peakmodding.github.io/creating-a-mod/packaging-and-publishing/) your mod on Thunderstore, you'll also need to remember to mark PEAKEmoteLib as a dependency there.

If you're using `tcli` to package your project, add the dependency string to the `[package.dependencies]` section of `thunderstore.toml`:
```
[package.dependencies]
WaporVave-PEAKEmoteLib = "VERSION.NUMBER.HERE"
```

You can find the latest version number on this project's [Thunderstore page](https://thunderstore.io/c/peak/p/WaporVave/PEAKEmoteLib/).

If you're packing manually, add this project's dependency string to your `manifest.json`. For example,
```
"dependencies": [
    "BepInEx-BepInExPack_PEAK-5.4.2403",
    "WaporVave-PEAKEmoteLib-VERSION.NUMBER.HERE"
  ],
```