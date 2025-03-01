The cosmetic tab defines where cosmetics are stored in your build so BrawlInstaller can find them. Settings configured here are used by BrawlInstaller to both load and save cosmetics correctly. Cosmetics not defined in these settings will not be loaded or saved when changes are made to your build.

![image](https://github.com/user-attachments/assets/a2ad441e-84c0-4b09-a86f-a07d237aae42)

## Definitions
![image](https://github.com/user-attachments/assets/708d059b-ff32-4731-a904-2dc384e026d8)

The definitions section of this form lets you create rulesets for cosmetics in your build.
- **Type** - This dropdown contains all of the different cosmetic types available to BrawlInstaller. A cosmetic *type* is a way for BrawlInstaller to differentiate between the various different types of cosmetics in a build (such as CSS icons, CSPs, BPs, etc). Select a type from this dropdown to edit cosmetics associated with that type.
- **Style** - This dropdown contains the different styles available for the selected cosmetic type. A *style* is a way to arbitrarily tag cosmetics of the same type to differentiate between them. You should create a new style if you want to have a different appearance for cosmetics of the same type (e.g. vBrawl CSS icons in SSE mode versus P+ CSS icons in versus mode). You should also create a new style if the cosmetic will *sometimes* look different on one screen versus another (e.g. Sheik/Zelda in vBrawl having different portraits on the CSS versus the results screen), or if the style will be used by some fighters/stages but not others (e.g. Ex fighters won't have cosmetics in Event mode usually, but vanilla fighters will). Select a style from this dropdown to edit cosmetics associated with that style, or add or remove styles with the `+` and `-` buttons.
- **Definitions** - The listbox below the two dropdowns contains a list of definitions. These definitions specify rules on how the cosmetics are used. Generally, for each location you want to install cosmetics to, you should create a definition. You can add or remove definitions with the `+` and `-` buttons, or duplicate an existing one with the clipboard button.

## Texture Settings
![image](https://github.com/user-attachments/assets/e7fc784a-b310-4954-9975-d8f7aaffa059)

This section lets you specify the settings for textures associated with the cosmetic.
- **Install Location** - The file or folder where the textures are located. Usually a `.pac` or `.brres` file, or a folder if each cosmetic gets it's own `.brres`. This is where the program will look to load and install cosmetics.
- **Node Path** - The node within the file (if any) where textures are stored. This should always be a BRRES. Textures will be loaded from and saved to this location.
- **Extension** - The file extension associated with files for this cosmetic. Only matters if install location is a folder.
- **Model Path** - The node containing any MDL0s associated with the cosmetic. Only matters for franchise icons.
- **HD Image Path** - The relative path within your HD texture folder where you would like HD textures associated with the cosmetic to be installed.
- **Prefix** - The first part of the name used for textures.
- **ID Type** - The ID used in texture names.
- **ID Mutliplier** - How much the ID is multiplied by when the texture is named.
- **ID Offset** - This offset is added to the ID when the texture is named. Addition happens after the multiplier is applied.
- **ID Length** - The minimum length of the ID used in the texture name. If the ID is fewer characters than the specified length, it will be padded with zeroes.
- **Format** - The format that should be used for textures.
- **Width** - The width to resize textures to. If not specified, texture width will not be changed.
- **Height** - The height to resize textures to. If not specified, texture height will not be changed.
- **Compression** - What compression type to use for cosmetics that are stored in their own individual files.
- **File Type** - The file type for BRRESes associated with the textures.
- **Use First Image Only** - If checked, when a set of textures are installed to this location, only the first texture in the set will be installed, even if there are multiple textures specified for the type and style. For example, use if you want to only install one cosmetic per-character to a location when that cosmetic is otherwise usually per-costume.
- **Create new folder for HD textures** - When checked, new HD textures will be placed in their own subfolder within the "HD Image Path". This is only useful for fighter cosmetics. Subfolder will use the fighter's name.
- **Create Separate Files for Each Image** - When checked, cosmetics installed to this location will each be placed in their own file instead of all stored in one. Used for BPs in most builds.
- **Use other style if not available** - If checked, when loading a fighter package, if a cosmetic of this style is not included in the package, cosmetics will be copied from another style of the same cosmetic type instead. Useful if you have a style your build requires but that you don't expect to be included in all fighter packages, or for styles that usually match each other but not always.
- **Required** - If checked, users will be warned when installing a fighter/stage that is missing cosmetics of this type and style.
- **Selectable** - Only applies to stage cosmetics. If checked, users will be able to select cosmetics of this type and style via a dropdown. Mainly used for cosmetics that may be shared between stages, such as franchise icons.
- **Enabled** - If checked, cosmetics from this location will be loaded and updated. If unchecked, they will not, meaning they will remain untouched.

## PAT0 Settings
![image](https://github.com/user-attachments/assets/d4283a25-0c76-4a25-ae75-5689d31ffe40)

This section lets you specify the settings for texture pattern (PAT0) animations associated with the cosmetic. Animations use the same ID type as the textures, but they are used for the frame index instead of the texture name.
- **Paths** - A list of texture pattern animation nodes in the build associated with the textures. Add or remove with `+` or `-` and select the animation node with `...`.
- **ID Multiplier** - How much to multiply the ID associated with the cosmetic by when using it for the frame index.
- **ID Offset** - Added to the ID when using it for the frame index. Added after multiplier is applied.
- **Frames Per Image** - How many frames of animation each texture gets within the animation.
- **Copy from Cosmetic Settings** - When checked, the ID multiplier and offset are copied from the texture settings rather than specified on their own.
- **Create terminator frames** - When checked, any time a frame is added to this animation, a buffer frame will be created (if necessary) to prevent other stages/fighters from displaying the wrong cosmetic. Useful if it's an animation that should only show for certain fighters/stages and not others.
- **Normalize texture IDs** - When checked, whenever this animation is updated, all textures associated with frames within the animation will be renamed so that their IDs match the associated frame indexes. For example, if the frame has a frame index of 100, but the texture associated has an ID of 50, the texture will be renamed to use an ID of 100.