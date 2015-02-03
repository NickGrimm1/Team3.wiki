#Engine Architecture & Rationale#

##Basic Engine Architecture##
![Engine Architecture](http://s7.postimg.org/hpz8a3py3/Engine_Architecture.png)

The basic layout of the engine follows the principle of a layered design for maximum portability and maximum re-usability. The principle here is that any layer may talk only to the layer beneath it. For example, the Game Layer may talk to the Engine Layer, though it may not talk to the Framework Layer, and the Engine Layer may not talk to the Game Layer (At least directly).

As you can see, it therefore follows naturally that the Engine itself is fully re-usable - it does not know or care what game is attached to the top of it. It also should be easily seen that the game does not know or care which framework or SDK is being used. For example, when rendering the game, the only thing it cares for it that the engine is capable of drawing objects to the screen - whether it is being drawn by our own openGL renderer, some other openGL implementation, a directX implementation or indeed any other graphics-capable framework. This means we can 'unplug' the engine from its Windows framework and simply 'plug in' the additional PS3 components as we need them.

##Further Engine Breakdown##
![Engine Breakdown]()


