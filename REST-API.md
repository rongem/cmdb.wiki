# REST API Documentation
Here you find the object model and the API calls.

## Object model for meta data
### AttributeGroup
An attribute group concentrates attribute types and binds them to item types.

* GroupId: Guid; // UUID and primary key
* GroupName: string; *50 // Name of the attribute group, max. 50 characters long

### AttributeType
An attribute type represents a named property of an configuration item. Every attribute type can only be set once per configuration item. It must be grouped to an attribute group, which is bound to the item type.

* TypeId: Guid;  // UUID and primary key
* TypeName: string; *50 // Name of the attribute type, max 50 characters long
* AttributeGroup: Guid; // Foreign key for attribute group
* RegEx: string *50 // not yet implemented. Planned for making rules for valid attribute values and ranges

### ItemType
An item type represents an object type in the CMDB data model. It has a name, attributes and connections to other items as well as hyperlinks.

* TypeId: Guid; // UUID and primary key
* TypeName: string; *50 // Name of the item type, max 50 characters long
* TypeBackColor: string; *7 // Hashtag and 6 digit color code for displaying the item type, e.g. #0000FF


### ItemTypeAttributeGroupMapping
Mapping table for attribute groups and item types.

* GroupId: Guid; // Foreign key for the attribute group
* ItemTypeId: Guid; // Foreign key for the item type

### ConnectionType
Connection types for connections between exactly two configuration items: the upper item and the lower item.

* ConnTypeId: Guid; // UUID and primary key
* ConnTypeName: string; *50 // Name for the connection from a top-down perspective (from upper to lower item)
* ConnTypeReverseName: string; *50 // Name for the connection from a bottom-up perspective (from lower to upper item)

### ConnectionRule
A connection rule allows connecting two items of different types, and the number of maximum connections in each direction.

* RuleId: Guid; // UUID and primary key
* ItemUpperType: Guid; // Foreign key for the item type of the upper item
* ConnType: Guid; // Foreign key for the connection type
* ItemLowerType: Guid; // Foreign key for the item type of the lower item
* MaxConnectionsToUpper: number; // maximum number of connections allowed from a bottom-up perspective
* MaxConnectionsToLower: number; // maximum number of connections allowed from a top-down perspective

### UserRoleMapping
Tells which user or user group is in which role.
* Username: string; *50 // User or group name, in MS notation DOMAIN\AccountName
* IsGroup: boolean; // Determines whether the name is a group name (true) or a user name (false)
* Role: UserRole; // Role enum:
  * Reader = 0,
  * Editor,
  * Administrator

### MetaData
A collected object with all relevant meta data. This is introduced for performance purposes, since it is much quicker to get all meta data with one roundtrip to the server than with multiple calls for different data.

* attributeGroups: AttributeGroup[];
* attributeTypes: AttributeType[];
* itemTypeAttributeGroupMappings: ItemTypeAttributeGroupMapping[];
* connectionRules: ConnectionRule[];
* connectionTypes: ConnectionType[];
* itemTypes: ItemType[];
* userName: string; // Name of the user that made the REST API call
* userRole: UserRole; // Role of the user that made the REST API call


## Object model for data
### ConfigurationItem

### Connection

### ItemAttribute

### ItemLink

### UserInfo

### FullConfigurationItem

## API calls