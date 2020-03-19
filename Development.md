The following sections describe the steps in which the program was created. For a lot of steps, important findings and implementation hints are listed as well.

## First Simplistic Setup:
For a first simplistic setup only the most important services were implemented as a prototype. First of all the User service was created, allowing for the creation of player nodes, changing their movement directions and implementing a subscription for user death. This service can be seen as the basement of this project, because with its creation the setup of a service has been defined. This setup was later used as a template for every other service. The last steps for this service were the implementation of the movement cycle, as well as the publishing of user positions to the NodePositions-Topic every 1/60 of a second (for 60 FPS).

The second service in this communication chain is the NodeCollector, which is why it was implemented second. Before implementing this, a suiting data structure had to be identified, which allows for fast rendering and collision detection. [QuadTrees](https://de.wikipedia.org/wiki/Quadtree) are the go to way when working with 2D graphics, but for a simple game like this a Column-Row approach would also be sufficient. Because the implementation of the second solution is simpler and therefore faster in a rapid prototype approach, it was chosen. When creating such a Grid, reducing the amount of loops and comparisons is important when aiming for a high frame rate. For that, combining multiple steps into one loop (if possible) was key. Additionally, not all incoming events need to be processed right away (when there are multiple services publishing, message will come in more often than 60 times a second). That is why the reading of messages was decoupled from the processing loop, which in turn runs every 1/60 of a second. After the optimizations addressed before, a frame rate of 60 could easily be achieved. Lastly the publishing of the Grid to the GridPositions-Topic has been added.

The last of these important services for a simple prototype was the Render service. This especially has been implemented quit fast, because the setup and communication style has already been tested in both services before this one. The only "logic" needed was providing a subscription endpoint, reading messages from the Kafka stream and forwarding these events to the subscriptions (after small adjustments). Now all services could be started and tested with the help of [GraphQL-Playground](https://github.com/prisma-labs/graphql-playground).

A thing that came back to mind while testing was, that using console.logs as a way of testing is very inefficient and can distort the frame rate.




* First user / nodecollector / render
* simple frontend showing the whole map / add user / directions
* food service added to check if nodecollector works correctly
* adjusted frontend to show only parts around user / simple animations pulse and rotate
* collision detection
* adjustments to user and food
* obstacle then items and user
* update to all avro event structures to reduce size if possible
* last gateway
* backend performance adjustments / as few loops and comparisons as possible
* frontend performance adjustments and images / sprites
* always tests with other persons in same network (smartphone / router)