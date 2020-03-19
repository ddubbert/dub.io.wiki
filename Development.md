The following sections describe the steps in which the program was created. For a lot of steps, important findings and implementation hints are listed as well.

## First Setup:
For a first setup only the most important services were implemented as a prototype. First of all the User service was created, allowing for the creation of player nodes, changing their movement directions and implementing a subscription for user death. This service can be seen as the basement of this project, because with its creation the setup of a service has been defined. This setup was later used as a template for every other service. The last steps for this service were the implementation of the movement cycle, as well as the publishing of user positions to the NodePositions-Topic every 1/60 of a second (for 60 FPS).

The second service in this communication chain is the NodeCollector, which is why it was implemented second. Before implementing this, a suiting data structure had to be identified, which allows for fast rendering and collision detection. [QuadTrees](https://de.wikipedia.org/wiki/Quadtree) are the go to way when working with 2D graphics, but for a simple game like this a Column-Row approach would also be sufficient. Because the implementation of the second solution is simpler and therefore faster in a rapid prototype approach, it was chosen. When creating such a Grid, reducing the amount of loops and comparisons is important when aiming for a high frame rate. For that, combining multiple steps into one loop (if possible) was key. Additionally, not all incoming events need to be processed right away (when there are multiple services publishing, message will come in more often than 60 times a second). That is why the reading of messages was decoupled from the processing loop, which in turn runs every 1/60 of a second. After the optimizations addressed before, a frame rate of 60 could easily be achieved. Lastly the publishing of the Grid to the GridPositions-Topic has been added.

The last of these important services for a simple prototype was the Render service. This especially has been implemented quit fast, because the setup and communication style has already been tested in both services before this one. The only "logic" needed was providing a subscription endpoint, reading messages from the Kafka stream and forwarding these events to the subscriptions (after small adjustments). Now all services could be started and tested with the help of [GraphQL-Playground](https://github.com/prisma-labs/graphql-playground).

A thing that came back to mind while testing was, that using console.logs as a way of testing is very inefficient and can distort the frame rate.

## Simple Frontend:
To test the created services and the liquidity of rendering, a simple frontend has been implemented in a second step. Therefore the way of rendering had to be chosen. Possibilities were using SVGs or a Canvas. SVGs are sufficient for simple animations and they provide much support, as well as performance optimizations. Canvas on the other hand have more flexibility and a greater performance if used correctly, but are harder to control and need more own commitment. Because of the performance benefits, the second way was chosen. As the frontend framework, Vue.js has been used, because it enables an easy and fast UI creation and most of my previous frontend projects were based on that framework.
The first fronted prototype therefore featured a Canvas showing the whole map, a button to create a player node and listeners for arrow keys to send direction changes. It also already included a music switch to start the background beat and pulsation of players. This has been tested with multiple players (other users in the same network as well as multiple browser tabs) and had no problems in reaching the 60 FPS.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/firstFrontend.png" />
</p>

## Food Service:
To test, if the rendering would be fluid with a high mass of nodes, the Food service was implemented next. Implementing this was fast as well, because food nodes are spawned randomly across the map, without checking if there already are nodes on that position (for performance and decoupling reasons). A good side effect was, that the functionality of the NodeCollector could be tested in the same step (because now, multiple types of nodes were generated and needed to be merged). The frontend didn't need to be adjusted, because it simply draws nodes and each object on the board is a node. This has been tested as well and first performance issues were noticeable. To resolve these, the Grid size was reduced, as well as the food node amount and their sizes. This had no impact on the aspect ratio and the available space on the board, but reduced the amount of cells needed and therefore the amount of loop steps to draw and create them. It also reduced the overhead of each message. Later it was obvious, that these performance issues had nothing to do with the service communication, but with wrong methods of rendering the state in the frontend. The sheer amount of cells and nodes were to much for this inefficient frontend code and the frame rate dropped.

<p align="center">
  <img src="https://github.com/ddubbert/dub.io/blob/master/images/frontendFood.png" />
</p>

## Frontend adjustments:


* food service added to check if nodecollector works correctly
* adjusted frontend to show only parts around user / simple animations pulse and rotate
* collision detection
* adjustments to user and food
* obstacle then items and user
* Statistics
* update to all avro event structures to reduce size if possible
* last gateway
* backend performance adjustments / as few loops and comparisons as possible
* frontend performance adjustments and images / sprites
* always tests with other persons in same network (smartphone / router)