Helps you reassign ripped/broken scripts to their original sources.

## How to use

0. Be sure you imported the original scripts into your Project.
1. Open its window from the menu `FACS Utils/Script/Fix Scripts`.
2. If you choose _Automatic_ mode:
   - Refer to [ripped](https://github.com/FACS01-01/FACS_Utilities/wiki/How-to-rip-%7C-Recovering-a-Project#steps).
3. If you choose _Manual Fix_ mode:
   1. Add as many manual fix items as you need with the _**+** Manual Fix_ button.
   2. On each item, enter the `GUID` and `File ID` of the broken script, and select the new script with the dropdown menus.
   3. If the list of assignable scripts is too long, use the _Filter Scripts_ text field, press Enter on the text field and then open the dropdown menu again.
3. Put the folder containing your damaged assets in the _Target Folder_ object selector.
4. When ready, press the _Run Fix!_ button.

## Extra tips and notes

- Thanks to [Missing Script Editor](https://github.com/FACS01-01/FACS_Utilities/wiki/Smaller-Helper-Tools#missing-script-editor), you can right-click on a missing script and get the menu `FACS Utils/Add to Fix Scripts`. This will add a new entry to the _Manual Fix_ list, with its `GUID` and `File ID` autocompleted.
- Due to a bug in Unity Editor, after opening an `Animator Controller`, Unity will delete all its missing scripts (missing `StateMachineBehaviours`). Don't open (don't select in the Project folders even) any `Animator Controller` before running **Fix Scripts**.
- If you are fixing a [ripped](https://github.com/FACS01-01/FACS_Utilities/wiki/How-to-rip-%7C-Recovering-a-Project#assetripper) Project, you can enable _Delete Dummy Scripts after Reassign_ to remove all unneeded script files. If no dummy script is left, the ".Scripts" folder is completely removed.
