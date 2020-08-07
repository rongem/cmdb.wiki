# NJS (=NodeJS & Express) backend
The new NodeJS backend is under development yet, but it will have new features listed below:
* The REST API is now fully in JavaScript style, all properties are starting lower case
* All REST API calls that manipulate data have a web sockets extension that makes it possible for other clients to listen to changes
* A new GraphQL API is being added.
* The object model for meta data is the same, but for configuration items it has changed: Attributes, links and responsibilities are no longer separate tables, but part of the item itself. Therefor, the old single change methods for them are still available, but deprecated. You can use the update item method to change all of its contents at one step.