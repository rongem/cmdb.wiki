# REST API object model documentation
This describes object model of the REST API.

## Object model for meta data
### AttributeGroup
An attribute group concentrates attribute types and binds them to item types.

* GroupId: Guid; // UUID and primary key
* GroupName: string; *50 // Name of the attribute group, max. 50 characters long

#### API version 2
* id: string; // MongoID and primary key
* name: string; // Name of the attribute group

### AttributeType
An attribute type represents a named property of an configuration item. Every attribute type can only be set once per configuration item. It must be grouped to an attribute group, which is bound to the item type.

* TypeId: Guid;  // UUID and primary key
* TypeName: string; *50 // Name of the attribute type, max 50 characters long
* AttributeGroup: Guid; // Foreign key for attribute group
* ValidationExpression: string *200 // Regular Expression rules for valid attribute values and ranges

#### API version 2
* id: string; // MongoID and primary key
* name: string; // Name of the attribute group
* attributeGroupId: string; // MongoID and and foreign key to the attribute group
* attributeGroupName?: string; // Populated name of the attribute group for convenience, not used for requests
* validationExpression: string; // Regular Expression rules for valid attribute values and ranges

### ItemType
An item type represents an object type in the CMDB data model. It has a name, attributes and connections to other items as well as hyperlinks.

* TypeId: Guid; // UUID and primary key
* TypeName: string; *50 // Name of the item type, max 50 characters long
* TypeBackColor: string; *7 // Hash and 6 digit color code for displaying the item type, e.g. #0000FF

#### API version 2
* id: string; // MongoID and primary key
* name: string; // Name of the attribute group
* backColor: string; // Hash and 6 digit hex color code for displaying the item type, e.g. #0000FF
* attributeGroups?: AttributeGroup[]; Container for all attribute groups mapped to the item

### ItemTypeAttributeGroupMapping
Mapping table for attribute groups and item types.

* GroupId: Guid; // Foreign key for the attribute group
* ItemTypeId: Guid; // Foreign key for the item type

#### API version 2
This object and its methods are deprecated, since the functionality is being moved into item types.
* attributeGroupId: Guid; // Foreign key for the attribute group
* itemTypeId: Guid; // Foreign key for the item type

### ConnectionType
Connection types for connections between exactly two configuration items: the upper item and the lower item.

* ConnTypeId: Guid; // UUID and primary key
* ConnTypeName: string; *50 // Name for the connection from a top-down perspective (from upper to lower item)
* ConnTypeReverseName: string; *50 // Name for the connection from a bottom-up perspective (from lower to upper item)

#### API version 2
* id: string; // MongoID and primary key
* name: string; // Name for the connection from a top-down perspective (from upper to lower item)
* reverseName: string; // Name for the connection from a bottom-up perspective (from lower to upper item)

### ConnectionRule
A connection rule allows connecting two items of different types, and the number of maximum connections in each direction.

* RuleId: Guid; // UUID and primary key
* ItemUpperType: Guid; // Foreign key for the item type of the upper item
* ConnType: Guid; // Foreign key for the connection type
* ItemLowerType: Guid; // Foreign key for the item type of the lower item
* MaxConnectionsToUpper: number; // maximum number of connections allowed from a bottom-up perspective
* MaxConnectionsToLower: number; // maximum number of connections allowed from a top-down perspective
* ValidationExpression: string *200 // Regular Expression rules for valid connection description values and ranges

#### API version 2
* id: string; // MongoID and primary key
* upperItemTypeId: string; // Foreign key for the item type of the upper item
* connectionTypeId: string; // Foreign key for the connection type
* lowerItemTypeId: string; // Foreign key for the item type of the lower item
* maxConnectionsToUpper: number; // maximum number of connections allowed from a bottom-up perspective
* maxConnectionsToLower: number; // maximum number of connections allowed from a top-down perspective
* validationExpression: string; // Regular Expression rules for valid connection description values and ranges

### UserRoleMapping
Tells which user or user group is in which role.
* Username: string; *50 // User or group name, in MS notation DOMAIN\AccountName
* IsGroup: boolean; // Determines whether the name is a group name (true) or a user name (false)
* Role: UserRole; // Role enum:
  * Reader = 0,
  * Editor,
  * Administrator

