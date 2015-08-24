This is a small tutorial how to add a new game to HLSW. HLSW can be configured to support new games:

Prerequisites
-------------

1.  You need HLSW v1.0.0.51 or later
2.  HLSW must support the game server protocol. You can check this by adding the game server ip address and **QUERY** port to HLSW. If you see e.g. “GS Prot - serioussamse” the game server uses the Gamespy protocol.

Basic Support
-------------

Now start with the basic game support. Basic game support means that HLSW can detect the game and displays the correct game name.

### Adding a new game to Games.cfg

The [Games.cfg] contains a list of all games and their parameters known by HLSW. You must add the new game to this configuration file by inserting the following lines:

        ['_Custom:SS2'] = {
            ['Name'] = 'Serious Sam - The Second Encounter';
            
            ['Query'] = {
                ['Protocol'] = {
                    [0] = {
                        ['Protocol'] = 'GS';
                        ['Condition'] = 'None';
                    };
                };
            };  
        };

**SS2** is the game acronym. In this case SS2 is the short form for “Serious Sam 2”. **\_Custom:** means that this game is no official game is therefore not known by HLSW.

With **\['Name'\]** you specify the long name for this game.

The **\['Query'\]\['Protocol'\]** part describes how HLSW can query the server. Which protocol it must use to get the game server information. In this case **GS** is the short form for the GameSpy protocol. If you don't know what you've to enter here, it is always a good idea to take a look at other games that are similar. Many games are based on the Quake or Unreal Engine so you can take a look at Quake 2, Quake 3 or Unreal Tournament 2003/2004 which protocol to add. Another use the protocol description of “GS Prot” that is displayed as game name in HLSW atm.

### Adding game detection to Query.cfg

After you've added a small game description to Games.cfg you must told HLSW how it can detected that the game server is e.g. a SS2 server. Therefore a entry in the Query.cfg is necessary.

The Query.cfg contains the main section called **\['Query'\]**. In this section some query protocols have their subsections:

-   **\[UT2a\]**/**\[UT2b\]** for UT2003/UT2004 query protocol.
-   **\['GS'\]** for GameSpy I/II query protocol
-   **\['Q3'\]** for Quake, Quake 2 and Quake 3 query protocol
-   **\['D3'\]** for Doom3 query protocol

Depending on the query protocol of the game you've to add the game acronym (e.g. SS2) to one or more sections.

#### \['GS'\]

For any gamespy query protocol you've to add the following line to the section:

            ['serioussamse'] = vector('SS2', true);

**SSE** is the game acronym previously used in Games.cfg.

**serioussamse** is the gamespy game name that was displayed as game name (GS Prot - serioussamse).

Set the second parameter of the vector always to **true**. If the rules flicker and contains some with gray background change this value to **false**.

#### \['D3'\] and \['Q3'\]

On games that use the Quake 3 or Doom 3 query protocol the game detect

  [Games.cfg]: Games.cfg "wikilink"