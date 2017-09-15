This tutorial will help you understand how to organize your scene when using Agents in your Unity environment.

## ML-Agents Game Objects

There are three kinds of game objects you need to include in your scene in order to use Unity ML-Agents:
 * Academy  
 * Brain  
 * Agents  

#### Keep in mind :   
 * There can only be one Academy game object in a scene.   
 * You can have multiple Brain game objects but they must be child of the Academy game object.  

#### Here is an example of what your scene hierarchy should look like :  

![Scene Hierarchy](../raw/master/images/scene-hierarchy.png)

### Functionality

#### The Academy
The Academy is responsible for synchronizing the environment. For this reason there can only be one in the scene. The Academy is also used to determine how fast the simulation is going, its quality and what should be the display's resolution.
The Academy modifies the environment at every step and every reset according to the logic defined in `AcademyStep()` and `AcademyReset()`.      
The academy coordinates the Brains which is why all brain game objects should be child of the Academy.

#### The Brain
There can be multiple brains in the same scene and multiple agents can subscribe to the same brain. When multiple agents subscribe to a same brain, the decision process they follow will be the same. This does not mean their actions will necessarily be the same since the Brain makes decisions based on the individual state of the agent.

#### The Agent
There can be as many Agents of as many types as you like in the scene. Type here refers to "clones" of the agent, which mean their implementation of `Agents.cs` is the same. Keep in mind that the state size and action size of each agent must match the brain's parameters.  

