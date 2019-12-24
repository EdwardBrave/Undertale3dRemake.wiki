Here is described information about software architecture decisions, structure diagrams, and their dependencies.

# Structure diagram of the project architecture
![structure diagram](https://github.com/EdwardBrave/undertale3DRemake/blob/master/Docs/Structure%20Diagram.png)

The project structure based on [the Entitas ECS](https://github.com/sschmid/Entitas-CSharp). In this structure diagram described dependencies between the key modules and systems of the game. Components, Entities and detailed classes ownership are not necessary at that stage, so they are skipped intentionally.

ECS (in chosen realization) is pure, so, is a protected ecosystem. ECS-Unity collaboration realizes with special initialization classes and bindings to external (from ECS point) Unity GameObjects.


In this case, initialization and connection to default Unity events (like Start and Update) provided by the **Game Manager**. All currently needed systems are combined into the **Game Systems** module. It handles each system on every frame update. 

All ECS systems divide on specific contexts: 
 - ***UI*** - contains all user interfaces and windows references and, of course, their logic of interaction and display.
 - ***Input*** - contains all event handling systems (UI Events, mouse events, interaction with keyboard and controllers).
 - ***GameMode*** - contains systems of game logic, rules and behavior (game scenes managing, launching cut-scenes, track a game process, etc.).
 - ***Game*** - contains all interactable objects of the environment including the player, NPCs, mobs, bosses, items, walls, switches, buttons, etc.
 - ***Data*** - contains configurations, prefabs, settings other data files and save/load data systems.

Here also designed the flexible ECS UI interaction provided by **UI Event Handler**. It contains a list of static methods that may be used in *Unity Button OnClick()* event. It allows implementing different activities with interfaces (open, close, refresh, change values, etc.), a game process by sending defined messages right to the entities and generate specific events for future actions without writing any code. With this feature, UX/UI designers can create adaptive interfaces and embed them into the project by themselves!

And even more! Every window may have bonded fields (images and texts) that can be changed every time with some of the pre-created **UI bindings data files**. This functionality provides by a *special MonoBehavoir component* (added to a parent GameObject of a window by UX/UI designer) with references on fields for binding and by **UI Binding System** that actually changes data in bonded fields. During changing all data can be checked by **Locale System** and, in turn, replaced according to chosen localization. **Window system** store a reference on UI element and all it additional information (like initialize position, MonoBehavoir binding component reference, current UI binding data file and other).

**Save System** and **Load System** implements the save/load mechanism of the game. They are reacting on different *Game Mode* events and keep the player progress in save and always up to date. Also *Data context* includes a direct reference on additional prefabs and scriptable objects that can be used by every other system from any context.

### *Game* and *GameMode* contexts are still in progress and will be described in future updates.