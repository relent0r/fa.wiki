# Default Engineer Manager components

**Creation**
* Location (position)
* Radius
* LocationType (base name)
* ConsumptionUnits ()

**Unused functionality?**
* EnableGroup
* ProductionCheck
* ExperimentalCheck
* AssistCheck
* LowMass
* LowMassRepeatThread
* RestoreMass
* MassCheck
* DisableMassGroup
* EnergyCheck
* DisableEnergyGroup
* LowEnergy
* LowEnergyRepeatThread
* RestoreEnergy
* MassDrainCheck

**Adding units to engineer manager**  
Used for setting EngineerManager data on engineer, sets callbacks on engineers for the following events  

**Removing units from the engineer manager**  
Used for removing units on death, capture etc  

**Reassigning units from one engineer manager to another**  
Used when an engineer needs to be transfered from one manager to another, expansion bases are the only default use case.  

**Callback on destroyed (unit class) ** 
* OnReclaimed
* OnCaptured
* OnKilled  

**Callback on captured (unit class)  **  
* OnCaptured
* OnCapturedNewUnit

**Various utility functions for engineers and the manager ** 

**UnitConstructionFinished callbacks**  
Used when a factory is created so they can be added to the factory manager.  

**Engineer construction functions**  
Used to assigning task, and waiting on task loops. Creates a reliable method of having engineers perform task acquisition.


## Current Weaknesses  
The engineer task acquisition does not take engineer position into account. There is nothing to stop an engineer half a map away picking up a task despite the travel time required being higher than the time to task completion for a local engineer.
Solution : Take travel time to engineer manager into account. Allow the manager to create a request flag when an engineer wanted to pick up a job but was not within range (indicating something could be done if an engineer was available at that location) so that engineer unit builders could be triggered for factories.

### Strategic focus  
There are some general focus areas that a player will perform.  
* Defense  
* Offense  
* Expansion  
* Technology  
* Economy  
  
As players we modify our play styles depending on which focus area we believe we should be taking. The AI depends on builder conditions for these types of manipulations. This is tricky to implement as it is either on or off with no variation.  
Priority functions are another method of manipulating this focus, as it can change the direction of an AI assuming the builders are designed with this in mind.  
The structure manager also needs to be take into account here as it will be controlling various aspects of economy and technology.  

### Map location focus  
Everything that an engineer builds is designed to be based on the radius of the engineer manager. This does not fit with how humans play. I believe this is more an issue with the engineer build functions rather than the manager itself. But the question needs to be asked of what will provide that direction. Should the engineer state machines have dependencies on other systems or should the engineer manager 'relay' information to keep centralized functionality?

The engineer manager currently does not support shifting build power to other bases. There are crude methods like engineer transfer functions. Which will get an engineer from one base to another then join the remote engineer manager. There are a few possible solutions to this. One of them could be label based engineer managers in conjunction with distance based engineer task queries. 
This would allow an engineer manager to exist on a label rather than per expansion marker. It had benefits for large maps with multiple labels. But it would run into potential issues on land maps with single labels due to expansion requirements.  
There are ways to work around this since as players we don't care about all our expansion bases equally. We usually have a main base and another main focus point for production (closer to the enemy). Some AI manipulate the existing framework to have a main base and active expansion to emulate this concepts. But there is still a performance consequence when having many expansion bases on a single label.