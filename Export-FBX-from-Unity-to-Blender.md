Quick guide on how to generate an FBX file from a character/avatar, and import it on Blender.

## Required tools

### - Unity FBX Exporter

This Unity Package allows to generate FBX's.

Install it on your Unity Project through **Window/Package Manager**.

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/9053b60f-8efc-42be-93ef-5296630cd41e" height="400" title="Unity Package Manager Menu" />
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/6d533a44-4cd3-44ff-b43a-8165850b6edf" height="400" title="Unity Package Manager Window" /> 
</p>

### - Beter FBX Importer & Exporter

This Blender Addon is for importing FBX's into Blender with some extra post processing. It is a paid addon.

Install it on your Blender through **Edit/Preferences... > Add-ons**.

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/5a054119-add9-407d-a249-9813807377f1" height="400" title="Blender Preferences Menu" />
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/3b03ef7b-458d-4a4b-ac55-bb560c8a02f7" height="400" title="Blender Addons Window" /> 
</p>

## Steps

0. Make a duplicate of the avatar with just Skinned Mesh Renderers (SMRs, aka the meshes) and Transforms (aka the bones) for generating the FBX (less cleanup later in Blender).

   To do this you can use [Copy Components](https://github.com/FACS01-01/FACS_Utilities/wiki/Copy-Components). Select all SMRs (and deselect the ones you don’t want to include, like props), then use **Select Component Dependencies** to select all Transforms used by the SMRs, and as Copy To use an empty GameObject.

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/cc1f8d35-893b-4920-a84d-21cba9b8bd07" height="400" title="Copy Components Menu" />
</p>
<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/21220f80-4aea-4e0f-bd2f-46befd3f2035" height="400" title="Copied Avatar" />
</p>

<dl><dd><dl><dd>
You may find that the avatar has multiple "Armatures", in other words multiple <b>skeletons</b> in charge of moving different groups of SMRs. You should separate any extra skeletons (and their respective SMRs) from the main one.
</dd></dl></dd></dl>

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/80377971-884f-472e-a5c7-7957a77a9ba6" height="400" title="Cleaner Armature" />
</p>

1. Right-click the avatar's root (or clothings root, or root for whatever group of Skinned Mesh Renderers you want to export), select _Export To FBX_, and use the following settings. Its recommended to select an _Export Path_ outside of your Unity Project.

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/f35b5266-515c-4cf0-b5c6-72b2acdb2722" height="400" title="Export FBX Context Menu" />
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/4e90550e-5d28-458d-9cb6-0d7fc2272460" height="400" title="Export FBX Window" /> 
</p>

2. In Blender, import the generated FBX as shown next. It will take longer than importing with CATS or default Blender, and if you try to interact with Blender it may appear freezed, just give it time.

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/13c37da3-2c01-4684-9ebc-b8a41074eff8" height="400" title="Better FBX Importer Menu" />
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/b086efd7-f3ce-4b87-8760-d4a68d00c723" height="400" title="Better FBX Importer Window" /> 
</p>

3. Clean up the model, removing unnecessary Empty objects (![empty](https://github.com/FACS01-01/FACS_Utilities/assets/75183551/f893f127-b783-42af-914f-0acc66da0e56)). If your FBX was well cleaned on generation, you should only need to remove one from the model's root.

   On each child object inside an Empty (only Armature in this case), set its Rotation to (1,0,0,0) and Scale to (1,1,1), then select the Empty and delete it.

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/964aa8fd-6bc8-4d70-ade6-8949d196f791" height="400" title="Removing Empties" />
</p>

<dl><dd><dl><dd>
Now you can keep editing the model as needed, and at the end export it from Blender to get your finalized FBX!
</dd></dl></dd></dl>

## Notes

- In Unity, if you don't remove empty GameObjects (GameObjects/Transforms that aren't part of the skeleton/Armature, or aren't used as bones for any Skinned Mesh Renderer) from the model's hierarchy when you generate the first FBX, those will become Empties in Blender.

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/01fad6cc-569a-4780-8b08-3ba9928c3cd1" height="400" title="Extra Empties in FBX" />
</p>

- In Unity, if you export an FBX from a hierarchy containing more than one skeleton/Armature, then you'll get more than one Armature in Blender, nested using Empties. The nested Armatures/skeletons will have their bones renamed to not overlap with the main Armature, but that will make them not very useful.

  Also, if a Skinned Mesh Renderer uses bones from multiple Armatures (like "Top1" in this example), the resulting mesh in Blender may be linked to multiple Armatures too (select the mesh and look in the **Modifiers Tab**).

  Always try avoid this cases by doing a good cleanup in Unity!

<p align="middle">
  <img src="https://github.com/FACS01-01/FACS_Utilities/assets/75183551/fce55255-2d0c-4429-b8c1-ce3a7a3c8aca" height="400" title="A mess..." />
</p>
