This page covers the process of how ***I*** was able to create emote animations and put them in the game. Your mileage may vary.

This page also comes with the disclaimer that I am not a professional at Unity, nor have I done any 3D animation outside of these PEAK mods.

## Creating animations in the Unity editor

1. Follow the steps [here](https://peak.modding-community.com/content-creation/ripping-peak/) to rip PEAK into a editable Unity project.
2. Open the exported project
3. Create a new Basic (Built-in) scene
    - I also recommend adding a plane (`GameObject` -> `3D Object` -> `Plane`) into the scene to give you a spatial reference
4. In the scene hierarchy, expand the `Character_0` object and toggle off visibility for things like the Chicken, Sash, SFX, Misc, VFX, Voice, and one of either the shorts or skirt.
    
    <img width="1041" height="623" alt="add_character0_to_scene" src="https://github.com/user-attachments/assets/f9f07b2e-7997-40b5-922d-67ed2b4f3549" />
    <img width="847" height="644" alt="toggle_visibility" src="https://github.com/user-attachments/assets/479037a0-eef3-44e2-97fa-1012a19f8bbb" />


5. Create a new Animation Clip asset (`Create` -> `Animation` -> `Animation Clip`)
    - For our purposes, I'll call this "Custom_Emote"

    <img width="880" height="867" alt="create_animation_clip" src="https://github.com/user-attachments/assets/d8965ae0-fe34-4694-ae85-f7d7bbc2bd22" />

6. Click over from the `Scene` tab to the `Animator` tab.
    
    <img width="1579" height="758" alt="animator_tab" src="https://github.com/user-attachments/assets/fd68ba2b-1391-45aa-8126-9755f4cdc29d" />

7. Find an animation state that corresponds to an emote, like `A_Scout_Emote_Dance2`. Click on it.
8. Now, in the inspector pane on the right-hand side, replace the animation state's `Motion` data with your custom animation clip. You can either drag your asset and drop it, or click the target icon and select from the list.
    
    <img width="1442" height="1067" alt="replace_motion" src="https://github.com/user-attachments/assets/44fa43d9-6e7f-4430-9df5-845c869ea89d" />

9. Toggle back to the `Scene` tab
10. Double-click on your custom emote asset to edit it. This should open an empty Animation window.
    
    <img width="1442" height="1025" alt="open_animation_window" src="https://github.com/user-attachments/assets/ac1e0e91-f060-4f6a-8ad2-8cc6c289a459" />

11. Now, in the scene hierarchy, select the `Scout` object. This should populate the Animation window with the Scout's animation states.

    <img width="1432" height="1017" alt="click_on_scout" src="https://github.com/user-attachments/assets/58c8526d-fb38-423d-a200-41168b7e1d7b" />

12. In the Animation window, click the dropdown and select your custom animation clip from the list
    - All the vanilla animations start with `A_`, so you'll probably have to scroll to the bottom of the list to find it.

    <img width="910" height="596" alt="open_animation_list_dropdown" src="https://github.com/user-attachments/assets/ce07e5f5-d8da-4f45-a846-8e5b038012b5" />
    <img width="909" height="603" alt="select_custom_emote_from_dropdown" src="https://github.com/user-attachments/assets/f1c0c24f-0e9e-4dd3-8dcd-f35146ac13cf" />


13. Either add the elements you want to animate manually from the list, or (MUCH faster) open another emote from the dropdown, then copy and paste everything into yours. 

    <img width="730" height="333" alt="add_properties" src="https://github.com/user-attachments/assets/966e214e-53e4-4c63-a3b7-490100156f0f" />
    <img width="1137" height="770" alt="copy_animation_from_other_emote" src="https://github.com/user-attachments/assets/6b0fca29-ca18-4787-865c-9a9b097bfaaa" />

14. Keyframe the animation you want onto the Scout's corresponding armature bones/anchors
    - I don't have *nearly* the expertise nor patience required to make a tutorial on how to do animation, especially with Unity's editor. I'm sure you can find tutorials on that elsewhere.
    - Keyframe animation like this is painstaking. It took me a few hours to manually recreate the Fortnite Default Dance keyframe-by-keyframe using a slow-motion video as reference. 

15. Preview your animation with the "play" button.

    <img width="800" height="450" alt="preview" src="https://github.com/user-attachments/assets/c21d3cc8-ad03-4f11-a413-10211988249c" />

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

    <img width="675" height="393" alt="select_bundle" src="https://github.com/user-attachments/assets/7b1d9269-ed65-435a-ab22-f0ce6795fe3a" />

5. Now is also a good time to put a PNG icon in the same asset bundle. 

    <img width="687" height="428" alt="put_icon_in_bundle" src="https://github.com/user-attachments/assets/2b709ba9-2586-4613-a558-08e12aca1f18" />

6. Create a new folder at the top of your Assets directory called "AssetBundles"
7. Click (from the top navigation menu) `Assets` -> `Build AssetBundles` and wait a minute

    <img width="420" height="695" alt="build_assetbundles_button" src="https://github.com/user-attachments/assets/1918bd67-3d91-4c4c-bfd1-ca3cdc485e9e" />

8. Now you should see bundles in your AssetBundles folder

    <img width="601" height="173" alt="asset_bundles" src="https://github.com/user-attachments/assets/bccd134a-ba5f-41d2-acb3-e80ebb8156ad" />

9. Open up your bundle's `.manifest` file and verify that it contains the assets you want:
    ```
    ...
    Assets:
    - Assets/Fortnite_Default_Dance.anim
    - Assets/default_dance_icon.png
    ...
    ```