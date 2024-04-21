Helps you copy/transfer `Mesh Renderer` (and `Skinned Mesh Renderer`) settings between two `GameObjects` and their children, without copying the mesh assets.

Main use case: when you have an avatar's FBX in Unity, you tweaked its Blendshape values / mesh Bounds / assigned Materials / some other `Mesh Renderer` settings, then wanted to edit the FBX a bit (in Blender for example), and after importing the new FBX to Unity (keeping the old one) you need to copy all settings back.

## How to use

1. Open its window from the menu `FACS Utils/Copy/Copy Mesh Settings`.
2. Put the root `GameObject` of what you want to copy from, into the _Copy From_ object selector, and press _Scan!_.
3. Put the root `GameObject` of what you want to receive the copying, into the _Copy To_ object selector.
4. Use the checkboxes to select what `Components` to copy.
5. When ready, press the _Copy!_ button.


## Extra tips and notes

- You can select `Prefabs` or unpacked `GameObjects`, from `Scene` or Project folders, to copy From and To.
- Keep in mind that the copying process looks for matching `GameObject` _Names_ between both hierarchies.
  - If you renamed a mesh in the new FBX, make a duplicate of the old model and rename the corresponding `Mesh Renderer`/`GameObject` so it matches the new model.
- The tool doesn't copy `Materials` that come from FBX's, only from standalone `Material` assets. Also it keeps the same `Material` order as in the _Copy From_ `Mesh Renderers`.
- The tool provides 2 types of visualizations so you can locate the Components to copy more easily: [_List View_](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#list-view) and [_Hierarchy View_](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#hierarchy-view).
