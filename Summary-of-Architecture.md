The sample program contains the following modules:
- [Unity](#unity)
  - [Agent](#agent)
  - [Task](#task)
  - [Environment](#environment)
- [Python](#python)
  - [Cognitive](#cognitive) (cognitive architecture definition)
  - [ML](#ml) (cognitive architecture module implementation)
- [External Library](#external-library)
  - [CherryPy](#cherrypy)
  - [BriCA V1](#brica-v1)

## Class Diagram

![ClassDiagram](https://preview.ibb.co/n4JPRa/LIS_Class_Diagram.png)

## Unity
Unity is used for the learning environment.  An agent in a Unity scene as an HTTP client communicates with a server written as a Python script.  HTTP requests sent from Unity are of the following types:

|Method    |Path        |Action                                         |
|:--------|:----------|:--------------------------------------------|
|POST     |/create/:id| Create an agent with the name `:id`             |
|POST     |/step/:id  | Execute 1 step for the agent with the name `:id`      |
|POST     |/reset/:id | Terminate an episode of the agent with the name `:id`    |
|POST     |/flush/:id | Initialize the agent with the name `:id`         |

Tasks are implemented for scenes so that you need not alter the code with Unity.  In case you do, please refer to the following description and the class diagram above. * We do not guarantee nor support code you altered.

### Agent
The Agent object within the Environment object of a scene has the following elements:
- AgentSensor sensor
- AgentController controller
- AgentBehaviour behaviour

AgentSensor recieves images from the cameras tied to Agent.
By default, an RGB camera and depth camera are equipped.

AgentController controls Agent. 
Depending on the value of the action returned from the server, it performs three types of actions: "0": right turn, "1": left turn, "2": straight ahead; if the `ManualOverride` option is enabled, you can make it turn left and right with the left and right arrow keys and go straight with the up arrow key.

Agent behavior is defined in AgentBehaviour. It is in fact an HTTP client.  It sends a Create request to the server when a scene is initialized. After that, it sends a Step request for every frame unless being called, and if Action is returned from the server, calls AgentController based on that action to move Agent.

### Task
A class inheriting the Task class is implemented to define a task for each scene.
A subclass of Task must override the following:
- Name() to return the current task name
- Next() to return the next scene name
- Success() to tell if the task has been successful
- Failure() to tell if the task ended in a failure
- Done(int, int) to tell the end of the task

Task has Agent as a member variable and the following can be defined as needed:
- Initialize()
- OnRewardCollision() to process collision with reward
- Punishment() to issue negative reward for each frame

### Environment
In Environment, task execution, branching, etc. are performed. It retains the numbers of success and failure to pass them to Done (int, int), and if true returns, it switches to the scene defined by Next ().

## Python
### Cognitive
In the Cognitive package, elements of the cognitive architecture are defined; including modules defining BriCA Components, an interpreter to build an Agent based on the WBRA definition file, and a service issuing actions such as learning and execution for the Agent.

In cognitive.module, elements required for WBRA are defined as BriCA Components.

- VVCComponent
  - A model of ventral visual cortex with a feature extractor implemented as CNN
- BGComponent
  - A model of the Basal Ganglia with Q-Network
- UBComponent
  - A model of Hippocampus with the Experience class implementing replay
  - Umataro Box (after Tenma Umataro, the creator of AstroBoy and a Hippocampus researcher)
- FLComponent
  - A model of Frontal Lobe, controlling action and rewards

The following are defined as I/O components with the environment.
- RBComponent
  - RB for Reward Box; passes rewards to FL and BG.
- V1Compnent
  - Primary visual cortex; passes images from the environment (observation) to VCC.
- MOComponent
  - MO for Motor Output; returns actions selected in BG to the environment via FL.

※ RB, V1, and MOComponent are not defined as classes but described in the WBRA definition file.

The connections among them are defined in [the WBRA definition file](https://github.com/wbap/lis2017/blob/develop/agent/config/WholeBrainReferenceArchitecture.json) to be instantiated by BriCA Language Interpreter.

### ML
Machine learning algorithms are implemented for the cognitive architecture.

- CnnFeatureExtractor
  - Pre-trained CNN for image feature extraction
- QNet
  - Standard Q-Network for reinforcement learning
- Experience
  - Hippocampal model to be modified in the hackathon

Hackasson participants are required to change the implementation of Experience to take on tasks in the Unity environment. The prescribed task can be solved by implementing functions of Hippocampus.
To Experience, the following information is given:
- Current state
- Previous state
- Current reward
- Last action
- Odometry (option)

As a state, an image from the RGB camera and another from the depth camera are given.

## External Library
### CherryPy
The HTTP server is implemented with CherryPy, with four endpoints listed in [Unity](#unity).

### BriCA V1
Cognitive architecture runs with [BriCA V1](https://github.com/wbap/BriCA1/tree/devel), used as a wrapper to construct it based on WBRA.