# Data model of the Data Center Manager

Even though the CMDB comes with no data model at all, the DCMan needs a data model to work. The data model is fix, but the names of configuration items, attributes or connection types are configurable. You find the settings.json with all the names and color codes in the assets directory.

## Data model overview
![DCMan data model](dcman-data-model.png)

The base types are rooms and models. Rooms have a building name attribute and can hold racks. Models are used for every physical asset type. Additional to the model and manufacturer name and the name of the target asset type, depending on the asset type it holds information about the size of the model, e. g. height units for a rack.

Racks can hold rack mountable assets, which are rack server hardware, blade enclosures, network switches and many more. You can easily [add more types in the program code](Adding-asset-types-to-DCMan).

Blade enclosures have front side and back side slots. Front side slots hold blade server hardware or storage blades, back side slots hold network switches (interconnects) or blade appliances like management modules.

Blade and rack server hardware can have provisionable systems like servers, bare metal hypervisors or software appliances (like a firewall or a NAS system).

## First run
When running the DCMan for the first time, you must use credentials with the admin role in the CMDB backend. At every startup, DCMan compares the data model present in the CMDB with its own data model, and if necessary, it creates all the meta data it needs. For subsequent starts credentials with editor role suffice.