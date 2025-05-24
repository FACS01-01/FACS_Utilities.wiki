Helps you copy `Components` from a `GameObject` and all its children, to another `GameObject`.

There are no hardcoded `Components` in this tool, meaning you will be able to copy any built-in and custom script `Component` (`MonoBehaviour`) you need.

The tool copies data from the Component's `Serialized Fields`, permanent data that is stored in your Project assets and loaded back when the asset is used. It doesn't copy temporary data managed by the `Component`, though in the mayority of cases this won't cause problems.

## How to use

1. Open its window from the menu `FACS Utils/Copy/Copy Components`.
2. Put the root `GameObject` of what you want to copy from, into the _Copy From_ object selector, and press _Scan!_.
3. Put the root `GameObject` of what you want to receive the copying, into the _Copy To_ object selector.
4. Use the checkboxes to select what `Components` to copy.
5. When ready, press the _Copy!_ button.

## More functionalities

- You can automatically select other `Components` referenced by your current _Component selection_, with the button _Select Component Dependencies_. It will only add direct dependencies, so if you want to add "dependencies of dependencies" press the button multiple times, or enable _Recursive Selection_.
- When having _Copy From_ and _Copy To_ assigned, and at least one `Component` selected to be copied, a foldout menu with _Advanced Options_ will show up. Use them to filter your current _Component selection_. Available toggles are:
	- _Matching components Only_: won't add new `Components` to destination.
	- _Skip Matching components_: won't modify existing `Components` in destination.
	- _Matching paths Only_: won't add unmatching/missing `GameObjects` to destination, also skipping all children `Components`.
- _Advanced Options_ are used by the Copy Algorithm to skip `Components`, without modifying your current _Component selection_. If you prefer or want to apply the filters and deselect them/remove them from your _Component selection_, press the _Filter Selection_ button.

## Extra tips and notes

- You can select `Prefabs` or unpacked `GameObjects`, from `Scene` or Project folders, to copy From and To.
- If _Copy To_ is missing some child `GameObjects` necessary to place the selected `Components` from _Copy From_, they will be created and their `Transforms` copied too.
  - Newly created `GameObjects`, when coming from `Prefabs`, won't be linked back to them, ending up "unpacked".
- The `GameObject` `Tags` and `HideFlags` properties are not copied when _Copy From_ comes from an `AssetBundle` `Prefab`, loaded using **FACS LoadBundle**.
- If you are copying between `GameObjects` with pre-existing Children Hierarchies (instead of copying things into an empty `GameObject`), mind that the copying process looks for matching `GameObject` _Names_ between both hierarchies.
  - If you have avatars with different Armature/bone names, copying between them would keep both named bones instead of merging them, slightly breaking the avatar. In this cases, rename the required `GameObjects`/bones to get a matching hierarchy.
- If you are copying between characters/avatars, I recommend not copying the `Animator` in the avatar's root. It contains skeleton data that shouldn't be modified. Try use the avatar with more complete skeleton as your _Copy To_.
- If you are copying between characters/avatars, make sure to have the same Scale in each pair of `GameObjects`/`Transforms`, to avoid size mismatches on bones, meshes and `Component` behaviours.
- You can easily split/isolate a character's/avatar's meshes (for example), very clean with no unnecesary `GameObjects` or `Components`, by selecting a single or a group of `Skinned Mesh Renderers`, then _selecting all dependencies_, and copying to an empty `GameObject`.
- Careful while copying `Components` with "implicit dependencies". With this I mean Components that require other `Components`/`GameObjects` to work, that are not explicitly saved in any of the Component's `Serialized Fields`. _Select Component Dependencies_ would not detect them, so you will have to select them manually.
  - An example would be Dynamic Bones, that uses the chain of `GameObjects` under its root `Transform`.
  - Another example is `Particle System` component, that depends on a `Particle System Renderer` component located in the same `GameObject`.
- The tool provides 2 types of visualizations so you can locate the `Components` to copy more easily: [_List View_](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#list-view) and [_Hierarchy View_](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#hierarchy-view).
