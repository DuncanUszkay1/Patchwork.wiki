As of writing this, we have no tests whatsoever. We should write up unit tests at least, but integration tests will be much harder to write given the distributed nature of this software. So until we somehow build integration tests (if we ever do) instead I'm just going to write out this manual regression test. It's something quick to run through every time you want to merge a PR. 

* Run two servers that have set each other as the peer
* Connect to the server you turned on first on one client
* Connect to the server you turned on second. Look to see the terrain of the other server and the other player
* Move around the player on the first server, ensure that the other player can see you move
* Move the player on the second server onto the first server's map, ensure that there are no visual hiccups