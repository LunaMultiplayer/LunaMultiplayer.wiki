### Concepts:

Most of the parts in KSP implement modules. Those modules have fields that define the state of a part.

For example, a solar panel implements the _ModuleDeployablePart_ and that module has the field _currentRotation_ that defines the rotation of that panel (solar panels rotate to follow the position of the sun)

### Module sync in LMP

By default all parts that are not customized are synced every 2,5 seconds.
This means that every change a part experiments will be synced to the server and relayed to other clients every 2,5s

Every time a part change is detected it will be displayed in the log.  
Example:  
**[LMP]: Detected a part module change. FlightId: {part_flightID} PartName: {part_name} Module: {module_name} Field: {module_field}**

### Customizations

You can customize a field of a module and specify the interval or either ignore changes to that part.
To do taht you need to edit the file `PartsBehaviour.xml` located in the path `KSP\GameData\LunaMultiPlayer\PartSync`

**IMPORTANT**: Bear in mind that even if you put a sync interval of 100ms the minimum rate is defined **by the server** at the setting **VesselPartsSyncMsInterval**

### Final notes

If you consider that a field module should be ignored or you have a better customization of a part field, please feel free to do a pull request to the [following file](../blob/master/Client/ModuleStore/XML/PartsBehaviour.xml)