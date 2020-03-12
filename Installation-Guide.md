# Installation Guide
The installation of this multi tier application needs a little bit developer experience and a visual studio IDE.

## 1. Database setup
Create a database on an MS SQL Server somewhere in your network. Version 2012 or higher is necessary. The database name is up to you, and since I use prefixes, it will also work along with other applications. The dbo schema must be used or you'll have to rewrite dozends of stored procedures.

Use the Visual Studio Schema comparison from the database project context menu to create the tables and stored procedures.

The application's user - which can be a computer account - doesn't need data writer rights, it only must be able to execute all stored procedures.

## 2. Backend setup
Use an IIS and deploy the compiled CMDB project to a directory of your choice. Create an application that is able to run ASP.NET version 4.8 and enable Windows Authentication on the directory. The application pool user needs a login in the database. Change the web.config file to adjust the connection string.

## 3. Frontend Setup
Use web server for the Angular project ng-cmdb. It may be the IIS used for 2. or another server. CORS is not a problem.

If you are unfamiliar with angular:
1. Install NodeJS on your development machine.
2. Start a shell in the directory ng-cmdb.
3. Run 'npm install'. Internet access is required for that step.
4. Run 'ng build --prod'; if you want to use the provided English translation, use --configuration=production,en instead of --prod
5. Take the files from the dist folder and put them to the directory of your choice in the web server
6. Redirect 404 errors to index.html
7. Edit the file 'assets/config/config.production.json' and adjust the backend url to the IIS.
8. Test the URL for your front end.
9. Create one ore more users with the role Administrator so that the security mechanisms take place.

The GUI is in German, but prepared for translating. An English translation for every phrase is enclosed in i18n attributes. Use Angular i18n features to create your localized version.