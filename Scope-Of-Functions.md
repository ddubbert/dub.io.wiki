Before implementation the scope of functions should be clarified. What are the possibilities of a player, how should interactions be and what nodes are needed / planned ? The following sections will describe these factors.

## Before Joining:
Before a player joins the game there are a couple of things he might do. First of all he should see an overview about the whole game board, all the active players, items, obstacles and food nodes. He should be able to define where to start on the board (by left clicking this position), provide a username, a color for his game object and a sprite that will be used for it (sprite as a URI to an image). When ready, the player should be able to start the game by clicking a button.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/enterGame.gif" />
</p>

## Movement:
Players should be able to move freely around the game field. Allowed directions should be horizontal and vertical movements, as well as diagonal movements. As an input the arrow keys should be used. For mobile devices there should also be buttons for each direction. Clients should only provide the direction they want to go, while the server / service does all of the math and movement cycles behind it.

## Player Collision:
Collisions between players need to be detected. If players collide, the bigger one "eats" the smaller one and gets a part of the smaller ones points added to his score and therefore grows in size. When the game is up and running, this behaviour can be adjusted so that the destruction of the smaller player happens piecewise (up to a minimum of the initial player size, where he gets eaten entirely). This way a user has more chances to react and doesn't lose all of his progress in 1 second.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/playerCollision.gif" />
</p>

## Boundary Collision:
If a player collides with the walls of the game board, there are two things happening. First, his size is decreased by a predefined factor (like by 75%), second he is teleported to the center of the game board. If the player size is reduced below the initial player size, the corresponding player will be destroyed instead of jumping to the center. A Game Over screen will appear (always a player dies).

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/boundaries.gif" />
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/gameOver.gif" />
</p>
 
## Food:
Food needs to be generated and displayed. There has to be a cap of how many Food-Objects can be on the game field, depending on its size, the amount of users and the amount that can be rendered fluently. If a collision between a player and a food-object is detected, the object gets destroyed and the colliding player is awarded some points / size. Immediately a new Food-Object will be generated at a new random position.

## Obstacles:
Obstacles are generated to improve the difficulty and complexity. There are two different types of those Obstacles. First there is the Virus. Viruses have varying sizes (between a min and max) and stay for varying timespans (30-60 seconds), before they are respawned at another position. There are always four Viruses on the board, one in each quadrant. Their position inside of these quadrants also vary. Colliding with those has two different effect, depending on the player size. If it is smaller than the Virus, nothing happens and the player can pass through. If the size is bigger, the player size will be reduced by a predefined amount (50%) and he will be teleported to the center of the map. This way, smaller or newer players have a chance to hide and the game wont end (because players will be reseted when they grow to big).

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/virusSmall.gif" />
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/virusBig.gif" />
</p>

## Items:
There might be items which grant special powers for a short period of time. An example would be an item that makes a user indestructible for 5 seconds (like the star in Super Mario).
Statistics: To enable an overview of the current game state or overall statistics a corresponding service might be added. It could provide a ranking of active players with varying focus points (e.g. most points, longest living, most kills etc.).

## Synchronisation:
The game state should be equal for each user. To reduce the impact of different pc specifications most of the processing should be on the server side. There should be a service collecting all necessary game events, building the needed data structures for displaying the game board and serving this structure to all currently active users. Clients should only be concerned about displaying these structures and sending movement directions. Having most of the processing on the server side also has the benefit of reducing the possibilities for mischievous actions of a user / client.