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


