This is an overview of the conventions used in the whole project

## Database
We are using Sequelize library to access our database. A nice tutorial on how to use it can be found [here](https://www.youtube.com/watch?v=VDgXAw7VynQ&t=1122s) (the definition of all models and connection with the databse is taken care of automagically, so you should just focus on how to run queries for start).

* Import the database in the begin of the service with `const db = request(rootPath + 'database/');`. After that you can import any model you need with `const tableName = db.tableName;`
* Models should only be imported in the services files
* Pagination is very easy with sequelize using `offset` and `limit` options, so be sure to use it!

## HTTP methods and endpoints
As an example, LBGs objects will be used in this section, however the same logic applies for  any object you might be working with
* Listing multiple objects: `GET /api/lbgs?queryParam1="foo"&queryParam="bar"`
  * Notice the `lbgs` is plural because this endpoint concerns multiple lbgs
  * queryParams are used to list only certain subset of objects, e.g. `/api/lbgs?country=BE` would list all lbgs from Belgium
  * Returned object should be paginated
  * Method in controller file handling this should be called `list`
* Getting information about one object: `GET /api/lbgs/lbgId`
  * Method in controller file handling this should be called `get`
* Creating new object: `POST /api/lbgs/` with an object resource in the body of the request
  * Response to a successful creation of new object should contain the said object in the body
  * Method in controller file handling this should be called `create`
* Updating an existing object: `PUT /api/lbgs/lbgId` with an updated object in the body
  * Body should contain WHOLE object, not just updated fields
  * Don't use PATCH for updating
  * Method in controller file handling this should be called `update`
* Deleting an object: `DELETE /api/lbgs/lbgId`
  * Response to successful delete should have empty body
  * Method in controller file handling this should be called `delete`

## Javascript
* Don't use `var`, use `let` and `const` instead
  * `const` should be used for variables which will not be reassigned (you can freely manipulate a const variable with different methods though)
  * `let` should be use for variables which will be reassigned at some point, it is usually used in loops
* Use `let` in for loops, e.g. use `for(let lbgs of lbgs)` instead of `for(lbg of lbgs)`
* Use express-validator for validating input. [Here](https://flaviocopes.com/express-validate-input/) is a nice overview of how it works and [here](https://github.com/validatorjs/validator.js#validators) is the documentation of its methods. There is also [official documentation](https://express-validator.github.io/docs/).

## Various
* A nice example of an API which can (usually) be used as reference is [google directory API](https://developers.google.com/admin-sdk/directory/v1/reference)
* **ALWAYS** merge master branch before any work session
