Resizes the `Bounds` of `Skinned Mesh Renderers`, to a bigger/_Looser_ size, or to their _Exact_ size.

Can solve issues with clothes/meshes disappearing when viewed from certain angles (angles where the mesh's `Bound` ends up off-screen).

If the `Skinned Mesh Renderer` has a modified `Bound`, this tool can restore/calculate its original size, not needing the original `FBX` to do so. (Very proud of this one, a lot of math and iterations went into discovering this by myself).

## How to use

1. Open its window from the menu `FACS Utils/Miscellaneous/Better Avatar Bounds`.
2. Put the avatar's root `GameObject` into the object selector and press _Scan!_.
3. Select the `Skinned Mesh Renderers` you want to edit.
4.
    - Press _Exact Bounds_ to generate the appropiated and smallest `Bound` for each `Skinned Mesh Renderer`.
    - Press _Loose Bounds_ to generate a new bigger `Bound` for all `Skinned Mesh Renderers`. Use the _Loose Multiplier_ to make it a bit bigger if you want (x1 englobes all meshes already, but is still "tight").

## Extra tips and notes

- You can select `Prefabs` or unpacked `GameObjects`, from a `Scene` or Project folder.
- The tool provides 2 types of visualizations so you can locate the meshes more easily: [_List View_](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#list-view) and [_Hierarchy View_](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#hierarchy-view).
