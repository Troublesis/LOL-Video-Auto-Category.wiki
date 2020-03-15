Welcome to the LOL-Video-Auto-Category wiki!


## Image file
frame.jpg - an image captured from the video file<br/><br/>
championIcon.jpg - league of legends champion icon for different champion of different skin cropped from frame.jpg<br/><br/>
undefinedChampion.jpg - automatic stored at Champion Icon folder if match not found in original champion library.<br/>
This might becasue it is a new skin for the champion (different champion skins have differen champion icon)
check at Step 2 in order to add new champion icon into the library.

## Champion Icon Folder

If there is any undefined champion icons were cropped. We need to include the new champion icon in championDictionary.py

### Step 1:<br/>
Store new championIcon files in the Champion Icon Folder    Champion Name\skinName.jpg<br/>
![alt text](https://github.com/Troublesis/LOL-Video-Auto-Category/blob/master/Screenshots/championIconFolder.jpg "Champion Icon Folder Screenshot")<br/><br/>
### Step 2:<br/>
~~Add new champion icon file name in championDictionary.py<br/>~~
![alt text](https://github.com/Troublesis/LOL-Video-Auto-Category/blob/master/Screenshots/championDictionary.jpg "Champion Dictionary Screenshot")<br/>
~~Sample: store new champion icon image to Champion Icon/Aatrox/mecha-aatrox.jpg<br/>~~
~~original line ===> 'Aatrox':['Aatrox_OriginalSquare.png','Aatrox_JusticarSquare.png'],<br/>~~
~~edit the line ===> 'Aatrox':['Aatrox_OriginalSquare.png','Aatrox_JusticarSquare.png','mecha-aatrox.jpg'],<br/>~~
championDict.py has been modified. You only need to store the new undefined championIcon image file into the champion folder. It will automaticlly result generate dictionary.<br/>
![alt text](https://github.com/Troublesis/LOL-Video-Auto-Category/blob/master/Screenshots/newChampionDictCode.jpg "New Champion Dictionary Screenshot")<br/>

