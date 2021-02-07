# NJS (=NodeJS & Express) backend
The new NodeJS backend is now at beta stage. It will have new features listed below:
* The REST API is now fully in JavaScript style, all properties are starting lower case
* All REST API calls that manipulate data (except bulk import) use a web sockets extension that enables clients to listen to changes of others
* A new user model will take place. NTLM authentication is still an option, but JWT is now the preferred authentication methods.
* Users are being logged while visiting, so you will also see readers and their time of the last visit.
* The search interface used SEARCH method now, also a MOVE method is used for converting attribte types to itemtypes
* The object model for meta data is nearly the same, but for configuration items it has changed: Attributes, links and responsibilities are no longer separate tables, but part of the item itself. Therefore, the old single change methods for them are removed. You can use the update item method to change all of its contents at one step. The full item calls give the item together with all of its connections. I am thinking of return connections together with the item and removing the full item
* The following REST API calls are being removed:
   * POST ConfigurationItems/ByType
   * POST ConfigurationItems/ByTypeNames
   * POST ItemAttribute
   * GET/PUT/DELETE ItemAttribute/{id}
   * POST ItemLink
   * DELETE ItemLink/{id}
   * GET/PUT ConfigurationItem/{id}/Responsibilities
   * GET ItemAttribute/item/{item}/attributeType/{attributeType}
   * GET ItemAttribute/item/{item}/attributeTypeName/{attributeTypeName}
   * GET ConfigurationItem/{id}/Attributes
   * GET AttributeType/{id}/Attributes
   * GET ConfigurationItem/{id}/Links
   * GET ConfigurationItem/{id}/ResponsibleUsers
   * GET ConfigurationItem/{id}/History/Objects
   * PUT Connection/{id}
* New functions are added:
   * GET ConfigurationITems?page={number}: will retrieve alle configuration items, but with a paging mechanism. The query param page with a minimum of 1 will deliver the desired page of a maximum of 1000 items. The total number of items is also returned.
   * GET Connections?page={number}: will return all connections with a paging mechanism that works the same.
   * PUT Connection/{id}/Description changes just the connection description, since the other properties are immutable
* The application will be cloud native, i. e. there will be a Kubernetes container built around.
* All messages are stored in separate files. The native language is English, and a German translation for messages will be provided soon. You may add your own translation.
* Even the field names are stored in a separate file, so it should be possible to even change the incoming field names to your language. Do this at your own risk, though!

A full table of changes to the REST API can be found at [[REST_API.ods|https://github.com/rongem/cmdb/blob/production/REST_API.ods]]