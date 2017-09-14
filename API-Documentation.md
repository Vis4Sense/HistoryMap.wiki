This documentation is written to understand:

1. How to use the API?
2. How to connect any third party application with the API?
3. Deployemnt of API
4. Setup of the Database 

## Allowed HTTPs requests:
+ PUT     : To create resource 
+ POST    : Update resource
+ GET     : Get a resource or list of resources
+ DELETE  : To delete resource

## Description Of Usual Server Responses:
* 200 OK - the request was successful (some API calls may return 201 instead).
* 201 Created - the request was successful and a resource was created.
* 204 No Content - the request was successful but there is no representation to return (i.e. the response is empty).
* 400 Bad Request - the request could not be understood or was missing required parameters.
* 401 Unauthorized - authentication failed or user doesn't have permissions for requested operation.
* 403 Forbidden - access denied.404 Not Found - resource was not found.
* 405 Method Not Allowed - requested method is not supported for resource.

## REST API

### Retrieve all users: 

GET serverUrl + "/users" + /secretKey/

Example: "http://localhost:3000/users/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";

### Retrieve/delete/update the information of an users by ID: 

GET/DELETE/POST serverUrl + /userid + /secretKey/

Example: http://localhost:3000/user/Q234J234LKHA98SD76F/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/;

### Retrieve/delete/update the information of an users by emailaddress: 

GET/DELETE/POST serverUrl + /userbyemail/ + id + / + secretKey

Example: http://localhost:3000/userbyemail/shahzaib198@gmail.com/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/;


## Code Samples:

1. How to retrieve all the users list:

		function getAllUsers() {
			var url  = "http://localhost:3000/users/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";
			var xhr  = new XMLHttpRequest()
			xhr.open('GET', url, true)
			xhr.onload = function () {
				var users = JSON.parse(xhr.responseText);
				console.log(users);
				if (xhr.readyState == 4 && xhr.status == "200") {
					console.table(users);
				} else {
					console.error(users);
				}
			}
			xhr.send(null);
		}

2. Get a specific user by its id:

		function getUserById(id) {

			// Get a user
			var url  = "http://localhost:3000/user/"+id+"/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";
			var xhr  = new XMLHttpRequest()
			xhr.open('GET', url, true)
			xhr.onload = function () {
				var users = JSON.parse(xhr.responseText);
				if (xhr.readyState == 4 && xhr.status == "200") {
					console.table(users);
				} else {
					console.error(users);
				}
			}
			xhr.send(null);

		}

3. Submitting the user data:

		function submitData() {

			// Post a user
			var url = "http://localhost:3000/users/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";

			var data = {};
			data.name  = "Shahzaib Khan";
			data.emailAddress  = "shahzaib198@gmail.com";
			data.addtionalinfo = "{object string here}";
			
			var json = JSON.stringify(data);

			var xhr = new XMLHttpRequest();
			xhr.open("POST", url, true);
			xhr.setRequestHeader('Content-type','application/json; charset=utf-8');
			xhr.onload = function () {
				var users = JSON.parse(xhr.responseText);
				if (xhr.readyState == 4 && xhr.status == "201") {
					console.table(users);
				} else {
					console.error(users);
				}
			}
			xhr.send(json);

		}
4. Deleting a specific user:

		function deleteUser(id) {
		// Delete a user
		var url  = "http://localhost:3000/user/"+id+"/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";
		var xhr = new XMLHttpRequest();
		xhr.open("DELETE", url, true);
		xhr.onload = function () {
			var users = JSON.parse(xhr.responseText);
			if (xhr.readyState == 4 && xhr.status == "200") {
				console.table(users);
			} else {
				console.error(users);
			}
		}
		xhr.send(null);
		}

5. Update a specific user record by its id:

		function updateRecord(id) {

		// Update a user
		var url  = "http://localhost:3000/user/"+id+"/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";
		var data = {};
		data.emailAddress  = "shahzaib198@gmail.com";
		var json = JSON.stringify(data);

		var xhr = new XMLHttpRequest();
		xhr.open("PUT", url, true);
		xhr.setRequestHeader('Content-type','application/json; charset=utf-8');
		xhr.onload = function () {
			var users = JSON.parse(xhr.responseText);
			if (xhr.readyState == 4 && xhr.status == "200") {
				console.table(users);
			} else {
				console.error(users);
			}
		}
		xhr.send(json);

		}
		
