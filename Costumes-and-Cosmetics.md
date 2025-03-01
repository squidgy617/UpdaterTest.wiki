The **Costumes/Cosmetics** tab in the fighter editor allows you to edit everything related to a fighter's costumes, cosmetics, and trophies.

![image](https://github.com/user-attachments/assets/ef507c93-8954-4660-a2e1-f57e65b53498)

# Costumes
![image](https://github.com/user-attachments/assets/6d6b4446-2680-42f8-8bb7-faa6e887e3c4)

This section of the editor allows you to modify a fighter's costume list.

- **Costumes** - A list of costumes associated with the fighter. You can add and remove costumes and adjust their positions with the buttons.
- **Costume ID** - The ID to associate with the costume. Only unused IDs are available to select. This determines what ID will be used for the PAC files associated with the costume, as well as the ID that will be used in the CSS slot config or masquerade file for the fighter.
- **PAC Files** - PAC files associated with the selected costume. Add or remove files with the buttons, or click the magnifying glass button to look at textures within the selected PAC file. When saved, these PAC files will be included in the fighter folder.
- **File Name** - This dictates the name of the selected PAC file. It includes a dropdown for the prefix of the file name, an editable dropdown for the suffix of the file name, and a label displaying what costume ID will be used for the file name. When the fighter is saved, the PAC file will be renamed to match this field. Only suffixes from the dropdown are allowed, and any containing `##` must have the symbols replaced with numbers instead.
- **Color** - The internal color associated with the costume. Mainly used for team colors. When the fighter is saved, the CSS slot config or masquerade file will be updated with the selected color.

# Costume Cosmetics
![image](https://github.com/user-attachments/assets/679c5068-21f3-432a-ae2c-a5771785ad2e)

This section of the editor allows you to modify cosmetics associated with the selected costume.

- **Type** - The type of cosmetic to edit for this costume. For more information on cosmetic types, see [[Cosmetic Settings]].
- **Style** - The style of cosmetic to edit for this costume. You can add or remove styles with the buttons. For more information on styles, see [[Cosmetic Settings]].
- **Copy From** - Which style to copy cosmetics from. For example, if your character has both an RSP or CSP and they are exactly the same, you'd usually copy from one to the other so they share the exact same image data. If you don't wish to copy from anywhere, have this field match your "Style" field.
- **Image** - The texture to use for this cosmetic. Hit the browse button to select a new image. If you have multiple costumes selected at once, you can select multiple images and they will be applied to each costume in order. When the fighter is saved, this image will be used as the texture.
- **HD Image** - The HD texture to use for this cosmetic. Hit the browse button to select a new image. If you have multiple costumes selected at once, you can select multiple images and they will be applied to each costume in order. When the fighter is saved, the old HD texture will be deleted and this one will be saved to your HD image install location.
- **Cosmetic List** - To the right-hand side of your current cosmetic is a list of all cosmetics of the selected type and style associated with the fighter. These cosmetics are displayed in the order they appear in whatever file they were pulled from. You can adjust the order of cosmetics in this list with the arrow buttons, and you can also color smash or un-color smash cosmetics as needed. Note that you cannot move cosmetics outside of their current color smash group if they are color smashed - you must un-color smash them first. When the fighter is saved, color smashing and ordering of textures will be updated to match what's specified here.

# Franchise Icons
![image](https://github.com/user-attachments/assets/802e99cf-42a4-4822-8898-69918ad26123)

This section of the editor lets you modify the franchise icon associated with the fighter.

- **Icon** - The icon associated with your fighter. Select from the drop down, or use the buttons to add or remove icons, which will be applied on save. The textbox field lets you change the ID of the selected icon. When the fighter is saved, their fighter config will be updated to use the selected icon, and the texture will be renamed to use the specified ID.
- **Model** - Model to use for the icon. If the icon already has a model associated, a label below the file box will be filled in. Otherwise, you can browse to select a MDL0 file. When the fighter is saved, this model will be used for the franchise icon.
- **Image** - Texture to use for franchise icon. When the fighter is saved, this texture will be used.
- **HD Image** - HD texture to use for franchise icon. When the fighter is saved, old HD texture will be deleted and this HD texture will be imported to specified HD texture path.

# Other Cosmetics
![image](https://github.com/user-attachments/assets/3a1c62b1-7294-4d6d-8d50-f02fb949aca9)

This section is for other cosmetics related to the fighter that are not internally tied to a costume, such as SSE unlock icons, records icons, and credits icons.

- **Image**- The texture to use for this cosmetic. When the fighter is saved, this texture will be used.
- **HD Image** - The HD texture to use for this cosmetic. When the fighter is saved, old HD texture will be deleted and this one will be saved to specified HD texture location.

# Trophies
![image](https://github.com/user-attachments/assets/7970792a-e35c-4265-9c82-ef4c2fd25ffa)

This section allows you to edit the trophies associated with the fighter.
- **Type** - The type of trophy to modify. Current options are "Classic" for trophies used in Classic mode, and "All-Star" for trophies used in All-Star.
- **Choose...** - Use this button to assign an existing trophy from your build as the fighter's trophy of the selected type. Changes made in the trophy editor apply to the assigned trophy.
- **New** - Use this button to generate a new trophy to assign as the fighter's trophy of the selected type. On save, the new trophy will be added to the game and assigned to the fighter.
- **Clear** - Un-assign the currently loaded trophy from the fighter. This will not delete the trophy, only unlink it from the fighter.
- **Trophy Editor** - The trophy editor works exactly the same as the one in the [[Trophies]] tab. See that page for more details.

