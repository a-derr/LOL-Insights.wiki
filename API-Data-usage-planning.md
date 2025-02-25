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
#### GameD