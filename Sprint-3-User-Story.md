Card: As a new player, I want to know how to play the game, so that I am not confused by this weird grid.
Conversation: New players should be given instructions on how to play and beat the game.
Confirmation: Implemented text below the board to tell the player how to start a game and what they can do after it has started.

Card: As a player, I want to search an area of the board, so that I can quickly find enemy ships.
Conversation: The request is for an ability to search an area on the board for possible enemy ship locations. I wouldn't return the location of a Captain's Quarters, just whether or not a ship exists in that location.
Confirmation: Implemented ping function to search nearby area when launched.

Card: As a player, I want to be able to restart the game, so that the game has more replay-ability.
Conversation: There should be a button that is able to restart the game whether it not a game has finished. It should wipe the board of all pings, hits, misses, and ships.
Confirmation: Added a button to refresh the page. Clicking this button restarts the game as if it was first launched.

Card: As an experienced player, I want to be able get a critical hit, so that I have an extra skill to learn.
Conversation: A specific square on each ship should be able to get a critical hit and destroy a ship faster than usual.
Confirmation: Implementation of a "Captain's Quarters" that, when hit two times, automatically sinks the ship.