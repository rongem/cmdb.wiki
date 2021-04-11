# Installation Guide
The installation of this multi tier application needs a little bit developer experience and a visual studio IDE.

## 1. Database setup
Create a MongoDB database in your network or with a cloud provider. The database name is up to you. 

## 2. Backend setup
Use NodeJS and deploy the build directory. You may also use the Dockerfile.

Just take the connections string and add it to the environemnt variable MONGODB_URI. Also set the variable AUTH_MODE to either `jwt` or `ntlm`.

If you set it to jwt, also set two other environment variables:
 * JWT_SERVER_KEY with a server secret
 * SALT with a value between 12 and 16. Higher salt values are more secure, but take longer for encrypting the password (12 = 500 ms, 15 = 2 s).

If you set the environment variable AUTH_MODE to ntlm, you need a windows Server to run the application on.

## 3. Frontend Setup
Use web server for the Angular project cmdb. It may be any web server that redirects 404 messages to `index.html`. CORS is not a problem, since it will be handled properly by the backend.

If you are unfamiliar with angular:
1. Install NodeJS on your development machine.
2. Start a shell in the directory ng-frontend.
3. Run `npm install`. Internet access is required for that step.
4. Run `ng build backend-access --prod`
5. Run `ng build --prod cmdb` for cmdb or `ng build --prod dcman` for DCMan; if you want to use the provided English translation, use `--configuration=production,en` instead of `--prod`
6. Take the files from the dist/cmdb or dist/dcman folder and put them to the directory of your choice in the web server. Both applications can be run side by side.
7. Redirect 404 errors to index.html
8. Edit the file `assets/config/config.production.json` and adjust the backend url to the backend on IIS.
9. Test the URL for your front end.
10. Create one or more users with the role Administrator so that the security mechanisms take place.

The GUI of cmdb is in German, but prepared for translating. An English translation for every phrase is enclosed in i18n attributes. Use Angular i18n features to create your own localized version. DCMan is completely written in English.

You may also use the Dockerfile. Just install docker and run `npm run docker:all` on ng-frontend and `npm run docker` on njs-backend. Or just `docker-compose up` on ng-frontend.
