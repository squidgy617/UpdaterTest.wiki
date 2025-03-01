The **Files/Settings** tab in the fighter editor allows you to configure the various files and settings associated with a fighter.

![image](https://github.com/user-attachments/assets/da5c292d-323b-46ec-bcc9-7cbbc78b9ffd)

# Fighter Files
![image](https://github.com/user-attachments/assets/65889db4-8bc0-468c-bd0e-d4b523bab8ba)

This section allows you to configure the files associated with your fighter

### Files
- **Pac Files** - PAC files associated with fighter that are not associated with a specific costume. When saved, these files will be included in the fighter folder.
- **File Name** - File name to use for PAC file when saved. Dropdown allows you to select first part of file name, and textbox allows you to fill in anything you'd like appended to the name.
- **Module** - Module to use for the fighter. When saved, this module will be renamed according to the module file name setting and saved to your module folder.
- **Soundbank** - Soundbank to use for fighter. When saved, this will be renamed according to your settings.
    - **ID** - ID to use for installed soundbank. On save, fighter pac files will be updated to use the new ID. This field can only be edited if it is already set to a custom soundbank ID and your fighter has fighter attributes.
- **Kirby Soundbank** - Soundbank to use for fighter's Kirby hat. When saved, this will be renamed according to your settings.
    - **ID** -  ID to use for installed soundbank. On save, Kirby hat pac files will be updated to use the new ID. This field can only be edited if it is already set to a custom soundbank ID and your fighter has fighter attributes.
- **Classic Intro** - Classic intro to use for your fighter. When saved, this file will be renamed, as will textures and models inside, based on your fighter's IDs.
- **Ending PAC Files** - Ending PAC files for Classic and All-Star mode. When saved, these files will be renamed, as will textures and models inside, based on your fighter's ending ID.
- **Ending Movie** - The ending movie to use for Classic/All-Star mode for your fighter. On save, this file will be renamed with your fighter's name.

### Music
Both victory and credits themes have the same fields. Victory themes can only be edited if fighter has slot attributes.
- **Theme** - Name to use for theme within tracklist. On save, track will be named this within tracklist.
- **Search Button** - Click this button to select an existing track from your build to use for the fighter.
- **Path** - Path to save theme to within build. On save, file will be renamed and put in the correct folder to match this.
- **File Box** - Select a .brstm file to use for your theme. File will be renamed according to the path field. File will only be installed if a custom ID (above 0xF000) is used.
- **ID** - ID to use for theme. By default, filled in with custom ID (0xF000). If ID is below the custom ID, program will assume you want a vBrawl track, so no song files will be installed. If you use 0xF000 or greater, song files will be installed and the first available custom ID will be used in the event of a conflict.

### Alternate Files
![image](https://github.com/user-attachments/assets/8e6c0eb6-128b-4a29-8919-665459214a55)

Expand this field to specify alternate files for your fighter. Mainly used for fighter packages if you want to provide alternate file options when users install your fighter, such as including different moveset files for different types of builds or different soundbanks for different languages. You can add or remove entries with the `+` and `-` buttons. Each entry consists of the following fields:
- **Type** - The type of file. If there are multiple entries of the same type, when the fighter is saved, you will be prompted to select which entry you would like to use for the fighter.
- **Name** - The name to display for this entry when the user is prompted to select one.
- **Description** - The description to display for this entry when the user is prompted to select one.
- **File** - The file to use for this entry. When the fighter is saved and this entry is selected, the file in this box will be used in place of the file normally included with the fighter.

# Fighter Settings
![image](https://github.com/user-attachments/assets/ba8c74c0-1bce-49a9-89f4-92e29798fae4)

This section allows you to modify various settings for the fighter.

- **Fighter File Name** - Name used for files associated with fighter. Editing this field will automatically update the other name fields to match. This field is only editable if the fighter has fighter attributes.
- **Pac File Name** - Naming pattern to use for PAC files associated with fighter. This field is only editable if the fighter has fighter attributes.
- **Kirby Pac File Name** - Naming pattern to use for Kirby hat PAC files associated with fighter. This field is only editable if the fighter has fighter attributes.
- **Module Name** - Name of module associated with fighter. This field is only editable if the fighter has fighter attributes.
- **Internal Name** - Internal name of fighter. This field is only editable if the fighter has fighter attributes.
- **Display Name** - Display name for fighter in-game. Used on results screen. This field is only editable if the fighter has cosmetic attributes.
- **Effect PAC** - Effect PAC used by fighter. On save, fighter PAC files will automatically be updated to use the new Effect.pac, although traces/sword trails can only be updated if you are switching from one custom Effect.pac to another.
- **Kirby Effect PAC** - Effect PAC used by fighter's Kirby hat. On save, Kirby hat PAC files will automatically be updated to use the new Effect.pac, although traces/sword trails can only be updated if you are switching from one custom Effect.pac to another.
- **Kirby Hat Data** - Kirby hat data to use for fighter. This field only does anything if your build uses the Kirby Hat EX system from P+Ex 1.5 and later. You can import an XML file exported from lavaKirbyHatManager V2 for this. On save, this data is saved into the ft_kirby.rel module.
- **Kirby Hat Load Type** - How Kirby hats are loaded for the fighter. Select "None" if fighter does not have a Kirby hat, "Single" if they use the same hat for all costumes, and "PerColor" otherwise. This updates a field in the fighter's fighter config. Can only be edited if fighter has fighter attributes.
- **Throw Release Point** - Throw release point X and Y values for fighter. On save, values are stored in throw release table, if it exists.
- **L-Load ID** - ID of fighter to use as an L-Load for this fighter. If you don't wish to use an L-Load, use the same ID as your fighter. On save, updates the L-Load table, if it exists.
- **SSE Unlock ID** - The door ID to use for unlocking the fighter in SSE mode. Only does anything if build uses Subspace Ex. On save, updates the SSE module to use the specified door ID for your fighter.
- **SSE Subcharacter ID** - The ID to use as a sub-character for this fighter in SSE mode. If you don't wish to use a sub-character, use the same ID as your fighter. On save, updates the SSE module to use the specified sub-character.
- **Alternate Slots** - IDs to use for Pokemon Trainer-styled multi-slot characters, where you click different parts of the portrait to select different fighters. Each corner can have a different ID. If you don't want to have alternate characters, keep all of them as 0xFF.

### Attributes
Various attributes that are usually controlled by fighter's ex configs are located here. If the fighter does not have an ex config, attributes will not be loaded, but you can generate them by clicking the "Generate" button. If attributes are generated, they will be saved as a new ex config when the fighter is saved. Alternatively, you can load attributes from ex configs using the "Import Configs" button.

### Clone-Specific Settings
This section contains settings that are specific to clones of certain characters, generally pertaining to specific codes that perform specialized fixes for those fighters.

#### Lucario Clone Settings
- **Aura Sphere Bone IDs** - List of bone IDs to use for the code `Lucario Clone Aura Sphere Bone ID Fix`.
- **Use GFX Fix** - Check to use the GFX fix code `Lucario Clone Aura Sphere GFX Fix` for this fighter.
- **EFLS ID** - The EFLS ID to use for the aura sphere GFX. Can only be entered if "Use GFX Fix" is checked. Only use this if your version of the code supports specifying EFLS IDs.
- **Use Kirby Hat GFX Fix** - Check to use the GFX fix code `Kirby Lucario Clone Aura Sphere GFX Fix` for this fighter's Kirby Hat.
- **Kirby EFLS ID** - The EFLS ID to use for the aura sphere GFX for the fighter's Kirby hat. Can only be entered if "Use Kirby Hat GFX Fix" is checked. Only use this if your version of the code supports specifying EFLS IDs.

#### Samus Clone Settings
- **Use GFX Fix** - Check to use the GFX fix code `Samus Clone Charge Shot GFX Fix` for this fighter.
- **Use Kirby Hat GFX Fix** - Check to use the GFX fix code `Kirby Samus Clone Charge Shot GFX Fix` for this fighter's Kirby hat.

#### Jigglypuff Clone Settings
- **Bone ID Fields** - Bone IDs to use for the code `Jigglypuff Clone Rollout Bone Fix`.
- **EFLS ID** - EFLS ID to use for the code `Jigglypuff Clone Rollout Max Charge GFX Fix`.
- **SFX ID Fields** - SFX IDs to use for the code `Jigglypuff Clone Rollout SFX Fix`.

#### Dedede Clone Settings
- **Use Fix** - Check to use the fix code `Dedede Clones Fix` for this fighter.

#### Bowser Clone Settings
- **Fire Breath Bone ID** - Bone ID to use for the code `Bowser Clone Fire Breath Bone Fix`.