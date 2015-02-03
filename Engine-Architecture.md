#Engine Architecture & Rationale#

##Basic Engine Architecture##
![Engine Architecture](http://s7.postimg.org/hpz8a3py3/Engine_Architecture.png)

The basic layout of the engine follows the principle of a layered design for maximum portability and maximum re-usability. The principle here is that any layer may talk only to the layer beneath it. For example, the Game Layer may talk to the Engine Layer, though it may not talk to the Framework Layer, and the Engine Layer may not talk to the Game Layer (At least directly).

As you can see, it therefore follows naturally that the Engine itself is fully re-usable - it does not know or care what game is attached to the top of it. It also should be easily seen that the game does not know or care which framework or SDK is being used. For example, when rendering the game, the only thing it cares for it that the engine is capable of drawing objects to the screen - whether it is being drawn by our own openGL renderer, some other openGL implementation, a directX implementation or indeed any other graphics-capable framework. This means we can 'unplug' the engine from its Windows framework and simply 'plug in' the additional PS3 components as we need them.

##Further Engine Breakdown##
![Engine Breakdown](http://s27.postimg.org/mrc1amejn/Engine_Breakdown.png)

This shows a still very high-level breakdown of the engine architecture, breaking each layer down into more manageable sections. These are outlined below:

###SDK Layer###

This layer is responsible for any platform specific implementations required.
* Windows Renderer: This is responsible for rendering the game on a Windows 7 PC.
* PS3 Renderer: This is responsible for the rendering of the game on the PlayStation 3.

###Framework Layer###

This layer is responsible for all shared platform lower level implementation code.
* Graphics: This is responsible for rendering the game.
* Physics: The game's physics engine.
* User Interface: Responsible for polling/reading the user input: Mouse/Keyboard/Gamepad etc.
* Common: A collection of classes that are needed by many classes throughout the framework & engine layer. Vector3, Matrix, Rectangle, Cube etc.
* Audio: Responsible for playing backing tracks & sound effects.
* Resource Manager: Responsible for loading & unloading textures, meshes, audio effects etc.
* Debug: Responsible for keeping track of key information for display to the screen, and for logging important events for debugging.
* Loop Manager: The game's entry & exit point, and the main drive behind the game. Responsible for starting any threads necessary, keeping those threads running at the desired frame-rate for each one  and cleaning up at the end of the program.
* AI: Responsible for running AI algorithms.

###Engine Layer###

This layer is responsible for tying together the framework that is actually doing the simulation & rendering, and the Game Layer which is dictating the things to be simulated & rendered.
* Game State Manager: Holds references to each area of the framework. Responsible for knowing which Game Screen(s) are currently active, and for switching between these as required. Also responsible for holding key state information about the game - playing/loading/paused etc.
* Game Screen: Abstract class that is required to be implemented for each unique screen in the game. There may be more than one screen active at any one time - in fact there probably will be since it is easier to implement the Main Game screen and the HUD screen as separate screens, and simply draw the HUD over the Main Game Screen. How this is optimised in the graphics engine is not the responsibility of the Game Layer or its programmer(s).

###Game Layer###

The actual game itself, this layer is responsible for gameplay. It dictates through the engine where objects should be drawn, how they should be updated by the engine etc.
* Menu System: Responsible for allowing the player to start/exit the game in a civilised manner, as well as change any options that may be present, view High-Scores, credits etc.
* Main Game: All the main game logic & the screen that presents the results to the player.
* HUD: Responsible for displaying information to the player such as score, time remaining etc.