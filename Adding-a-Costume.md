To add a costume to a fighter, first navigate to the **Fighters** tab and load the fighter from the list on the left-hand side. The editor will be populated with the fighter's information.

![image](https://github.com/user-attachments/assets/c5e7726a-40bb-410f-8cd5-bbfd87d228d4)

Now it's time to add your costume. On the left side of the editor is the costume list. Click the `+` button on this list to add a new entry to it.

![image](https://github.com/user-attachments/assets/10051c4b-856f-4a3b-afc0-5c246e753b00)

The entry will be added with the first unused costume ID by your fighter. You can change this ID as necessary in the "Costume ID" dropdown. If you don't have any reason that you need to change the ID, you can leave it as-is, but for some fighters, like Sheik and Zelda, it may be important to ensure they both use corresponding IDs for their costumes.

![image](https://github.com/user-attachments/assets/e04868b9-c3d5-43c8-afe6-a5437bcfe357)

Next you'll want to associate PAC files with your costume. Click the `+` button next to the **PAC Files** listbox. This will prompt you to select `.pac` files for your costume. Select all `.pac` files that you wish to associate with your new costume and hit "OK".

![image](https://github.com/user-attachments/assets/8a554134-75f1-4876-953e-e8cba7e987e2)

After adding your PAC files, click each one and review how they are named in the **File Name** field. Adjust them so they look correct for your expected output.

![image](https://github.com/user-attachments/assets/fa7cc366-3d24-423a-aee9-37438e0e2c3a)

Next you'll want to configure the color for the costume. The **Color** dropdown lets you do this. Colors are used by the game in two ways: In tournament mode, they are used for part of the UI depending on your selected costume, and on the CSS, they dictate which colors are team colors. Select the most appropriate color for your costume.

![image](https://github.com/user-attachments/assets/ee820ad2-8dac-486b-8989-410c4d56c375)

# Cosmetics

Finally, it's time to add cosmetics for your costume. In the **Cosmetics** section within the **Costumes** section, go through each cosmetic type and style, adding textures as needed with the **Browse...** button. If any two cosmetics use exactly the same texture, consider using the **Copy From** dropdown to make them all copy from the same source. This will ensure they are exactly the same when they are color smashed. If styles are missing from the **Style** dropdown that you think you'll need, click the **+** button next to the dropdown to add new ones. For a more detailed breakdown on all of these options, see the [[Costumes and Cosmetics]] page.

![image](https://github.com/user-attachments/assets/675d95ee-c097-4b3d-93bc-98b9c7dc4980)

# Color Smashing

For each type and style of cosmetic you import, you should look at the cosmetic list on the right side. This shows a list of all textures associated with the selected cosmetic type and style for your currently selected costume. Any textures that have a green arrow icon next to them are **Color Smashed** with the ones below them, while green squares indicate that they are the source of data for any green arrows above them. You can also move cosmetics in this list to adjust their order internally in the game's files, though it will not affect their order in-game.

![image](https://github.com/user-attachments/assets/9c8cf18d-b7f1-4cc3-96ce-08ba55d80e01)

To save on file size, you should color smash any textures that are only recolors of one another - that is, if two textures use the exact same model and pose, but their colors are different, they can be color smashed. To color smash a group of textures, ensure they are in sequential order, then use shift+click to select all of them, then click the **Color Smash** button.

![image](https://github.com/user-attachments/assets/9e402f74-d0c5-4ed4-8b8a-067f26f56bee)

*All of these cosmetics have the same model and pose, but different colors, so they should be color smashed.*

# Conclusion

Once you've set up all of your cosmetics, your costume is ready to go. Hit **Save** at the bottom-right corner of the form to save changes to your fighter, and your new costume should be available in-game. If anything looks incorrect in-game, re-load the fighter in BrawlInstaller and review their costume setup to ensure everything is correct.