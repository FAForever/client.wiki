## Intro

There are three classes of things sent to us from the server that interact between each other - games, players and IRC users. By isolating the logic of adding, removing and updating them away from widgets we'll make our life much easier.

## Objects

### Players

Players represent registered FAF accounts. A list of players is sent to us from the server, then we receive updates on players joining and leaving. Every player has a unique, immutable **id** and a unique, mutable **name**.

### Games

Games represent live lobbies and live games. A list of games is sent to us from the server, then the server sends us updates regarding games. A game might be in one of free states: OPEN, PLAYING, and FINISHED. A game holds a list of teams of players, identified by their **names**. These teams can be updated. Every game has a unique, immutable **id**.

### IRC users

IRC users are sent to us from the IRC server - and appropriately updated, added and removed. IRC users have **names**, and some IRC users correspond to Players - same **name** indicates correspondence.

## Interactions

### Games and Players

Games and Players are in a one-to-many relation. Each game has at least one player, each player participates in at most one game. I don't think the server notifies us about everything (in particular it might fail to notify us about players leaving a PLAYING game), but the following are certainly axioms:

* If a live game has its players updated, all new players should be in relation with this game, and all old players that were in relation with the game and are not on the new list should be in relation with no game.
* Above rules also apply if we are sent a new game.
* If a game is marked as finished, all its players that were in relation with this game should be in relation with no game.

We should handle situations where a game refers to a nonexistent player gracefully. In particular making the relation indirectly through player **name** and game **id** is preferred.