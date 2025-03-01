The **Music** tab lets you manage music in your build. You can add, edit, or delete tracklists and the songs associated with them.

![image](https://github.com/user-attachments/assets/f6b19e35-0431-4902-a54c-55d39e58ee40)

# Tracklists
![image](https://github.com/user-attachments/assets/2f3494ae-8536-436b-ba60-561c285da415)

The list on the left-hand side lets you manage the tracklists in your build.
- **Type Dropdown** - The dropdown contains the different types of tracklists in your build. Currently the two types recognized by BrawlInstaller are "Standard" and "Netplay", which come from the "Tracklist Folder" and "Netplay Tracklist Folder" settings, respectively, in your [[Build Settings]].
- **Tracklists** - Listbox containing all tracklists in your build of the chosen type. You can select a tracklist from the list and click "Load" or double-click it to edit it. New tracklists will automatically be added to this list.
- **Load** - This button loads the selected tracklist into the editor.
- **New** - This button generates a new tracklist and loads it into the editor.

# Editor
![image](https://github.com/user-attachments/assets/77d4dd84-fd68-4f3e-890e-ce0237b3a4d7)

When a tracklist is loaded, the editor allows you to manage all aspects of it.
- **Name** - The name of the tracklist. This is what the tracklist file will be named when it is saved.
- **Songs** - List of songs in the tracklist. Selecting a song will allow you to edit its properties. Move songs up and down the list with the arrows, remove the select song with `-`, and add a new one with `+`.
- **Song Name** - The name field on the right-hand side is the name of the selected song. Changing this changes how the song name is displayed in-game.
- **Path** - The relative path to the song file in the folder containing your BRSTMs. This includes the file name, without extension. Song will be saved to this location with the appropriate name. For example, if you wanted your song to go into the `Nintendo` folder within your BRSTM folder, and you wanted the song to be named `NintendoMedley`, you would enter `Nintendo/NintendoMedley`.
- **File** - BRSTM file to use for the song.
- **ID** - Song ID within the tracklist for the song. When creating a new song, BrawlInstaller automatically selects the first unused custom song ID.
- **Delay** - Delay before song plays in a match.
- **Track Volume** - Volume of song in-game.
- **Frequency** - Frequency song will be randomly selected from tracklist in-game.
- **Song Switch** - This value determines if the song will change to a pinch track when certain conditions are met.
- **Playback Controls** - If a song file is loaded, these controls will appear. Click `Play` to preview the selected song, and `Stop` to end it. Adjust the volume slider to adjust playback volume in the app.
- **Delete** - The delete button in the bottom-left will delete the currently loaded tracklist.
- **Save** - The save button in the bottom-left saves changes to the currently loaded tracklist.