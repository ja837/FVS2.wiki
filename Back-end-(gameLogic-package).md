# gameLogic

## Introduction
gameLogic package contains the back-end code of our project. Our game entities are defined in the gameLogic package, e.g. Goal, Player, Resource, Train, Station.


## gameLogic.goal
This package is responsible for defining and managing goals, defining the Goal, GoalManager and GoalListener.

### Goal
Defines the Goal entity, its members contain origin and destination stations, turn when it was issued, whether the goal has been completed yet and an optional constraint of the name of the train which can complete the goal, if null, any train can complete this goal. It also contains the via station, the cargo required, and the reward in points. 

All goals have a completed boolean flag within them to allow historic goals to be stored.  This is used to define a winner to the game based on the amount of goals successfully completed.  Whilst this could constitute a form of scoring, which is not included within this assessment, it is necessary to bring the game to a conclusion and this provides a very simple way to do that.  The complexity of the individual goal is not taken into account, nor is how the player completes it so leaves plenty of room for development of a scoring system in the future whilst still presenting a working playable game. 

#### addConstraint
First argument tells which type of constraint it is (currently only train constraint supported), second argument specifies the value of the constraint.
#### isComplete
When given a train it can tell whether the train has completed the goal.
#### toString
Creates a nice description of the goal
#### getImgFile
Returns the location of the image as a string.

### GoalManager
To increase the range of available goals, GoalManager uses a list of all stations and train types to generate a different goal each time.  That goal can then be allocated to a player and later checked when a train arrives at it’s destination to see if that goal has been met.

The maximum amount of goals a player can hold is currently defined here.


## gameLogic.map
The gameLogic.map package contains all information regarding the generation of the gameMap, but not displaying it.  This includes the main Map class which contains ArrayLists of all stations and connections.  It also parses the JSON file which contains the different stations and connection between them.  The inclusion of station and connection data as JSON data files allows it to be configured using different tools, including the HTML editor that is included within the game scripts for developers.  This makes adjusting the configuration of the map a lot simpler than having to manually enter all information and so saves a considerable amount of time in development.

### Map
This class is responsible for parsing all the station and connection information from a JSON file.
It also contains methods to add stations, junctions and connections to the map. It also contains convenience functions like doesConnectionExist between two stations, getRandomStation, getConnectionsFromStation, getStationByName, getStationFromPosition, createRoute.
#### initialise
This method is used for parsing all stations and connections information in stations.json
Map is also responsible for the implementation of Dijkstra's algorithm to find the shortest path between stations.

### Station and CollisionStation
Station contain simple information about their name, location and if trains are allowed to stop there.  Stations that cannot be stopped at are stored using the CollisionStation class as supposed to the Station class.  This allows for class type checking in code instead of having to test a boolean value, so allowing the code to run faster.  This allows junctions to be treated as both stations and junctions as necessary when rendering code and also separately in terms of gameLogic with collisions and placing trains.

### Connection
Connection is used to represent a train line between stations and collision stations.  This class only stores information about the two stations it connects.  Originally, the connection was also to store trains on it and their positions but due to how the game library regards actors which are being animated, it was not possible to reflect the true position of trains on the connection, so this is instead generated as and when necessary, such as to detect if a collision has occurred.

### Position
Implements IPositionable (which was an interface, now an abstract class). Basically a tuple class of x and y coordinates.


## gameLogic.resource
In the gameLogic.resource package, all resources used in the game are defined and managed, including Trains and Cargo. Powerups are also defined, but not included, if a future group wants to add them.

### Cargo
Cargo contains just the type of cargo, and is used purely cosmetically for nicer goal display.

### Resource
Abstract class that is implemented by Train (and PowerUp).

### ResourceManager 
Resource manager is responsible for reading in the different types of trains which are stored in a JSON file and then randomly generating a new resource each time a new one is needed by a player.  Once this random resource is added to a player it can then be placed at a station and routed to a destination

### SoundManager
Sound manager is responsible for storing and playing the sound effects and music during the game. The sounds are stored as .ogg files and are initialised here. The volume is also handled here.

### Train
Train contains that particular trains location and where it is being routed to, as well any stations it has historically visited.  All this information is used to correctly animate the train on screen to the correct location and then verify that a goal has been completed.  Train is an extension of the Resource class which is used to ensure all resources can be stored within a single array that they player can then select from.  It also allows for checking to ensure the player is complying with the restriction on the number of resources that they can possess at any one time. 
Trains have a different probability of being generated, with better trains appearing much less frequently.

### PowerUp
PowerUp was implemented as a holding class to allow the possibility that trains could be powered up as we discussed in assessment 1.  However, due to time constraints it was not fully implemented and Power-ups are not accessible in game.  This has remained, however as it provides strong groundwork from which other code could be built up and easily integrate with other parts of code to allow power-ups.


## gameLogic.Game
Singleton class, that means only one instance of it can exist during runtime.

The number of players and the maximum amount of turns are defined here.

Used to initialise players and their goals and resources.

Used to get access to GameState, PlayerManager, GoalManager, Map. Broadcasts when the GameState changes.


## gameLogic.GameState
This is an enum which is stored and modified in the Game singleton. The four states are Normal, Animating, Routing and Placing. This allows for the same parts of the game to act differently depending on what state the game is in. For example, TopBarController is responsive to the GameState as it uses this to determine which buttons to show or hide. Also, station dialogs are only launched when the game is in its Normal state, you wouldn’t want the dialog appearing when you’re trying to place or route a train. There is also an event which fires off when the GameState changes (in gameLogic.Game).


## gameLogic.Player
Also part of the main gameLogic package, Player is a representation of each person playing the game.  PlayerManager manages the interfacing between these players and other parts of the game by being able to retrieve the current player and run the necessary code to initiate the changing of players at the end of a turn.  From the individual player it is also possible to access and index of their goals (both current and historic) and all resources that they currently possess.

Also, you can add/remove resources/goals to/from a player.

## gameLogic.test
Contains all the JUnit tests.
## gameLogic.util
Contains a Tuple class.

## Listeners
The interfaces for the listeners we use are defined within gameLogic and are implemented in the front end. These are used to react to events which occur within the logic of the game, and allow different functionality to occur as relevant at different times in the game.  PlayerChangedListener, for example, runs when the player has been changed, whilst GoalListener allows for code to run when a goal may have been completed by a train arriving at it’s destination, and the listener is given  list of stations that the train has visited and on which turn.

Listeners can be added or removed to change functionality at different times.  Multiple listeners can also be attached at any time allowing for a greater range of functionality which can contain references to code not normally accessible from where the listener is called, reducing the amount of classes and subclasses required as well as reducing the amount of dependencies between classes at times, so simplifying the code structure greatly.


