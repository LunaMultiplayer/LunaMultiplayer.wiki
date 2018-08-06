### Concepts:

Most of the parts in KSP implement modules. Those modules have fields that define the state of a part.

For example, a solar panel implements the _ModuleDeployablePart_ and that module has the field _currentRotation_ that defines the rotation of that panel (solar panels rotate to follow the position of the sun)
Every time there's a change of that field based on the XML definition interval that new value will be sent to the server, the server will send that new value to the other players and then will patch the XML file of the vessel with this new data. XML patching can be expensive in terms of performance if it's done very often!

### Module sync in LMP

By default all fields of a module that are **not customized** will be synced and relayed to other players every 2,5 seconds **if there's a change** and the minimum server rate is above 2,5s.

Every time a part change is detected it will be displayed in the log.  
Log line example:  
**[LMP]: Detected a part module change. FlightId: {part_flightID} PartName: {part_name} Module: {module_name} Field: {module_field} ValueBefore: {value_before} ValueNow: {value_now}**

### Customizations

You can customize a field of a module and specify the interval or either ignore changes to that part.
To do it, you need to edit the file `NAMEOFTHEMODULE.xml` located in the path `KSP\GameData\LunaMultiPlayer\PartSync`

**IMPORTANT**: Bear in mind that even if you put a sync interval of 100ms the minimum rate is defined **by the server** at the setting **VesselPartsSyncMsInterval**

### Example

Let's say that you're using a mod and you see that a field is synced very often and the value can be synced less frequently without causing much issues.

Just get the needed values from the log message, create a new XML with the module name as filename and customize it as needed.
 
After you've found/created the module you need to insert the fields for it

```XML
<!--This field is ignored because it's not needed at all-->  
<FieldDefinition>  
    <FieldName>Field_1_taken_from_the_log_line</FieldName>  
    <Ignore>true</Ignore>  
</FieldDefinition>  
<!--This field is sent every 60 seconds because it's not so important-->  
<FieldDefinition>  
    <FieldName>Field_2_taken_from_the_log_line</FieldName>  
    <Ignore>false</Ignore>  
    <Interval>60000</Interval>  
</FieldDefinition>  
<!--This field is important to have it updated as often as possible-->  
<FieldDefinition>  
    <FieldName>Field_3_taken_from_the_log_line</FieldName>  
    <Ignore>false</Ignore>  
    <Interval>100</Interval>  
</FieldDefinition>  
```
It's important that the fields names **inside a module** are not repeated.  
Also bear in mind that the `<Interval>` field must be specified in **milliseconds**

### Final notes

- It's a good practice to write an XML comment explaining what a field does and why it has been customized
- The custom XML is read just when you start KSP and the loading screen is rendered.
- If there's any error while reading the XML file the whole module customization will be ignored and an error will be shown in the log.
- If you consider that a field of a module should be ignored or you have a better interval for a part field, please feel free to do a pull request to the [specific file](../blob/master/Client/ModuleStore/XML/), feel free to add customizations for mod part modules aswell or bundle them with your mod
- Feel free to check out existing module customizations if you need more examples
- If you want to ignore a part change at **server level** use the `<ServerIgnore>true</ServerIgnore>` field. For example, syncing the solar panels rotation might be nice for the players but it can take a lot of resources to patch the XML every few milliseconds. If that field is true then the server will just send that change to the other players but not patch the XML file.

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Parts-syncronization?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)