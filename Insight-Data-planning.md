# API Data types
## ActivePlayer - The users stats for their champion, their gold, level, runes, and name
* "activePlayer": 
    * "abilities": {},
    * "championStats": {},
    * "currentGold": 0.00000000000000,
    * "fullRunes": {},
    * "level": 1,
    * "summonerName": "Default Name"
## AllPlayers - The stats of all player champions in the game
* "allPlayers"
    * "championName": "Annie",
    * "isBot": false,
    * "isDead": false,
    * "items": [],
    * "level": 1,
    * "position": "",
    * "rawChampionName": "game_character_displayname_Annie",
    * "respawnTimer": 0.0,
    * "runes": {},
    * "scores": {},
      * "assists": 0,
      * "creepScore": 0,
      * "deaths": 0,
      * "kills": 0,
      * "wardScore": 0.0
    * "skinID": 0,
    * "summonerName": "Riot Tuxedo",
    * "summonerSpells": {},
    * "team": "ORDER"
## Events - Relevant game events decided by RIOT
* "events":
    * "Events"{)
        * "EventID": 0,
        * "EventName": "GameStart",
        * "EventTime": 0.00000000000000000
        * "EventID": 0,
        * "EventName": "MinionsSpawning",
        * "EventTime": 0.00000000000000000
## Game - Relevant game events decided by RIOT
* "gameData": {}
    * "gameMode": "CLASSIC",
    * "gameTime": 0.000000000,
    * "mapName": "Map11",
    * "mapNumber": 11,
    * "mapTerrain": "Default"