#### API version 2: UserInfo
* accountName: string; // Account name, for NTLM DOMAIN\AccountName
* role!: number; // Role enum:
  * Reader = 0,
  * Editor = 1,
  * Administrator = 2

### MetaData
A collected object with all relevant meta data. This is introduced for performance purposes, since it is much quicker to get all meta data with one roundtrip to the server than with multiple calls for different data. Identical in version 2.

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
The configuration item is the main object in the CMDB. Everything is connected to the configuration item, and items can be connected to each other.

* ItemId: Guid; // UUID and primary key
* ItemType: Guid; // Foreigh key for the item type
* TypeName?: string; // Name of the item type that belongs to the id referenced with the foreign key. Filled for convenience when retrieving item data.
* ItemName: string; *50 // Name of the item. Must be unique per item type. Max. 50 characters
* ItemLastChange: number; // Last change time of the item in Unix ticks, one of its attributes or connections.
* ItemVersion: number; // The version of the item. Every change of the name increments this by one. Start with 0.
* ResponsibleUsers?: string[]; // Array with the user tokens responsible for the item. Filled for convenience when retrieving item data.

#### API version 2
* id: string; // MongoID and primary key
* typeId: string; // Foreigh key for the item type
* type?: string; // Name of the item type that belongs to the id referenced with the foreign key. Filled for convenience when retrieving item data, but not used in requests.
* name: string; // Name of the item. Must be unique per item type.
* lastChange?: Date; // Last change time of the item, one of its attributes or connections.
* version?: number; // The version of the item. Every change of the name, attributes, links or responsibilities increments this by one. Starts with 0.
* attributes?: ItemAttribute[]; // List of all item attributes. Only one attribute of each allowed type can be set in each item.
* links?: ItemLink[]; // List of all links belonging to the item. Each URL must be used only once per item.
* responsibleUsers?: string[]; // List of users' account names that are responsible for the item.

### ItemAttribute
An attribute is a property of an item. Each item can have only one attribute of each attribute type.

* AttributeId: Guid; // UUID and primary key
* ItemId: Guid; // Foreign key of the configuration item the attribute belongs to
* AttributeTypeId: Guid; // Foreign key of the attribute type the attribute is of
* AttributeTypeName: string; // Name of the attribute type. Filled for convenience when retrieving the attribute
* AttributeValue: string; *100 // Value of the attribute.
* AttributeLastChange: number; // Date and time of the last change of the attribute in Unix ticks
* AttributeVersion: number; // Starting from 0 the version of the attribute value. Each change increments this value by 1.

#### API version 2
id: string; // MongoID and primary key
itemId: string; // Foreign key of the item. May be removed, since it looks redundant.
typeId: string; // Foreign key for the attribute type.
type?: string; // Name of the attribute type. Filled for convenience when retrieving the attribute, but not used in requests.
value: string; // Value of the attribute

### ItemLink
Hyperlink for a configuration item that can point to any URL

* LinkId: Guid; // UUID and primary key
* ItemId: Guid; // Foreign key for the configuration item this link belongs to
* LinkURI: string; *500 // URI for the link. Max 500 characters long.
* LinkDescription: string; *500 // Description that is being displayed. Max 500 characters long.

#### API version 2
* id: string; // MongoID and primary key
* itemId: string; // Foreign key of the item. May be removed, since it looks redundant.
* uri: string; // URL of the link.
* description: string; // Description for the link

### Connection
A connection between two configuration items. There is always an upper and a lower item. The connection can have its own description.

* ConnId: Guid; // UUID and primary key
* ConnType: Guid; // Foreign key of the connection type. Filled for convenience from the connection rule used.
* ConnUpperItem: Guid; // Foreign key of the upper configuration item
* ConnLowerItem: Guid; // Foreign key of the lower configuration item
* RuleId: Guid; // Foreign key of the connection rule this connections was built with
* Description: string; *100 // Description of the connection. Max 100 characters

