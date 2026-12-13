tf2 but you can pick up the payload cart

how to play:

if you capture a cool or interesting moment you can post a video clip to [#experiment-clips](https://discord.gg/8TYgJhwA7S)

0. [read this before asking questions](http://shounic.github.io/docs/carrycartinfo)
1. have Steam running
3. install TF2 on Steam
4. install [Source SDK Base 2013 Multiplayer](https://steamdb.info/app/243750/info/) on Steam (paste this into your browser: steam://install/243750) (or Tools section in the library, if that doesn't work)
5. [download the mod.](https://cdn.discordapp.com/attachments/1263345589081341973/1581050549153960107/carrycart.zip?ex=6b1db391&is=6b1c6211&hm=5117808104cc9abd1ae029584cefe7560d86dff4f4f116d1cbeca8f7dca773b7&)
6. extract the zip literally anywhere you want on your PC, ie the desktop
7. run (double click) `####click_me_to_start_game####` to start the game (if your game is too zoomed in, you can use `small.bat` instead, then set the size manually in settings)
8. from the server browser's internet tab join shounic's server (using steam SDR so the IP is random so i can't put one here)

tip:
- this is a "fresh" installation of TF2 so everything is default. you may want to copy your cfg folder from TF2 into this

troubleshooting:
- if you have an launcher dll error it's probably because you're on the wrong sdk base 2013 multiplayer branch. make sure you're on "Default Public Version"
- if you can't join because your class tables are different, re-download the mod and replace your existing files because it was updated since you last downloaded the mod. make sure to close the game before you replace files because you can't replace actively running files on windows

**linux users: (thanks to mallu/allurgia05 in discord who wrote this) (don't ask shounic for help)**
>1. follow the steps 1-6
>2. install Source SDK Base 2013 Multiplayer with PROTON 11.0-3
>3. copy the downloaded files from "carrycart" into "Source SDK Base 2013 Multiplayer"
>4. go to steam open -> "Games" menu and add a non steam game
>5. set target to -> "/carrycart/mod_tf_win64.exe"
>6. set start in -> "/.local/share/Steam/steamapps/common/Source SDK Base 2013 Multiplayer"
>7. set launch options -> start .\mod_tf_win64.exe -novid -steam -game tf -console %*
>8. open mod_tf_win64.exe with wine 1 time so it gets the source spagetti running
>9. run the game from the custom game you created in steam
