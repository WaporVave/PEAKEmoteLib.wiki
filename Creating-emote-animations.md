This page covers the process of how ***I*** was able to create emote animations and put them in the game. Your mileage may vary.

This page also comes with the disclaimer that I am not a professional at Unity, nor have I done any 3D animation outside of these PEAK mods.

## Creating animations in the Unity editor

1. Follow the steps [here](https://peak.modding-community.com/content-creation/ripping-peak/) to rip PEAK into a editable Unity project.
2. Open the exported project
3. Create a new Basic (Built-in) scene
    - I also recommend adding a plane (`GameObject` -> `3D Object` -> `Plane`) into the scene to give you a spatial reference
4. In the scene hierarchy, expand the `Character_0` object and toggle off visibility for things like the Chicken, Sash, SFX, Misc, VFX, Voice, and one of either the shorts or skirt.
5. Create a new Animation Clip asset (`Create` -> `Animation` -> `Animation Clip`)
    - For our purposes, I'll call this "Custom_Emote"
6. Click over from the `Scene` tab to the `Animator` tab.
7. Find an animation state that corresponds to an emote, like `A_Scout_Emote_Dance2`. Click on it.
8. Now, in the inspector pane on the right-hand side, replace the animation state's `Motion` data with your custom animation clip. You can either drag your asset and drop it, or click the target icon and select from the list.
9. Toggle back to the `Scene` tab
10. Double-click on your custom emote asset to edit it. This should open an empty Animation window.
11. Now, in the scene hierarchy, select the `Scout` object. This should populate the Animation window with the Scout's animation states.
12. In the Animation window, click the dropdown and select your custom animation clip from the list
    - All the vanilla animations start with `A_`, so you'll probably have to scroll to the bottom of the list to find it.
13. Either add the elements you want to animate manually from the list, or (MUCH faster) open another emote from the dropdown, then copy and paste everything into yours. 
14. Keyframe the animation you want onto the Scout's corresponding armature bones/anchors
    - I don't have *nearly* the expertise nor patience required to make a tutorial on how to do animation, especially with Unity's editor. I'm sure you can find tutorials on that elsewhere.
    - Keyframe animation like this is painstaking. It took me a few hours to manually recreate the Fortnite Default Dance keyframe-by-keyframe using a slow-motion video as reference. 
15. Preview your animation with the "play" button.

## Exporting animation in an asset bundle

1. To avoid annoying compilation issues and whatnot, I usually just create a new, blank Unity project, then copy my AnimationClip asset(s) over to that fresh project.
2. Create a new MonoBehaviour script in your project's assets called `AssetBundleCreator.cs`. Copy this script (from [the Unity docs](https://docs.unity3d.com/540/Documentation/Manual/BuildingAssetBundles.html)) into it:
    ```c#
    #if UNITY_EDITOR
    using UnityEditor;
    
    public class CreateAssetBundles
    {
        [MenuItem ("Assets/Build AssetBundles")]
        static void BuildAllAssetBundles ()
        {
            BuildPipeline.BuildAssetBundles ("Assets/AssetBundles", BuildAssetBundleOptions.None, BuildTarget.StandaloneWindows64);
        }
    }
    #endif
    ```
3. When you click back into the editor window, you should notice that it's recompiling the project. 
4. Select your AnimationClip asset from the browser. In the right-hand Inspector pane, look all the way at the bottom where it says `AssetBundle`. Expand the dropdown and click `New...`. Enter a name of your choice, like "custom_emote_bundle" (but use something more specific). 
5. Now is also a good time to put a PNG icon in the same asset bundle. 
6. Create a new folder at the top of your Assets directory called "AssetBundles"
7. Click (from the top navigation menu) `Assets` -> `Build AssetBundles` and wait a minute
8. Now you should see bundles in your AssetBundles folder
9. Open up your bundle's `.manifest` file and verify that it contains the assets you want:
    ```
    ...
    Assets:
    - Assets/Fortnite_Default_Dance.anim
    - Assets/default_dance_icon.png
    ...
    ```