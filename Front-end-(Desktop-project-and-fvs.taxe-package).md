# Desktop project
This package/project is given by default by libgdx and only contains one class (DesktopLauncher). The library supports launches for mobile and web, if we wanted to support this they could also have their own separate project, and this split allows for any platform specific code to remain separate, for example android notifications could go in an Android package if we wanted to support that platform.

Used to set the title, icons and size of the desktop window. Our TaxeGame is called from here in a LwjglApplication wrapper.


# LibGdx components
## Screens
Screens span the whole window, the current screen is set via TaxeGame, and this screen has a render() method which is called every frame. Our first screen, MainMenuScreen is very simple. One of them changes the screen to InstructionsScreen, which displays the instructions to the player, the other changes the screen to GameScreen, which is the only screen used to play the game.

## Actors
Actors are the view components in libgdx. Which in our use case is mainly for buttons and images. Actors have built in functionality for handling clicks and mouse hover events which we have used.

## Stage
Actors are added to a Stage, which is stored in the GameScreen. Each passing frame calls GameScreen.render() which calls Stage.draw(). This then iterates through each actor stored in the stage container, and calls Actor.act(). The stage knows how much time has passed since the last frame, and passes this information on to the actors which can then use this to work out how much they should move by (if they happen to be moving).

# fvs.taxe
## TaxeGame
When TaxeGame is created then different fonts are created, SpriteBatch and ShapeRenderer initialised and the screen is set to the MainMenuScreen to which TaxeGame is passed as an argument.

## MainMenuScreen
This screen just displays Start game and Exit game buttons/rectangles. This screen is implemented without actors and stages. Everything is rendered solely using SpriteBatch and ShapeRenderer.
When Start game button is clicked then the screen is set to GameScreen.

## GameScreen
This is where all the magic happens. This screen is used for all of the game. In constructor all the skins, stages, dialogs, controllers etc are initialised.

The render function is responsible for rendering all of the not actor/stage related things and also calling the act and draw methods of the stage.


## fvs.taxe.actor
Our custom actors extend the Image class which is an actor itself. All our actors sizes and textures are set in these actors as well.
### StationActor and CollisionStationActor
Very straight-forward. In the constructor the constructor of Image is called with our desired texture. Listeners to StationActor are added in StationController for handling clicks and hovering.
### TrainActor
More complex custom actor. Constructor takes Train as an argument from where we get the paths to the left and right images of that train, these images are stored as Drawable in this class to enable the trains in the game to face either left or right.
Around the actor the bounds (as a Rectangle) are being constantly updated to enable collision detection.
This class is also responsible for knowing and updating the facing direction of the train.
### StopActor, StopSignActor and GasPumpActor
The most straight-forward actors. They are only responsible for showing a picture, and do not need to handle clicks etc.


## fvs.taxe.controller
### Context
This is created in the TaxeGame class, and passed through to all of the controllers. It is basically a global state that stores the most crucial objects in it like Game (gameLogic), Skin, TaxeGame, Stage and RouteController and InfoController. This class is create for accessing things that are used in many places, but we've been very cautious about adding things to it to not make it a badly designed God class.

I would argue the following are justified in being in the class because of their extensive use in a wide variety of locations:

* TaxeGame - as this class contains batches for writing text and drawing images on the screen, it is also used in a few places
* Stage - many controllers need access to the stage to add the variety of actors which they create
* Skin - Dialogs, buttons and tooltips all need access to the skin file to define their colouring and fonts, we used the default libgdx skin
* Game - Game is a singleton. My reasoning behind adding this to the context class rather than letting callers get access to it via its getInstance() was to reduce calls to that method, although this doesn’t stop the class being a singleton, it has made it easier to refactor Game into a normal class, which we like to think we would have done if we had more time.

The two controllers which are stored in Context do have reasons for being there, but it is still a bit of a code smell. InfoController is in Context because it contains two methods for giving feedback to the user (the dialogs which appear in the right bar and the dialog message which appears at the top). These are used in a variety of places: goal completion, clicking an invalid route, changing the turn, showing the speed of a train as well as junction failure, border control and goal completion.

The other controller stored is RouteController:
Currently the station actor has a click listener which opens a dialog asking which train you want to manage, the train buttons in this dialog have click listeners attached to launch the train’s manage dialog. Then if you click the route button, it informs the RouteController to begin routing mode.

An improvement could be the click of the routing would publish some StartRouting event in a location “high up” enough that RouteController could have access to it and subscribe.

### Other controllers
In general our controllers are responsible for:
* creating and manipulating Actors
* dealing with user interactions
* displaying textual information on screen

GoalController and ResourceController provide information about the current users goals and resources (trains) on screen for the player to see and interact with. StationController provides information about all stations and junctions on the map, generating the actors which represent each, whilst TrainController handles the display of trains at stations and on routes around the map. TrainMoveController, however, handles the movement of trains between stations by applying actions to them, and RoutingController handles the user interactions necessary to route the train to the correct location. InfoController handles the display of the bar seen at the top of all screens and provides an interface for other controllers to utilise its functionality.

## fvs.taxe.dialog
Dialogs are used to present the player with information and then take one of multiple actions based on it.  For instance, at a Station with trains at it the user will see a list of all trains at the station and then be able to select a train to interact with. Separate classes are used for each in-game dialog, for easier maintenance, e.g. DialogEndGame and DialogResourceTrain. Dialogs are usually instantiated within a click event which is attached in a Controller, for example when StationActors are created, a click event is attached which will instantiate a DialogStationMultitrain.





