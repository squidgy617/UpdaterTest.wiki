The **Fighters** tab is where you can manage fighters in your build. Here you can add, delete, or edit fighters and the costumes associated with them.

![image](https://github.com/user-attachments/assets/b8a78c3a-9d43-4afd-97f7-78202c4ac048)

# Fighter List
![image](https://github.com/user-attachments/assets/94ebaf7f-2003-4517-ba9b-43515ce6641b)

The fighter list on the left-hand side lets you manage the fighters in your build

- **All Fighters** - This listbox lists all fighters BrawlInstaller knows about in your build. It corresponds to the fighter list in the settings tab, so if you'd like to manually add a fighter to this list, you can do so there. You can select an option from the list and click "Load" or double-click the fighter to load them into the editor. When a new fighter is added, they will automatically be added to this list.
- **Rosters** - On the right-hand side you can manage your build's rosters. The dropdown at the top contains a list of rosters detected by BrawlInstaller.  You can adjust the position of fighters in the roster or add or remove fighters from the selected roster. You can click the "Save" button to save changes to your rosters.
    - **Standard Rosters** - BrawlInstaller will grab some rosters from the roster list in settings. When a fighter is selected, checkboxes appear. `In CSS` lets you dictate whether the fighter appears on the actual character select screen or not. `In Random` lets you dictate whether the fighter can be selected from random or not.
    - **SSE Roster** - This roster will be visible if your build is a Subspace EX build. The only fighters that will appear here are non-vanilla fighters that have been added to SSE mode. Add new entries to add fighters to the SSE roster in-game.
    - **Code Menu Roster** - This roster will be visible if your build has a code menu builder. When a fighter is selected, a "Name" field appears that can be used to dictate what the fighter's name will be displayed as on the code menu. Add new entries to add fighters to the code menu in-game.
- **Browse...** - This button lets you browse for an external fighter package to load into the editor. Supports modern `.fighterpackage` files and legacy BrawlInstaller `.zip` files.
- **Load** - This button loads the selected fighter from the fighter list into the editor.
- **New** - This button lets you create a whole new fighter in the editor, to either import into your build or save as a package.

# Fighter Editor
The fighter editor allows you to edit various components of your fighter once they've been loaded. It has a few different tabs containing different components of the fighter. Click one of them below to get more information.
- [[Costumes and Cosmetics]]
- [[Files and Settings]]

# Other Controls
![image](https://github.com/user-attachments/assets/633db0cc-8f5d-48a9-8ad7-2ac03412bcbd)

The editor contains a few other controls for fighters.
- **Delete** - Click this button to delete the fighter from your build. Only available if fighter is loaded from build, not available for fighters that aren't in the build.
- **ID Fields** - Various text boxes allow you to set your fighter's IDs before saving the fighter. Only editable for fighter packages or new fighters. By default, these will automatically populate with the first unused IDs BrawlInstaller can find. On save, your fighter's IDs will all be udpated to match the specified values. If the fighter's ID is located in the beginning of Section [8] of their module, the ID within the config will be updated as well. BrawlInstaller does not support updating IDs for modules lacking this.
- **Actions (≡) Button** - Click this to reveal more actions you can perform on the fighter. The following actions are available:
    - **Export cosmetics...** - When selected, prompts you to select an output directory. All fighter cosmetics will be exported to the chosen directory.
- **Save as...** - Save your fighter to an external fighter package.
- **Save** - Save changes to your fighter. If editing an external package, the changes are saved to that package. If editing a fighter from your build, changes are saved to the build.
- **Import** - Import fighter into your build as a new fighter. Only available for fighter packages and new fighters.