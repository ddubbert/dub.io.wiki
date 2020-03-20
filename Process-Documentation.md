The following sections describe the steps in which the program was created. For a lot of steps, important findings and implementation hints are listed as well.

* [First Setup](#setup)
* [Simple Frontend](#simpleFrontend)
* [Food Service](#food)
* [Frontend Adjustments](#frontendAdjustments)
* [Collision Detection](#collisions)
* [Obstacles & Items](#obstacles)
* [Statistics](#statistics)
* [Gateway & Schemas](#gateway)
* [Performance](#performance) 

## <a name="setup"></a> First Setup:
For a first setup only the most important services were implemented as a prototype. First of all the User service was created, allowing for the creation of player nodes, changing their movement directions and implementing a subscription for user death. This service can be seen as the basement of this project, because with its creation the setup of a service has been defined. This setup was later used as a template for every other service. The last steps for this service were the implementation of the movement cycle, as well as the publishing of user positions to the NodePositions-Topic every 1/60 of a second (for 60 FPS).

The second service in this communication chain is the NodeCollector, which is why it was implemented second. Before implementing this, a suiting data structure had to be identified, which allows for fast rendering and collision detection. [QuadTrees](https://de.wikipedia.org/wiki/Quadtree) are the go to way when working with 2D graphics, but for a simple game like this a Column-Row approach would also be sufficient. Because the implementation of the second solution is simpler and therefore faster in a rapid prototype approach, it was chosen. When creating such a Grid, reducing the amount of loops and comparisons is important when aiming for a high frame rate. For that, combining multiple steps into one loop (if possible) was key. Additionally, not all incoming events need to be processed right away (when there are multiple services publishing, message will come in more often than 60 times a second). That is why the reading of messages was decoupled from the processing loop, which in turn runs every 1/60 of a second. After the optimizations addressed before, a frame rate of 60 could easily be achieved. Lastly the publishing of the Grid to the GridPositions-Topic has been added.

The last of these important services for a simple prototype was the Render service. This especially has been implemented quit fast, because the setup and communication style has already been tested in both services before this one. The only "logic" needed was providing a subscription endpoint, reading messages from the Kafka stream and forwarding these events to the subscriptions (after small adjustments). Now all services could be started and tested with the help of [GraphQL-Playground](https://github.com/prisma-labs/graphql-playground).

A thing that came back to mind while testing was that using console.logs as a way of testing is very inefficient and can distort the frame rate.

## <a name="simpleFrontend"></a> Simple Frontend:
To test the created services and the liquidity of rendering, a simple frontend has been implemented in a second step. Therefore the way of rendering had to be chosen. Possibilities were using SVGs or a Canvas. SVGs are sufficient for simple animations and they provide much support, as well as performance optimizations. Canvas on the other hand have more flexibility and a greater performance if used correctly, but are harder to control and need more own commitment. Because of the performance benefits, the second way was chosen. As the frontend framework, Vue.js has been used, because it enables an easy and fast UI creation and most of my previous frontend projects were based on that framework.
The first fronted prototype therefore featured a Canvas showing the whole map, a button to create a player node and listeners for arrow keys to send direction changes. It also already included a music switch to start the background beat and pulsation of players. This has been tested with multiple players (other users in the same network as well as multiple browser tabs) and had no problems in reaching the 60 FPS. The only problem was, that players seemed to jump backwards from time to time. This had to do with the acknowledgment level of 0 (no acknowledgment), which ended in a mixup of events. This was solved by using an acknowledgment level of 1 (only the leading partition acknowledges) for all producers, which had no impact on the performance.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/firstFrontend.png" />
</p>

## <a name="food"></a> Food Service:
To test, if the rendering would be fluid with a high mass of nodes, the Food service was implemented next. Implementing this was fast as well, because food nodes are spawned randomly across the map, without checking if there already are nodes on that position (for performance and decoupling reasons). A good side effect was, that the functionality of the NodeCollector could be tested in the same step (because now, multiple types of nodes were generated and needed to be merged). The frontend didn't need to be adjusted, because it simply draws nodes and each object on the board is a node. This has been tested as well and first performance issues were noticeable. To resolve these, the Grid size was reduced, as well as the food node amount and their sizes. This had no impact on the aspect ratio and the available space on the board, but reduced the amount of cells needed and therefore the amount of loop steps to draw and create them. It also reduced the overhead of each message. Later it was obvious, that these performance issues had nothing to do with the service communication, but with wrong methods of rendering the state in the frontend. The sheer amount of cells and nodes were to much for this inefficient frontend code and the frame rate dropped.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/frontendFood.png" />
</p>

## <a name="frontendAdjustments"></a> Frontend Adjustments:
A second way of increasing the performance of the frontend was to zoom in on the active player node. This way, only the surrounding nodes needed to be drawn on the Canvas, which reduced the load on the frontend. Now, that the player was centred all the time, movements were only visible when other nodes were in range. To solve this problem, a background pattern has been implemented, which moves in the opposite direction of the player. It also has been zoomed in the opposite direction of the player zoom to show the player size and later growth. Additionally, fields for entering a username, selecting a user color and a user sprite have been added, as well as a start position selection when clicking on the Canvas without having an active player object.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/zoomIn.png" />
</p>

## <a name="collisions"></a> Collision Detection:
Next up the road was the Collision service. Decoupling the Grid generation / Node gathering from collision detection made the speeded up this task just like it did the Rendering. This service only had to go through each of the player nodes and compare it with the nodes of cells that are neighbours of the players cells. Because every node has the shape of a circle, detecting collisions is as easy as to check if the distance between their center points is smaller than the sum of their radiuses. The more players there are, the more load this service has to handle, which is why the architecture has a second benefit. Centrally collecting the nodes enables this service to be replicated to multiple machines. All the replicas can then be in a Kafka Consumer-Group to share the load of those incoming messages. This has not been used yet, because first of all, it has not been needed to reach 60 FPS and secondly there has only been one machine used while developing, so that the usage of replicas would have near to no effect. Collisions are published as pairs (the colliding nodes) and not as a group to enable faster reactions of other services and less computation for finding the collisions that are important for the corresponding service.
After implementing the collisions, the User and Food services where updated as well to react to those events. Now for the first time the game was actually was playable with some logic. In contrast to previous concerns, publishing and reacting to these collisions had no impact on the performance. The fear of having delayed reactions and lag has been groundless because there was none. Part of this is for sure, that everything is running on a single machine which means, there is close to no latency. A second fear was, that all the I/O tasks on the same disk would be too much, which also hasn't been the case (fortunately the machine features a SSD). With that, the fundamental game has been finished and was up and running.

## <a name="obstacles"></a> Obstacles & Items:
The next steps were to implement obstacles and items. Just like with the previous services, these were easy to integrate because of the decoupling of services and overall flexible architecture. They simply needed some algorithms for generating the nodes and for handling collisions of a player with those nodes. The User service needed to be adjusted as well, to handle the events these services send to the UserEvents-Topic. Again, there were no problems with Kafka communication, but the NodeCollector started to make problems. There still were some unnecessary tasks and loops implemented, which were removed or updated to resolve the problem.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/obstacles.png" />
</p>

## <a name="statistics"></a> Statistics:
The last service that got implemented was the Statistic service, providing updates of the leaderboard. Therefore this service needed to read message from the GridPositions-Topic, especially the playerNodes-Attribute, to generate such a leaderboard and send it to the client through a WebSocket (GraphQL-Subscription) in predefined intervals. Adjusting the frontend to show this board / listen to its changes and adjusting all sprites concluded the first fully functional version of this project.

<p align="center">
  <img height="400px" src="https://github.com/ddubbert/dub.io/blob/master/images/newImages.png" />
</p>

## <a name="gateway"></a> Gateway & Schemas:
Lastly the optional API-Gateway was included as a single entry point to the software. First, [Apollo-Gatway](https://www.apollographql.com/docs/apollo-server/api/apollo-gateway/) and [Apollo-Federation](https://www.apollographql.com/docs/apollo-server/federation/introduction/) were supposed to be used, which unfortunately to this point do not support GraphQL-Subscriptions at all. Because the most important features of this game were based on these Subscriptions, another alternative was chosen. As described in [this](https://www.apollographql.com/docs/graphql-tools/remote-schemas/) article, Remote Schemas were used to realize an API-Gateway with GraphQL. Because all of the other services were based on Apollo-Federation, small tweaks had to be made to each of them as well (mainly changing their Types and Schema generation). Testing this new setup showed no changes to the performance at all.
Now that all service constellations and communications were clear and tested, the event schemas (avro-schemas) were adjusted to only contain the necessary information and therefore be smaller in size. While doing so, possible future additions were kept in mind, so that the possibilities of new services haven't been reduced at all.

## <a name="performance"></a> Performance:
The game ran fluently on my own machine, but when testing it with others through a network, their games were laggy. First I thought, the latency would be the problem, but when investigating the problem, it was clear that the frontend was at fault. The frontend couldn't keep up with the steady 60 updates it got from the Backend. To increase its performance, several suggestions from [delevopment.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas) and [this](https://www.html5rocks.com/en/tutorials/canvas/performance/) article have been included. Following changes have been made:

* First of all, the image sizes have been reduced to the average size they are shown on the screen to also reduce scaling or shrinking them while drawing.

* Images are now drawn on an offscreen canvas, which is reused every time this image is needed.

* The window.requestAnimationFrame-Method was used instead of a fixed drawing loop, so that the canvas can be rendered in the interval the pc of a user can handle. Additionally, if the browser or tab is in the background, no rendering will be done which reduces the load on a pc.

* Multiple canvas are used for drawing different types of nodes and the background. This way, changes to one canvas does not necessarily mean, the others have to be updated / redrawn as well.

* Alpha / Transparency values were removed to reduce computational effort to calculate them.

* Floating point values have been avoided where possible to avoid sub-pixel rendering. Recalculating every Float value in turn had too much processing effort and reduced the performance.

* Calculations, which beforehand ran every frame, are now depending on the current state. For example: If the state does not change (e.g. the active player is in the same cell and the cell size didn't change), the cells that have to be drawn do not have to be calculated again. Instead, the last calculation can be used.

* Array.forEach loops were replaced by normal for loops, which in most browsers are performed a lot faster.

All of these changes have continuously been tested with multiple users in the same network (Smartphone hotspot or Router) and showed improvements up to thee point, where a nearly constant frame rate of 60 could be achieved (still depending of the pc-specs of a user). There are much more improvements possible, but for a PoC / a first prototype, this was seen as sufficient. The focus of this project was the backend / services side of the application, which without a problem could achieve 60 messages per second (shown in the following image, Sub = Messages per Second, Render = Rendered frames per second).

<p align="center">
  <img height="100px" src="https://github.com/ddubbert/dub.io/blob/master/images/fps.png" />
</p>
