In the Lockstep Framework, the following patterns are used: Setup, Initialize, Simulate, Visualize, and Deactivate.

### Setup

Setup is called once at the beginning of an object's life. LS uses pooling and recycling of certain scripts. Not every process needs to run more than once for recycled objects so Setup is called once at the beginning of its existence.

For example, EffectManager uses Setup to access the database and add the necessary data to a more easily accessible Dictionary. This only needs to happen once so it's done in Setup.

### Initialize

Initialize is called either at the beginning of games or upon activation. It is called every time an agent is unpooled or activated and on several global scripts when a game is started. 
### Simulate

Simulate is the equivalent of FixedUpdate in Unity. It's called every simulation frame.

### Visualize

Visualize is the equivalent of Update in Unity. Use Visualize for handling indeterministic visuals and input handling.

### Deactivate

Deactivate is called at the end of an object's current life. It is called every time an agent is pooled and on several global scripts when the game is ended.

### Execute

Execute is called when a relevant Command can be processed by the script.