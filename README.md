# MW3-winhttp.dll
This fixes the error for being unable to connect to the server on Proton

Open up Desktop Mode on your Steam Deck and go to your compatability tools in /home/deck/.steam/steam/compatibilitytools.d
Copy whichever one you are using for the game and name the copy to whatever you want, just as long as you know it will be the tool that is specifically for MW3.
Once you copied and renamed it open up the file compatibilitytool.vdf and change both the display name and internal name to whatever you just named the folder.
Then its just a matter of replacing the winhttp.dll which will be found in /home/deck/.steam/steam/compatibilitytools.d/WHATEVER YOU CALLED YOUR FOLDER/files/lib/wine/x86_64-windows
Restart Steam and set uour compatibility layer to the tool you just made. Launch the game and enjoy

Another way is you can place in the game directory and create a dll override either through Protontricks or by adding on as a launch option
WINEDLLOVERRIDES="winhttp=n,b" %command%

