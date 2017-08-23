The structure of this repository:
- [Unity](#unity)
  - [Agent](#agent)
  - [Task](#task)
  - [Environment](#environment)
- [Python](#python)
  - [Cognitive](#cognitive) (cognitive architecture definition)
  - [ML](#ml) (cognitive architecture module implementation)
- [External Library](#ExternalLibrary)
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