# NJS (=NodeJS & Express) backend
The new NodeJS backend is under development yet, but it will have new features listed below:
* The REST API is now fully in JavaScript style, all properties are starting lower case
* All REST API calls that manipulate data use a web sockets extension that enables clients to listen to changes of others
* A new GraphQL API is being added.
* A new user model will take place. NTLM authentication is still an option, but there will be more authentication methods.
* Users are being logged while visiting, so you will also see readers and the time of the last visit.
* The search interface will be overhauled, so no need to use post methods for getting data any more
* The object model for meta data is the same, but for configuration items it has changed: Attributes, links and responsibilities are no longer separate tables, but part of the item itself. Therefore, the old single change methods for them are removed. You can use the update item method to change all of its contents at one step. The full item calls give the item together with all of its connections.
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
* New functions are added:
   * GET ConfigurationITems?page={number}: will retrieve alle configuration items, but with a paging mechanism. The query param page with a minimum of 1 will deliver the desired page of a maximum of 1000 items. The total number of items is also returned.
   * GET Connections?page={number}: will return all connections with a paging mechanism that works the same.
* The application will be cloud native, i. e. there will be a Kubernetes container built around.