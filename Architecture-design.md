Here is described information about software architecture decisions, structure diagrams, and their dependencies.

# Structure diagram of the project architecture
![structure diagram](https://github.com/EdwardBrave/undertale3DRemake/blob/master/Docs/Structure%20Diagram.png)

The project structure based on [Entitas ECS](https://github.com/sschmid/Entitas-CSharp). In this structure diagram described dependencies between the key modules and systems of the game. Components, Entities and detailed classes ownership are not necessary at that stage, so they are skipped intentionally.

ECS (in chosen realization) is pure, so, is a protected ecosystem. ECS-Unity collaboration realizes with special initialization classes and bindings to external (from ECS point) Unity GameObjects.


In this case, initialization and connection to default Unity events (like Start and Update) provided by the **Game Manager**. All currently needed systems are combined into the **Game Systems** module. It handles each system on every frame update. 

All ECS systems divide on specific contexts: 
 - ***UI*** - contains all user interfaces and windows references and, of course, their logic of interaction and display.
 - ***Input*** -
 - ***Gamemode*** -
 - ***Game*** -
 - ***Data*** -

not complete!