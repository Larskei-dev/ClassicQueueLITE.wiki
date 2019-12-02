Welcome to the ClassicQueueLITE wiki!

**Commands**
/join (Servername)
ex. /join skyblock
 
**Permissions**
 
Donor Queue
classicqueue.donor
 
 
 
 
 
 
 
 
 
 
 
 
**API access**
 
**Vocab**
- Target/Server Target = The server a player is wanting to join or has queued to join.

**Array List Design**
There are 4 Array Lists that are used for everything player wise, they are paired with one another and kept in synch with their adjacent pair.
- regularQueuedPlayers & regularQueueTargets
- donorQueuedPlayers & donorQueueTargets
 
To import this into your own project just add the plugin jar file as a library into your IntelliJ project.
 
**USE CAUTION**
 
You will have access to every method when you import it as a library which can be confusing to understand the entire project however I have added a API section at the bottom of the main class (ClassicMain.java) they will handle everything you need and should have more than enough for you to do or add anything you want, here are the method names and what they will give you, this addon is there so that it is almost impossible for you to incorrectly integrate into the plugin as all of the methods have already been tested and work with the rest of the plugin
 
getPlayersInQueue = Returns an array list of all players currently in queue without the classicqueue.donor permission

getPlayersTargets = Returns an array list of all server targets for players that are in the non-donor queue, the two array lists for the players are synchronized, so if a player is in index = 19 of the first array list their target server will be in the same position for the other array list.
 
getDonorPlayersInQueue = Returns an Array List of all players in queue that HAVE classicqueue.donor

getDonorPlayersTargets = Returns an array list of all donor queued player's target servers
 
getRegularPlayerQueuePos(ProxiedPlayer) = Returns the index of the array list position a specified player is in

getDonorPlayerQueuePos(ProxiedPlayer) = Returns the index of donor player array list
 
getRegularPlayerTarget(ProxiedPlayer) = Returns the server target for a non-donor player (As a String)

getDonorPlayerTarget(ProxiedPlayer) = Returns the server target for a donor player (As a String)
 
addPlayerToQueue(ProxiedPlayer, String Target) = Adds a player to queue (This will auto-add them to donor queue if they have the donor queue permission node)
 
removePlayerFromQueue(ProxiedPlayer) = Will remove a non-donor or donor player along with their server target from the array lists, ensuring the array lists stay synchronized.
 
isPlayerInQueue(ProxiedPlayer) = returns a boolean, true = player is in queue, false = player is not in queue.