Helps you optimize meshes used in your avatar's `Skinned Mesh Renderers`, by applying and removing _blendshapes_, and by removing unneeded _internal bone references_.

The selected avatar `GameObject`/`Prefab`/`FBX` is cloned into a new `Prefab asset`, with the new `Mesh` files embedded as sub-assets.

The tool doesn't delete bones/`GameObjects` from the hierarchy, only removes the dependencies that `Mesh` assets and `Skinned Mesh Renderers` have on some of them.

For applying _internal bone reference_ optimization to every imported `Model asset` (.fbx, .blend, etc) automatically, check [Optimized Model Import](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#optimized-model-import).

## How to use

1. Open its window from the menu `FACS Utils/Avatar Tools/Skinned Mesh Optimizer`.
2. Put the root `GameObject` into the object selector, and press _Scan!_.
3. Select what blendshapes you want to apply and remove from the meshes.
4. When ready, press the _Run!_ button. The resulting `Prefab` is saved at `Assets/FACS Optimized Meshes/`.

## Optimizing Blendshapes

After scanning the selected `GameObject`, if any mesh has _blendshapes_, you'll get 2 foldout menus:

### - Available BlendShapes to Remove, by Mesh

Lists evey mesh found with its _blendshapes_. If a mesh didn't have _blendshapes_ it won't show up here, but will still get the _internal bone reference_ optimization.

To apply and delete _blendshapes_, you have to toggle them ON here. If you can't input a weight to apply to a _blendshape_, means that its "empty" and it doesn't actually control anything in the mesh (safe to remove).

To the right of every mesh, and at the bottom of this menu, are buttons to select _All/None_ blendshapes, or to select _Empties Only_.

Empty _blendshapes_ are automatically toggled for removal after Scanning the selected `GameObject`.

### - Keep BlendShapes from Animation Sources

This menu is only for deselecting _blendshapes_ previously selected in the first menu, by scanning Animations and finding _blendshapes_ in usage.

You can use the _Auto Detect_ buttom to fill out the list with `Animation Sources` present in the avatar. Else, you should manually input Roots where animations are played, and their respective animation sources (`Animation Clips`, `Animator Controllers` and `Animator Override Controllers`).

When ready, press the _Deselect Blendshapes_ button. You have to press it; _blendshapes_ won't be deselected automatically.

## Extra tips and notes

- You can select `Prefabs`, `FBX`, or unpacked `GameObjects`, from `Scene` or Project folders.

- I recommend optimizing all _internal bone references_, so other tools like **Copy Components** can do a better job calculating Component Dependencies. Also optimized meshes should have better performance (need to benchmark this hehe).
