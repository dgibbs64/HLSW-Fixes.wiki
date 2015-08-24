Description
-----------

The Games.cfg file contains information about every game hlsw supports. The information are stored in the \['Games'\] variable. Every game is identified by a acronym that must be unique.

At the current version it is not possible to add a new game because hlsw only accepts a hardcoded list of game. This constrained will be changed in near future.

Syntax
------

    ['Games'] = {
        ['HL'] = {
            <-- Game Information -->
        }

        ['BF2'] = {
            <-- Game Information -->
        }

        ...
    }

In this case HL and BF2 are the identifiers for Half-Life and Battlefield 2.

### Game Information

The game information consists of the following keys. <span style="color:gray">Grey keys</span> are used only in special cases and are unimportant.

:;\['Name'\]

  
The long name of the game. e.g. “Half-Life”.

:;\['URL'\]

  
This is the link, which opens up in your browser, when you click on the game name in the server details window.

:;\['InstallPathKeys'\]

  
An array of registry keys that is scanned on HLSW startup to check if the specified game is installed. It is only scanned if no gaming directory is set. Each registry key contains the installation path of the game. Depending on which registry key is found a different file name can be set.that contains the installation path of the game.

::;ARRAY

:::;\['RegKey'\]

  
  
Registry key that is scanned on startup containing the installation directory.

:::;\['FileName'\]

  
  
File name that is used if the registry keys is found.

:::;\['FileExists'\]

  
  
The game is only detected if the file or directory specified by this parameter exists in the game directory found in registry. This is especially useful for steam based games. See HL, HL2 or L4d for example. This parameter is optional and has been added in HLSW v1.3.0.8.

<div style="color:gray">
:;\['RegAcronym'\]

  
The acronym that is used in the registry to save the game information. If not specified the standard acronym is used. This parameter is only useful if the acronym changes but the registry settings should be kept.

</div>
:;\['DefaultFileName'\]

  
The name of the executable file of the multiplayer part of the game (some games have different exe files for single and multiplayer).

:;\['FileNameSubDir'\]

  
This value specifies the sub directory in which the game executable is located. It is mainly used for Unreal Engine based games. There is the exe file in the system directory and not in the root game directory located.

<div style="color:gray">
:;\['AddFileFilter'\]

  
You can specifiy an **additional file filter** for the game settings of one game. There you can browse for the exe file and on the browser dialog you can select per default \*.exe and the default file name e.g. hl.exe. If you like an extra option to be shown there, specify this parameter. Atm it is only used by HL, because there exists a special Counter-Strike version that uses cstrike.exe instead of hl.exe.

</div>
:;\['Manager'\]

  
Specifies if the game is managed by a special software. Atm t