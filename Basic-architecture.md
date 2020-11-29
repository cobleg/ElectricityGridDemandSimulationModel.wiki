# Basic architecture
The following diagram illustrates the top-level architecture for the simulation model:
![Image](https://user-images.githubusercontent.com/12679038/100529919-05f52f80-3227-11eb-8c8a-dcb3dd5401a4.JPG)

The Built Environment consists of fixed-point electricity consumption points. These can be dwellings, commercial buildings, electric charging stations etc. Given that grid planning is largely about defining the fixed-point connections to the grid, it seems sensible to start with this first.

Once the Built Environment is constructed, we can proceed to define the Inhabitants and Choices. In this module, the inhabitants are defined as agents and occupy each fixed-point. There are multiple classes of Inhabitant agent. The base class of Inhabitant agent defines all of the attributes that are common across all classes of Inhabitant agent. Each class then embodies additional attributes or behaviours that make each class distinct from others. The main distinction is the choices/decisions made in relation to adopting electricity-using and/or electricity-producing technology. 

Note that each discrete technology can also be defined as an agent. Selected technologies, such as Solar PV/DER systems will be defined as agents since these are of special interest. Other significant technologies such as refrigerators and air-conditioning systems may also be of particular interest due to the step-change impact at the Inhabitant agent level. Technologies that are common, have a small impact on load profile may well be lumped together to define a base level of electricity use (e.g. smartphones, televisions, dishwashers etc) by class of Inhabitant agent. The main criteria would be the universality of the adoption of these items and the small impact on load profile at the individual Inhabitant agent level.

Once the Inhabitants and Choices are defined, we move on to define the rules and behaviours that determine how Inhabitants use the electricity-using or electricity-producing technology that they operate. Some of these will be driven by weather variables such as sunlight and temperature without intervention or over-ride from the Inhabitant agents. Others will be controlled exclusively by Inhabitant agents, such as televisions and other entertainment devices.

Once all of these modules have been defined and coded, the construction of the simulation engine will be completed.

