LSAgent is the essence of agents. To create an agent, create an empty GameObject and add the LSAgent component. Also create a sphere and child it under the agent so we can visualize it.

<img src= "http://imgur.com/306VVfX.png" width = 500>

Change the LSBody shape to Circle to give the agent substance.

<img src= "http://imgur.com/5fjV835.png" width = 500>

Add HeightSet and Health components. HeightSet allows the unit to stay above terrain and Health allows it to be targeted and killed by TestAgent. 

<img src= "http://imgur.com/EGBejAg.png" width = 500>

Make a prefab for the new agent then set it up in the database so LS can spawn it. The name must be unique from other agents in the database. I chose TutorialAgent.

<img src= "http://imgur.com/PNU9d5j.png" width = 500>

Set AutoSpawner in Manager to automatically spawn the agent.

<img src= "http://imgur.com/O1KdjHW.png" width = 500>

Start up the game and watch your new, helpless TutorialAgents die to TestAgents!