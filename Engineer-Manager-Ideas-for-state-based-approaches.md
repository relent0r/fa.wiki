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

**AddUnit**  
Units that need to be added to the engineermanager.  
Used for setting EngineerManager data on engineer, sets callbacks on engineers for the following events  

Callback on destroyed (unit class)  
* OnReclaimed
* OnCaptured
* OnKilled  

Callback on captured (unit class)    
* OnCaptured
* OnCapturedNewUnit