#### API version 2
* id: string; // MongoID and primary key
* typeId: string; // Foreign key of the connection type. Filled for convenience from the connection rule used. Maybe not relevant for requests, but validated at the moment.
* upperItemId: string; // Foreign key of the upper configuration item
* lowerItemId: string; // Foreign key of the lower configuration item
* ruleId: string; // Foreign key of the connection rule this connections was built with
* description: string; // Description of the connection.


### UserInfo
Detailled information from the windows domain about a responsible user.

* DisplayName: string; // LDAP display name
* AccountName: string; // SAM account name
* Mail: string; // Mail address
* Phone: string; // Telephone number
* Office: string; // Physical delivery address

#### API version 2
See UserRoleMapping for this object

### ItemResponsibility
Short information about responsible user token. No longer needed in version 2.
 * ItemId: Guid // UUID of the configuration item
 * ResponsibleToken: string // user token of the responsible person

### Item
Full Configuration items contain all the attributes, links, responsibilites and connections and connected items. They are for performance reasons, since it would take several roundtrips to retrieve all the data for one item. They also offer a more JavaScript like naming.

 * id: Guid // UUID and primary key
 * type: string *50 // name of the item type
 * typeId: Guid // UUID of the item type
 * name: string *50 // name of the configuration item, unique for each type
 * color: string *7 // color code of the item type
 * attributes: Attribute[] // list of all attributes of that item
 * connectionsToUpper: Connection[] // list of all connections and connected items above the current item
 * connectionsToLower: Connection[] // list of all connections and connected items below the current item
 * links: Link[] // list of all links belonging to the item
 * responsibilities: Responsibility[] // list of all responsible user tokens for the item
 * lastChange: number // Unix ticks of date and time when the item or one of its attributes was changed
 * version: number // version of the item. Is counted up whenever the name changes
 * userIsResponsible: boolean // Whether the current user is responsible for the item or not

#### Attribute (Item)
 * id: Guid // UUID and primary key of the attribute
 * typeId: Guid // UUID and primary key of the attribute type
 * type: string // name of the attribute type
 * value: string // attribute value
 * lastChange: number // Unix ticks of the date and time when the attribute value was changed
 * version: number: // version of the attribute. Is counted up whenever the value changes

#### Connection (Item)
 * id: Guid // UUID and primary key of the connection
 * targetId: Guid // UUID and primary key of the connected item
 * targetTypeId: Guid // UUID and primary key of the item type of the connected item
 * targetType: string // name of the item type of the connected item
 * targetName: string // name of the connected item
 * targetColor: string // color code of the item type of the connected item
 * connectionType: string // name of the connection type
 * typeId: Guid // UUID and primary key of the connection type
 * ruleId: Guid // UUID and primary key of the connection rule
 * description: string // description of the connection

#### Link
 * id: Guid // UUID and primary key of the link
 * uri: string // URI the link is pointing towards
 * description: string // displayed text for the link

#### Responsibility
 * name: string // display name of the account
 * account: string // (SAM) account name of the account
 * mail: string // mail address of the account
 * phone: string // phone number of the account
 * office: string // physical delivery office of the account
 * invalidAccount: boolean // whether or not the account is found in the LDAP

## Other object
### OperationResult
Informs together with the HTTP return code about the result of a message:
 * Success: bool // Whether the operation was successful or not
 * Message: string // If not successful, error information will be given here
No longer needed in version 2, since every successful operation returns the new version of the item.

### TransferTable
Used for importing configuration items.
 * columns: ColumnMap[] // List of column names
 * rows: string[][] // First dimension is rows, second is cells in row

#### ColumnMap
 * number: number // Index of the column in the table
 * name: string // Internal name of the column
 * caption: string // Explicit name of the column

### LineMessage
Used for returning results from import by line
 * index: number // Line number
 * message: string // Message for the line and subject
 * subject: string // subject
 * details: string // Optional: more information
 * severity: number // 0 = info, 1 = warning, 2 = error, 3 = fatal

