The **Stages** tab is where you can manage stages in your build. Here you can add, edit, or delete stages.

![image](https://github.com/user-attachments/assets/2c748a96-c977-47c4-9d95-ebf782ee7718)

# Stage List
![image](https://github.com/user-attachments/assets/85cfef96-0907-489f-94b9-bce4ee762c0d)

The stage list lets you modify what stages appear in your build.
- **All Stages** - On the left-hand side is a list of all stages in your build. You can load a stage into the editor from this list by double-clicking it or clicking the "Load" button. New stages will automatically be added to this list.
- **Stage Lists** - On the right-hand side is a list of stage lists in your build. Select a stage list from the dropdown to populate it. Each tab of the stage list represents a page. You can move stages up and down the list and remove them with the buttons. You can hit the "Save" button to save your stage list changes also. Double-click an item in the list to load it into the editor.
- **Load** - Load the selected stage into the editor
- **New** - Create a new stage

# Cosmetics
![image](https://github.com/user-attachments/assets/64b780e2-5eaf-42be-b66f-0850e736017c)

When a stage is loaded into the editor, you can edit it's cosmetics.
- **Type** - Type of cosmetic to edit. For more information on cosmetic types, see [[Cosmetic Settings]].
- **Style** - Style of cosmetic to edit. Add or remove styles with the adjacent buttons. For more information on styles, see [[Cosmetic Settings]].
- **Option** - Certain cosmetics are selectable, meaning the textures are shared between many different cosmetics. For these cosmetics, a dropdown will populate allowing you to select the cosmetic you'd like to use for the stage. You can also add a new one with the `+` button. On save, the selected cosmetic will be used for your stage. Which cosmetics will populate this dropdown is determined by the "Selectable" option in [[Cosmetic Settings]].
- **Image** - Texture to use for cosmetic. On save, this texture will be added to the cosmetic install location.
- **HD Image** - HD texture to use for the cosmetic. On save, old HD texture will be deleted and new one will be installed to the cosmetic HD texture install location.

# Stage Properties
![image](https://github.com/user-attachments/assets/b96d9581-bf19-47cb-9011-d6667fea559c)

Below the cosmetics section you can edit the properties of the stage.
- **Name** - Name of stage to display on the random stage select screen. Only relevant if you are using Project+ 3.0.0 or later as a base.
- **Entries** - Stage entries for the stage (e.g. default, R-alt, L-alt, etc). You can add new entries, remove them, or adjust their position. You can also import full entries by selecting a `.param` file with the "Import Params" button. On save, `.param` files will be created for each entry, and references to those params will be stored in the stage's `.asl` file.
- **Params** - This dropdown contains a list of available params to choose from. This allows you to have multiple entries using the same parameters. You can add or remove params from the list.
- **Entry Name** - Name to use for the param/stage entry. On save, this is what the `.param` file will be named.
- **PAC File** - Name of PAC file to use for the stage. You can also select a file with the `...` button to import a file. The file will be renamed to match what you've written in the PAC file field, with the format `STG{name}.pac`.
- **Module** - Module file to use for the stage. You can also select a file with the `...` button to import a file. The file will be renamed to match what you've written in the module field exactly.
- **Tracklist** - Tracklist to use for stage. Dropdown populates with all tracklists BrawlInstaller can find. On save, `.param` will be updated to use the correct tracklist.
- **Soundbank** - Soundbank ID to use for the stage. You can also select a file with the `...` button to import a file. On save, `.param` file will be updated with the correct ID, and soundbank file will be renamed to match.
- **Effect Bank** - Effect.pac ID to use for the stage. On save, `.param` file will be updated with the correct ID.
- **Memory Allocation** - Memory allocation to use for the stage. On save, `.param` file will be updated.
- **Wild Speed** - Wild speed to use for the stage. On save, `.param` will be updated.
- **Character Overlay** - Color to use for character overlay. On save, `.param` will be updated.
- **Flat** - When checked, characters will be displayed as flat while playing on the stage.
- **Fixed Camera** - When checked, camera will remain in a fixed position at all times and will not move on the stage.
- **Slow Start** - Whether slow start is enabled.
- **ASL Flags** - ASL flags are used to dictate how this stage entry is selected. If none are filled in, you can select this entry just by selecting the stage slot on the stage select screen. If a button is checked, you will need to hold that button while selecting the stage to get this entry. If "R-List Alt" or "L-List Alt" are selected, the stage will be available from the lists accessible by pressing "R+Start" or "L+Start" while hovering over the stage, respectively. If "Event Alt" is selected, the entry will only be available in event matches. Stages cannot be both a list alt and a button or event alt.
    - **List Alt Settings** - If the stage entry is a list alt, some more settings become available.
        - **Bin File** - The stage builder `.bin` file to use for the list alt. Select a bin file with `...`. The file will be named according to what's displayed. You can enter a suffix for the file name in the textbox.
        - **Name** - The name to display on the stage alt list. Max 16 characters. On save, the bin file will be updated to use this name.
        - **Image** - The texture to use as a thumbnail to display on the stage alt list. On save, the bin file will be updated with this image.

# Substages
![image](https://github.com/user-attachments/assets/138ac4a3-5752-4f20-8d2e-92f6ca93469d)

Substages can be configured to allow your stage to select from random options.

- **Variance Type** - The variance type for any substages associated with the stage.
- **Substage Range** - The number of substages for the stage.
- **Dual Load** - Check to enable dual load for substages.
- **Dual Shuffle** - Check to enable dual shuffle for substages.
- **Old Substage** - Check to use old substage setting for substages.
- **Substages** - List of substages associated with stage entry. You can add, remove, or adjust position of entries in the list.
    - **Suffix** - The suffix to append to the end of substage PAC file.
    - **Path** - The PAC file to use for the substage. On save, it will be renamed according to the stage PAC name field and the suffix field.

# Other Controls
When a stage is loaded, a few more controls appear at the bottom of the stage editor.
- **Delete** - Delete the stage that's currently loaded in the editor.
- **Save** - Save changes to the stage that's currently loaded in the editor.