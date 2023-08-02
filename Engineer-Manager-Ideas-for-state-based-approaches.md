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


### Current Weaknesses  
The engineer task acquisition does not take engineer position into account. There is nothing to stop an engineer half a map away picking up a task despite the travel time required being higher than the time to task completion for a local engineer.
Solution : Take travel time to engineer manager into account. Allow the manager to create a request flag when an engineer wanted to pick up a job but was not within range (indicating something could be done if an engineer was available at that location) so that engineer unit builders could be triggered for factories.

