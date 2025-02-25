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
        * Need real time scores from both user and enemy jungler
    * If you're "StrengthScore" is better than enemy jungler recommend contesting objective
    * If "StrengthScore" is weaker than enemy Jungler recommend pinging team and ward objective area
* Late Game (> 14 minutes)
    * Calculate "StrengthScore" based on team score ratio
        * Need real time scores from both user's and enemy team
    * Check if teammates are alive & Check if enemy players are alive
        * Need real time "isDead" property of all teammates and enemies
    * Recommend contesting the objective or giving the objective based on Strength score and alive players on users team and enemy team
* Enemy team Dead
    * If an objective is up and user's team has more alive players than enemy team recommend doing the objective
* Bot Side dies
    * If your bot side dies while an objective is up recommend invading the enemy jungles top side camp
    * Needs to verify ChampionKill event is bot side players, need to confirm Dragon is up
* Top Side dies
    * If your bot side dies while an objective is up recommend invading the enemy jungles top side camp
    * Needs to verify ChampionKill event is top side players, need to confirm Grubs, or Herald are up