Welcome to the LOL-Video-Auto-Category wiki!


## Image file
frame.jpg - an image captured from the video file<br/>
championIcon.jpg - league of legends champion icons for different champions of different skins cropped from frame.jpg<br/>


## Champion Icon Folder
If there is any undefined champion icons were cropped. We need to include the new champion icon in championDictionary.py

Step 1: store new championIcon files in the Champion Icon Folder    Champion Name\skinName.jpg<br/>
![alt text](/Screenshots/championIconFolder.jpg "Champion Icon Folder Screenshot")<br/>
Step 2: add new champion icon file name in championDictionary.py<br/>
![alt text](/Screenshots/championDictionary.jpg "Champion Dictionary Screenshot")<br/>
Sample: store new champion icon image to Champion Icon/Aatrox/mecha-aatrox.jpg<br/>
original line ===> 'Aatrox':['Aatrox_OriginalSquare.png','Aatrox_JusticarSquare.png'],<br/>
edit the line ===> 'Aatrox':['Aatrox_OriginalSquare.png','Aatrox_JusticarSquare.png','mecha-aatrox.jpg'],<br/>
