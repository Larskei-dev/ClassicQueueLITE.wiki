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

To import this into your own project just add the plugin jar file as a library into your IntelliJ project.

**USE CAUTION**

You will have access to every method when you import it as a library which can be confusing to understand the entire project however I have added a API section at the bottom of the main class (ClassicMain.java) they will handle everything you need and should have more than enough for you to do or add anything you want, here are the method names and what they will give you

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


`    public ArrayList getPlayersInQueue(){
        return regularQueuedPlayers;
    }
    public ArrayList getPlayersTargets(){
        return regularQueueTargets;
    }
    public ArrayList getDonorPlayersInQueue(){
        return donorQueuedPlayers;
    }
    public ArrayList getDonorPlayersTargets(){
        return donorQueueTargets;
    }
    public int getRegularPlayerQueuePos(ProxiedPlayer player){
        for(int i = 0; i <= regularQueuedPlayers.size(); i++){
            if(regularQueuedPlayers.get(i).equals(player)){
                return i;
            }
        }
        return -1;
    }
    public int getDonorPlayerQueuePos(ProxiedPlayer player){
        for(int i = 0; i <= donorQueuedPlayers.size(); i++){
            if(donorQueuedPlayers.get(i).equals(player)){
                return i;
            }
        }
        return -1;
    }
    public String getRegularPlayerTarget(ProxiedPlayer player){
        return regularQueueTargets.get(getRegularPlayerQueuePos(player));
    }
    public String getDonorPlayerTarget(ProxiedPlayer player){
        return donorQueueTargets.get(getDonorPlayerQueuePos(player));
    }
    public void addPlayerToQueue(ProxiedPlayer player, String serverTarget){
        enterQueue(player, serverTarget);
    }
    public void removePlayerFromQueue(ProxiedPlayer player){
        for(int i = 0; regularQueuedPlayers.size() >= i ; i++){
            if(regularQueuedPlayers.get(i).equals(player)){
                regularQueuedPlayers.remove(i);
                regularQueueTargets.remove(i);
            }
        }
        for(int i = 0; donorQueuedPlayers.size() >= i; i++){
            if(donorQueuedPlayers.get(i).equals(player)){
                donorQueuedPlayers.remove(i);
                donorQueueTargets.remove(i);
            }
        }
    }
    public boolean isPlayerInQueue(ProxiedPlayer player){
        for(int i = 0; regularQueuedPlayers.size() >= i ; i++){
            if(regularQueuedPlayers.get(i).equals(player)){
                return true;
            }
        }
        for(int i = 0; donorQueuedPlayers.size() >= i; i++){
            if(donorQueuedPlayers.get(i).equals(player)){
                return true;
            }
        }
        return false;
    }`