6. Get a specific user by its emailaddress:

		function getUserByEmailAddress(email) {

			// Get a user by email
			var url  = "http://localhost:3000/userbyemail/"+email+"/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";
			var xhr  = new XMLHttpRequest()
			xhr.open('GET', url, true)
			xhr.onload = function () {
				var users = JSON.parse(xhr.responseText);
				if (xhr.readyState == 4 && xhr.status == "200") {
					console.table(users);
				} else {
					console.error(users);
				}
			}
			xhr.send(null);

		}

7. Deleting a specific user by emailaddress:

		function deleteUserByEmailAddress(email) {
		// Delete a user
		var url  = "http://localhost:3000/userbyemail/"+email+"/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";
		var xhr = new XMLHttpRequest();
		xhr.open("DELETE", url, true);
		xhr.onload = function () {
			var users = JSON.parse(xhr.responseText);
			if (xhr.readyState == 4 && xhr.status == "200") {
				console.table(users);
			} else {
				console.error(users);
			}
		}
		xhr.send(null);
		}


8. Update a specific user record by its emailaddress:

		function updateRecordByEmailAddress(email) {

		// Update a user
		var url  = "http://localhost:3000/userbyemail/"+email+"/3yARG4zzLndmE39Mw00xigqDV3lOrjEJ/";
		var data = {};
		data.displayName  = "Kai Khan";
		var json = JSON.stringify(data);

		var xhr = new XMLHttpRequest();
		xhr.open("PUT", url, true);
		xhr.setRequestHeader('Content-type','application/json; charset=utf-8');
		xhr.onload = function () {
			var users = JSON.parse(xhr.responseText);
			if (xhr.readyState == 4 && xhr.status == "200") {
				console.table(users);
			} else {
				console.error(users);
			}
		}
		xhr.send(json);
		}


Note:
* All sample codes are written in javascript
* The var url will need to be replaced with the url where deployment has been made.


## How to do deployment of API at Heroku:

1. Register/Create at: https://heroku.com/
2. Once account confirmed and registered, login and you should be at the dashboard: https://dashboard.heroku.com/apps
3. Create a New App, give it a name, once name is given you should be inside the app e.g https://dashboard.heroku.com/apps/sensemapapi
4. Now you should see a tab with the label: "Deploy". Click that 
5. It has several deployment methods, you can connect your GIT ACCOUNT, DROPBOX etc.
6. In our case we will be using git account, click the git button and give permission
7. Now in the dropdown your name should appear and just need to type the repo name and press the search button 
8. Once the search result appears, select the folder and then click the deploy button 
9. There is option of "Automatic deploys" as well, in short it means if you update code at github then it will auto update at front end. Incase if the deployment gets deplayed you can use Manual option as well: "Manual deploy".

## How to create a database at mlab for API:

1. Register/Create an account at: https://mlab.com/
2. Once you confirm your account then you should login and you should be here: https://mlab.com/home?
3. Now click the "create new" button, choose sandbox as the plan type and click continue button 
4. Select your region, can choose any USEast/Europe 
5. Give your database a name, please note this down as it be use later
6. Continue and Submit order
7. Now go inside the database and add a database user, again note the password and username both
8. For example:
a. If our database name was: "dbtest23"
b. Username: shahzaib 
c. Password: password1234 
d. Then in Mongodb where we place the local host url we will replace it with the one provided: mongodb://<dbuser>:<dbpassword>@ds127034.mlab.com:27034/dbtest23 
e. mongodb://<dbuser>:<dbpassword>@ds127034.mlab.com:27034/dbtest23 becomes mongodb://shahzaib:password1234@ds127034.mlab.com:27034/dbtest23

## Useful Links/Resources:
1. https://scotch.io/tutorials/build-a-restful-api-using-node-and-express-4
2. http://www.bogotobogo.com/MEAN-Stack/Building-REST-API-with-Node-Mongodb.php
3. http://adrianmejia.com/blog/2014/10/01/creating-a-restful-api-tutorial-with-nodejs-and-mongodb/
4. https://devcenter.heroku.com/articles/mean-apps-restful-api
5. https://www.heroku.com/nodejs/
6. https://thinkster.io/tutorials/mean-stack/
7. https://www.codementor.io/olatundegaruba/nodejs-restful-apis-in-10-minutes-q0sgsfhbd