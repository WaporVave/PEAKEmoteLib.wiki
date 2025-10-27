> [!IMPORTANT]
> If you haven't already, first [create a project](https://peakmodding.github.io/creating-a-mod/creating-a-project/) and see [Adding PEAKEmoteLib as a dependency](https://github.com/WaporVave/PEAKEmoteLib/wiki/Adding-PEAKEmoteLib-as-a-dependency).

The basics of registering new emotes to the selection wheel are designed to be relatively simple. You'll need a few things before proceeding, though:

1. Access to a Unity `AnimationClip` object. The most straightforward way of loading your own custom animations into the game at runtime is with a [Unity asset bundle](https://docs.unity3d.com/540/Documentation/Manual/BuildingAssetBundles.html).
2. (Optional) An image that represents the animation, in the form of either a `Texture2D` or `Sprite` object, to be used as the icon on the in-game emote wheel. Again, the best way to load this into your plugin is with an asset bundle. 
    - High resolution isn't really needed here. Usually, about 256x256 PNG with a transparent background is good enough. I recommend leaving a healthy margin of empty space around the edges. 
    - If an icon is not provided, the wheel slice for your emote will still work, but will be blank.
3. (Optional) Localized text for the name of your emote, as it will appear on the emote wheel UI. At the time of writing, [DeepL](https://www.deepl.com/en/translator) supports all of the languages supported by the base game, and usually provides decent translations.
    - If localized text for a given language isn't provided, players with that game language active will see your emote listed in the format `Loc: PEAKEmoteLib_Your_Emote_Name`.

## Loading assets from a bundle

Loading Unity assets, in this case an `AnimationClip` and `Texture2D` (.png image), assumes that the bundle file is available to your plugin at runtime. For example, if your bundle is located alongside your mod's `.dll` assembly, you can load it with:

```c#
using System.Reflection;
using UnityEngine;

AssetBundle assetBundle = AssetBundle.LoadFromFile(Path.Combine(Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location), "name_of_your_bundle_file"));
```

After you've loaded the `AssetBundle` object, you can load your game assets from it:

```c#
AnimationClip myAwesomeEmoteClip = assetBundle.LoadAsset<AnimationClip>("Assets/My_Awesome_Emote_Clip.anim");
Texture2D iconTexture = assetBundle.LoadAsset<Texture2D>("Assets/my_awesome_icon.png");
```

> [!WARNING]
> Don't forget to include your asset bundle(s) when you package up your mod for Thunderstore! The easiest way to do this is by putting it alongside your `.dll` file(s) in the `plugins/` directory. For more information about the format of your mod's `.zip` file, see [https://github.com/ebkr/r2modmanPlus/wiki/Structuring-your-Thunderstore-package](https://github.com/ebkr/r2modmanPlus/wiki/Structuring-your-Thunderstore-package).

## Creating an `Emote` object

Your emote will be represented by an `Emote` object. The basic constructors for an `Emote` look like this:

```c#
Emote myEmote = new Emote(
  string name,                 // A unique camel_case name to identify your emote
  AnimationClip animationClip, // The Unity AnimationClip with your animation data for the Scout model
  Texture2D iconTexture,       // A square-ish icon to represent your emote on the wheel
  [Emote.EmoteType type],      // (Optional) Defaults to Emote.EmoteType.Vanilla
  [bool disableIK]             // (Optional) Disable the scout's IK footing during the emote. Defaults to false.
);
```

**OR**, to create an `Emote` directly with a Sprite or with an empty icon...

```c#
Emote myEmote = new Emote(
  string name,                 // A unique camel_case name to identify your emote
  AnimationClip animationClip, // The Unity AnimationClip with your animation data for the Scout model
  Sprite? icon,                // (Optional) A sprite to represent your emote on the wheel. Defaults to `null` for an empty icon.
  [Emote.EmoteType type],      // (Optional) Defaults to Emote.EmoteType.Vanilla
  [bool disableIK]             // (Optional) Disable the scout's IK footing during the emote. Defaults to false.
);
```

### Emote name

You'll need to choose a reference name for your emote. Your name should generally follow the format:

`YourName_YourEmoteNameHere`

For example: `WaporVave_FortniteDefaultDance`

Note that **emote names must be _globally_ unique**, so it's good practice to include a unique identifier, like your username, as a prefix!

### Emote type

There are currently two different types of emotes:

- `Emote.EmoteType.Vanilla`: Like the vanilla animations (e.g., thumbs up), these are short or static animation clips that loop repeatedly until a set time elapses (5 seconds by default).
- `Emote.EmoteType.OneShot`: The animation clip will be played one time, then the emote will stop. Useful for longer or more detailed animations.

### Disable IK

This option attempts to override the Scout's [IK (Inverse Kinematics)](https://docs.unity3d.com/6000.2/Documentation/Manual/InverseKinematics.html) rigging for the duration of the emote.

### Full example

```c#
Emote myAwesomeEmote = new Emote(
  "YourUserame_YourEmoteName", 
  myAwesomeEmoteClip, 
  iconTexture, 
  type: Emote.EmoteType.Vanilla, 
  disableIK: false
);
```

## Adding display text for your emote

After you create an `Emote` object, you'll want to add some user-friendly, localized text for its name. This is what will show up on the in-game UI when your emote is hovered over.

This is accomplished through the member function `Emote.AddLocalization(string text, LocalizedText.Language language)`. This function should be called once for each language you're willing to support.

For example,
```
myAwesomeEmote.AddLocalization("My Awesome Emote", LocalizedText.Language.English);
myAwesomeEmote.AddLocalization("Mein fantastisches Emote", LocalizedText.Language.German);
```

## Registering your emote

PEAKEmoteLib provides extensions to the `BaseUnityPlugin` class that allow you to register a new emote directly from your `Plugin` class's `Awake()` function. To register an `Emote` object, for example:

```c#
public partial class Plugin : BaseUnityPlugin
{
  private void Awake()
  {
    // ...
    Emote myAwesomeEmote = new Emote(...);

    this.RegisterEmote(myAwesomeEmote);
  }
}
```

# Full sample `Plugin.cs`
```c#
using System.IO;
using System.Reflection;
using BepInEx;
using BepInEx.Logging;
using UnityEngine;
using PEAKEmoteLib;

namespace FortniteDefaultDanceEmote;

[BepInDependency(PEAKEmoteLib.Plugin.Id)]
[BepInAutoPlugin]
public partial class Plugin : BaseUnityPlugin
{
    internal static ManualLogSource Log { get; private set; } = null!;

    private void Awake()
    {

        Log = Logger;

        AssetBundle assetBundle = AssetBundle.LoadFromFile(Path.Combine(Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location), "fortnite_default_dance_bundle"));

        AnimationClip defaultDanceClip = assetBundle.LoadAsset<AnimationClip>("Assets/Fortnite_Default_Dance.anim");
        Texture2D iconTexture = assetBundle.LoadAsset<Texture2D>("Assets/default_dance_icon.png");

        Emote fortniteEmote = new Emote("WaporVave_FortniteDefaultDance", defaultDanceClip, iconTexture, type: Emote.EmoteType.OneShot, disableIK: true);
        fortniteEmote.AddLocalization("Fortnite Default Dance", LocalizedText.Language.English);

        this.RegisterEmote(fortniteEmote);

        Log.LogInfo($"Plugin {Name} is loaded!");
    }
}
```