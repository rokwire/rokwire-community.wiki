## Capability definition
A basic definition of a capability can be found in the [Rokwire dictionary](https://github.com/rokwire/rokwire-community/wiki/Rokwire-Dictionary). Capabilities provide new abilities to a Rokwire powered app. A single capability is built upon a building block, or hosted via external web application. However, a capability can have multiple types of user interfaces based on user preferences. In short, capabilities allow you to be in control of your own experience! The relationship between building blocks, capabilities, and talents can be found in following diagram:

<p align=center>
<img src = "https://github.com/rokwire/rokwire-community/blob/master/Media%20Assets/high-level-architecture.png">
</p>

Here is a table of present and future building blocks. Future capabilities are denoted as "proposed":

|    Capability            |     Contributor    |   Dependency      |  
|--------------------------|--------------------|-------------------|
|   Dining/Meal Plan       |     Internal       |   Web service     |
|   Laundry                |     Internal       |   Web service     | 
|   Financial Transactions |     Internal       |   Web service     |
|   Converge               |     Alchemy/NCSA   |   Building Block  |
|   iClicker               |     Proposed       |   Building Block  |
|   MTD Scheduler          |     Proposed       |   Building Block  |

For external developers, we have have more advanced capabilities with varying degrees of integration with the Rokwire platform. These include:

* third-party integrations and systems.

* vendor integrations.

* external integrations. 

Capabilities can be either open- or closed-source. All closed-source capabilities must undergo a cursory community review. One example of an existing Rokwire capability for potential developers is the [Converge engine](https://www.converge-engine.com/), which is a recommender system that can operate on top of multiple building blocks.

## Submitting Capabilities
Once you have developed your capability, please submit to the Rokwire Community using our [packager interface](https://github.com/rokwire/rokwire-community/wiki/Contributions-Packager).