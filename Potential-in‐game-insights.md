# Flink Processing examples
## Objective Timers
* Dragon spawns @ 5 min - game data (time)
* Next dragon spawns every 5 min - event (drag death), game-data (time)
* Void grubs spawn @ 6 min - game data (time)
* Next void grubs spawn 5 min after the first camp is killed - event (grub death), game data (time)
* Rift Harold spawns @ 16 min
* Atakahn spawn @ 20 min
* Baron spawns @ 25 min
# ALL Recommendations - Jungler
* Go for drag @ 5 min
    * Reminder 1 min before spawn
    * Next drag after kill time  + 5 min
* Go for Grubs @ 6 min
    * Reminder 1 min before spawn
    * Next grubs after first is killed + 5 min
    * If not taken by 13:45, they despawn
* Go for Rift herald @ 16 min
    * Reminder 1 min before spawn
    * Baron replaces @ 24:45
* Go for Atakahn @ 20 min
    * Reminder 1 min before spawn
* Go for Baron @  25 min
    * Reminder 1 min before spawn
* Go for Elder @ Soul dragon kill time + 6 min
    * Reminder 1 min before spawn
* For Contesting objectives
    * Any objective  - Objective Up variable
        * All players up
            * Look at obj timer - game data(curr time) / events (when last drag death was)
            * Compare player stats vs enemy jungler stats decide who is stronger (activeplayer / allplayers)
                * Items, gold, level, K/D/A
            * Decide if you can fight it (arrive first) or ping your team for help if they’re stronger
                * If your bot / mid is strong but you are weak recommend ganking them so they can help with obj
                * If they are weak go for a steal
        * Your team dead
            * Look at your team vs their team to see if you’re strong enough without x players to contest
        * Other team dead
            * Contest obj with team, be cautious of steal (pull obj)
    * Context specific recommendation
        * Grubs
            * You killed grubs before
                * Go for void grubs buff (need at least 4)
            * Enemy team killed before
                * Go for void grubs so enemy team doesn't get buff
        * Rift Herald
            * You’re team is ahead and it taking towers (siege)
            * Reminder before despawns before baron
        * Baron
            * Enemy team ace
                * Baron > group > end
        * Dragon Soul
            * Any team needs soul point 
                * Team dead except you
            * Recommend steal
            * Group with team and force drag / team fight
            * Say who needs soul point
        * Elder spawns
            * Ward 
            * Contest if enemy team is there
            * IF you ace enemy team / have majority contest drag
* For invading
    * Enemy takes objective
        * Takes drag
            * Recommend invading top side
        * Takes grub / herald 
            * Recommend invading bot
    * Enemy jungler is killed bot or top and NO objectives are up
         * Invade opposite side
    * You and your team are getting kills
        * Mid + top + you got kills
            * Recommend invading top
        * Mid + bot + you got kills
            * Recommend invading bot
* Context specific playstyle
    * Your lane is getting fed
        * Think about pathing to lane for “free kill”
        * Ping team
    * Your team takes Baron
        * Play for towers (group / split push)
    * Enemy team takes baron
        * Play defensively (group / watch for split push)
    * Your team takes Elder
        * Play aggressively
            * Play for picks or team fight
    * Enemy Team takes Elder
        * Play defensively
            * Kill or be killed
    * Died early to jungler
        * Look at their CS and compare to yours
            * Recommend farming if behind
            * If enemy has more kills and same / higher CS
                * Recommend warding, farming, and counter ganking when possible (since you won’t be able to kill them solo
    * If you see a laner get a lot of kills early
        * recommend ganking lane for potential shut down
    * Gold amount
        * More than 1000
            * Recommend backing soon
        * More than 2000 
            * recommend backing now
        * More than 3000
            * Definitely need to back
