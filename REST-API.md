# REST API Documentation
Here you find the object model and the API calls.

## Object model
### AttributeGroup
An attribute group concentrates attribute types and binds them to item types.

* GroupId: Guid; // UUID and primary key
* GroupName: string; *50 // Name of the attribute group, max. 50 characters long

### AttributeType
An attribute type represents a named property of an configuration item. Every attribute type can only be set once per configuration item. It must be grouped to an attribute group, which is bound to the item type.

* TypeId: Guid;  // UUID and primary key
* TypeName: string; *50 // Name of the attribute type, max 50 characters long
* AttributeGroup: Guid; // Foreign key for attribute group



## API calls