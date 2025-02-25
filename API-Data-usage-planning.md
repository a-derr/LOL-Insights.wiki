## Objective timer based insights
#### **GameData: "gameTime" property**
* Need real time gameTime for figuring out objective timer for FIRST TIME objective spawns
    * Example - Dragon spawns @ 5 minutes EVERY game
#### Events: "EventName" & "EventTime" properties
* Need gameTime, EventName, and EventTime properties to calculate "respawning" objective timers
    * Example - Second dragon will spawn 5 minutes after the previous dragon died
    * So TimeToNextDragon = EventTime + 5 minutes(300 seconds) is when the next dragon will spawn
* After Event (ex. DragonKill) happens, calculate the next dragon spawn and keep track using gameTime
    * gameTime needs to be tracked in real time
    * TimeToNextDragon can be calculated once per DragonKill Event
## Objective contesting insights
#### GameData: "gameTime"
* Needs to be tracked for next obj spawn
#### Events: "EventTime" & "EventName"
* Can be pulled once to calculate next obj spawn time
#### AllPlayers: "scores" & "items[]"
* Early Game (< 14 minutes)
    * Calculate a "StrengthScore" based on score ratio (K/D/A - Kills/Deaths/Assists) and gold spent on items[] for enemy Jungler
    * If you're "StrengthScore" is better than enemy jungler recommend contesting objective
    * If "StrengthScore" is weaker than enemy Jungler recommend pinging team and ward objective area
* Late Game (> 14 minutes)
    * Calculate "StrengthScore" based on team score ratio
    * Check if teammates are alive
    * Check if enemy players are alive