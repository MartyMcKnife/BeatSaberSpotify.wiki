# Getting the Hashs
Open up changeplaylist.py in your favourite text editor (in this example I am using Notepad++)


![](https://user-images.githubusercontent.com/58376595/101627125-d7622a80-3a58-11eb-8d22-abd1e2ddb4b6.png)


Navigate to where it says to edit the code


![image](https://user-images.githubusercontent.com/58376595/101627299-1ee8b680-3a59-11eb-9685-3593fdccc81b.png)

Replace the pathToSongVariable with the path to the custom songs directory i.e.

`pathToSongFolder = 'C:\Program Files (x86)\Steam\steamapps\common\Beat Saber\Beat Saber_Data\CustomLevels'`

Replace currentSongName with the filename of what is currently in the playlist, and newSongName with what is supposed to be in the playlist i.e.

Say I have this song:


![image](https://user-images.githubusercontent.com/58376595/101627655-a2a2a300-3a59-11eb-8272-917bb67fb17a.png)

But I want to put this song in the playlist instead:


![image](https://user-images.githubusercontent.com/58376595/101627711-b948fa00-3a59-11eb-9839-7ca221d5837d.png)

I would enter them in like this:

![image](https://user-images.githubusercontent.com/58376595/101627873-f6ad8780-3a59-11eb-8aff-4ba0d04137ee.png)

Note that if you want to replace multiple songs at once, you enter them as a comma separated list, like so:
`currentSongName = [
    "Song1",
    "Song2",
    "Song3,
    "etc."
]
`
Finally, set `folderArentZipped` to `false` only if you are a quest user

# Updating the playlist
The program should spit out the old hash, and the new hash, like so:

![image](https://user-images.githubusercontent.com/58376595/101628481-d7632a00-3a5a-11eb-89ea-dd9b3ebbad84.png)

To use this, open up the playlist.json file in Notepad (which can be found at INSTALL_PATH/Playlists), press CTRL + F, and find the hash. Then replace it with the new hash, making sure to keep the quotation marks

![Gif Example](https://user-images.githubusercontent.com/58376595/101629434-4db45c00-3a5c-11eb-8c1b-67ea2af8fa46.gif)