## Search Objects
### Search
The search object contains search parameters. All values are optional, but at least one value must be set.
 * NameOrValue: string // Part of an item name or attribute value to be searched for
 * ItemType: Guid // UUID of the item type to search for
 * Attributes: SearchAttribute[] // Attributes to be searched for
 * ConnectionsToUpper: SearchConnection[] // Connection prototypes that an item must have to be found. Item type must be set for this to work.
 * ConnectionsToLower: SearchConnection[] // Connection prototypes that an item must have to be found. Item type must be set for this to work.
 * ResponsibleToken: string // User token that must be responsible in item to be found

#### SearchAttribute
A search attribute searches for attribute values
 * AttributeTypeId: Guid // UUID of the attribute type that is searched for. This value must be provided.
 * AttributeValue: string // part of the attribute value the item must contain. Leading ! means not, so if you look for an attribute that doesn't match, use this.

#### SearchConnection
The search connection uses prototypes of connection informations.
 * ConnectionType: Guid // UUID of the connection type that is searched for. This value must be provided
 * ConfigurationItemType: Guid // UUID of the configuration item type that is connected via the given connection type. This value is optional.
 * Count: string // Enumeration: '0' means no connection, '1' means exactly one connection, '1+' means at least one connection, '2+' means more than one connection. This value must be provided.

### NeighborSearch
The NeighborSearch object starts the search from a given item and follows the connections.
 * SourceItem: Guid // UUID of the source item from where the search is started
 * ItemType: Guid // UUID of the item type that is searched for
 * MaxLevels: number // Number of connections (hops) away from the source item that must not be exceeded
 * SearchDirection: number // -1 = upward, 0 = both, 1 = downward
 * ExtraSearch: Search // Extra search information in a Search object

## History Objects
### HistoryEntry
 Contains changes of an object.
 * DateTime: number // Date and time in Unix ticks when the change occured
 * Scope: string // Single character flag for the scope of the change, item (I), connection (C) or attribute (A)
 * Subject: string // Name of the subject of the change
 * Text: string // Textual information about the change
 * Responsible: string // User token for the user that made the change

### HistoricConfigurationItem
Contains detailled change information for a configuration item.
 * Id: Guid // UUID of the item
 * CurrentTypeName: String // Current name of the item type, if available
 * activeItemPresent: bool // Whether there is an active item or not
 * activeItem: ConfigurationItem // Present item, if available
 * ItemChanges: HistoricItem[] // All changes of the item itself
 * Attributes: HistoricAttribute[] // All changes to attributes of the item
 * Connections: HistoricConnection[] // All changes to connections between this item and others

#### HistoricItem
Contains detailled change information for an attribute.
 * TypeId: Guid // UUID of the item type
 * TypeName: string // Name of the item type at the time of the change (may differ from the actual type name)
 * OldName: string // Name of the item before the change
 * NewName: string // Name of the item after the change
 * ChangeDate: number// Date and time in Unix ticks of the change
 * ChangedByToken: string // User token of the person who changed the item

#### HistoricAttribute
 * Id: Guid // UUID of the attribute
 * TypeId: Guid // UUID of the attribute type
 * TypeName: string // Name of the attribute type at the time of change, may differ from the present type name
 * ItemId: Guid // UUID of the configuration item
 * OldValue: string // Value of the attribute before the change
 * NewValue: string // Value of the attribute after the change
 * ChangeDate: number// Date and time in unix ticks of the change
 * ChangedByToken: string // User token of the person who changed the item

#### HistoricConnection
Contains detailled change information for an connection.
 * Id: Guid // UUID of the connection
 * TypeId: Guid // UUID of the connection type
 * TypeName: string // Name (forward or reverse, depending on the position of the source item) of the connection type at the time of change, may differ from the present type name
 * RuleId: Guid // UUID of the connection rule
 * TargetItemId: Guid // UUID of the target configuration item
 * TargetItemName: string // Name of the target configuration item at the time of change, may differ from the present name
 * TargetItemTypeName: string // Name of the target item type at the time of change, may differ from the present name
 * TargetItemActive: bool // Whether or not the target item is still existing
 * Description: Description of the Connection before the change
 * Action: What action was taken to the connection
 * ChangeDate: number // Date and time in unix ticks of the change
 * ChangedByToken: string // User token of the person who changed the item
