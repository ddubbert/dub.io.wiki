Before implementation the scope of functions should be clarified. What are the possibilities of a player, how should interactions be and what nodes are needed / planned ? The following sections will describe these factors.

* [Before Joining](#before)
* [Music](#music)
* [Movement](#movement)
* [Player Collision](#pcollision)
* [Boundary Collision](#bcollision)
* [Food](#food)
* [Obstacles](#obstacles)
* [Items](#items)
* [Statistics](#statistics)
* [Synchronisation](#synchro)

## <a name="before"></a> Before Joining:
Before a player joins the game there are a couple of things he might do. First of all he should see an overview about the whole game board, all the active players, items, obstacles and food nodes. He should be able to define where to start on the board (by left clicking this position), provide a username, a color for his game object and a sprite that will be used for it (sprite as a URI to an image). When ready, the player should be able to start the game by clicking a button.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/enterGame.gif" />
</p>

## <a name="music"></a> Music:
The game includes a switch for turning on / off a simple background music / beat. When this beat is turned on, player nodes pulsate in a way synchronized to that beat and items with wiggle / rotate in a similar manner.

## <a name="movement"></a> Movement:
Players should be able to move freely around the game field. Allowed directions should be horizontal and vertical movements, as well as diagonal movements. As an input the arrow keys should be used. For mobile devices there should also be buttons for each direction. Clients should only provide the direction they want to go, while the server / service does all of the math and movement cycles behind it.

## <a name="pcollision"></a> Player Collision:
Collisions between players need to be detected. If players collide, the bigger one "eats" the smaller one and gets a part of the smaller ones points added to his score and therefore grows in size. When the game is up and running, this behaviour can be adjusted so that the destruction of the smaller player happens piecewise (up to a minimum of the initial player size, where he gets eaten entirely). This way a user has more chances to react and doesn't lose all of his progress in 1 second.

<p align="center">
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/playerCollision.gif" />
</p>

## <a name="bcollision"></a> Boundary Collision:
If a player collides with the walls of the game board, there are two things happening. First, his size is decreased by a predefined factor (like by 75%), second he is teleported to the center of the game board. If the player size is reduced below the initial player size, the corresponding player will be destroyed instead of jumping to the center. A Game Over screen will appear (always a player dies).

<p align="center">
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/boundaries.gif" />
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/gameOver.gif" />
</p>
 
## <a name="food"></a> Food:
Food needs to be generated and displayed. There has to be a cap of how many Food-Objects can be on the game field, depending on its size, the amount of users and the amount that can be rendered fluently. If a collision between a player and a food-object is detected, the object gets destroyed and the colliding player is awarded some points / size. Immediately a new Food-Object will be generated at a new random position.

## <a name="obstacles"></a> Obstacles:
Obstacles are generated to improve the difficulty and complexity. There are two different types of those Obstacles. First there is the Virus. Viruses have varying sizes (between a min and max) and stay for varying timespans (30-60 seconds), before they are respawned at another position. There are always four Viruses on the board, one in each quadrant. Their position inside of these quadrants also vary. Colliding with those has two different effect, depending on the player size. If it is smaller than the Virus, nothing happens and the player can pass through. If the size is bigger, the player size will be reduced by a predefined amount (50%) and he will be teleported to the center of the map. This way, smaller or newer players have a chance to hide and the game wont end (because players will be reseted when they grow to big).

<p align="center">
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/virusSmall.gif" />
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/virusBig.gif" />
</p>

The second type of Obstacles are Warp-Fields, which are placed in each corner of the board. On collision a player will be warped back into the center. These fields are smaller and because of their position, bigger players cant use them so that smaller players have got an escape route.

<p align="center">
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/warp.gif" />
</p>

## <a name="items"></a> Items:
There are also three different types of items which grant special powers for a short period of time. The first type is an immunity Item (a yellow headphone icon to represent "sound immunity"). If this got collected, the player icon changes and he will be immun to collisions with bigger players (he wont die).

<p align="center">
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/invulnerable.gif" />
</p>

The second type of Items is a grow booster. Once collected, the grow bonus of collecting Food-Nodes is increased (doubled) for a short period of time.

<p align="center">
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/growUp.gif" />
</p>

The last type of Items is a speed boost, increasing the speed of a player for several seconds.

<p align="center">
  <img height="300px" src="https://github.com/ddubbert/dub.io/blob/master/images/speedUp.gif" />
</p>

## <a name="statistics"></a> Statistics:
To enable an overview of the current game state or overall statistics a corresponding service was added. Currently it provides a ranking of active players (most points) but it might be extended to focus on varying aspects (e.g. longest living, most kills, most items collected etc.).

## <a name="synchro"></a> Synchronisation:
The game state must be equal for each user. To reduce the impact of different pc specifications most of the processing is done on the server side. There is a service collecting all necessary game events, building the needed data structures for displaying the game board and serving this structure to all currently active users. Clients are only concerned about displaying these structures and sending movement directions. Having most of the processing on the server side also has the benefit of reducing the possibilities for mischievous actions of a user / client.