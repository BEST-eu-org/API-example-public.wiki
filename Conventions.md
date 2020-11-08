This is an overview of the conventions used in the whole project

# Project structure
#### The project follows the structure nicely described in [this link](https://www.coreycleary.me/project-structure-for-an-express-rest-api-when-there-is-no-standard-way/). The four main directories of the repository are:
  * routes
  * controllers
  * services
  * models

## Routes
This where all the routers go. The routers' **ONLY** job is to route the request to the correct controller. That means the routers **NEVER** contain any form of logic.

## Controllers
Controllers perform the parameter verification and calls the necessary service. Controllers do have some logic, but the __real__ logic should be in the services. The controllers merely decide which actions need to be called exactly and run some validation of the received input.  
**IMPORTANT:** The HTTP context should end at the controllers layer. That means that the `request` and `response` variables should not be passed further to the services. The needed data need to be extracted by controller and then passed to the required service.

## Services
Services are where 'real' work happens. All the algorithmic logic happens here. They are also the ones which call the specific functions/queries from models/database layer. For more detailed explanation of the difference between controllers and services, check [this link](https://www.coreycleary.me/what-is-the-difference-between-controllers-and-services-in-node-rest-apis/).

## Models
Models are the representation of our database in javascript form (it's called ORM, you can google it ;). Each table is described in a model file which allows us to run functions like `Team.findAll()` after importing Team object with `request(rootPath+'models/').general_Team_`

# Database
### We are using Sequelize library to access our database. A nice tutorial on how to use it can be found [here](https://www.youtube.com/watch?v=VDgXAw7VynQ&t=1122s) (the definition of all models and connection with the databse is taken care of automagically, so you should just focus on how to run queries for start).
* All model objects are located in `models` directory in root of the repository
* You should import all objects with `request(rootPath + 'models/').tableName`
* Pagination is very easy with sequelize using `offset` and `limit` options, so be sure to use it!

# HTTP methods
As an example, LBGs objects will be used in this section, however the same logic applies for  any object you might be working with
* Listing multiple objects: `GET /api/lbgs?queryParam1="foo"&queryParam="bar"`
  * Notice the `lbgs` is plural because this endpoint concerns multiple lbgs
  * queryParams are used to list only certain subset of objects, e.g. `/api/lbgs?country=BE` would list all lbgs from Belgium
  * returned object should be paginated
* Getting information about one object: `GET /api/lbgs/lbgId`
* Creating new object: `POST /api/lbgs/` with an object resource in the body of the request
  * Response to a successful creation of new object should contain the said object in the body
* Updating an existing object: `PUT /api/lbgs/lbgId` with an updated object in the body
  * Body should contain WHOLE object, not just updated fields
  * Don't use PATCH for updating
* Deleting an object: `DELETE /api/lbgs/lbgId`
  * Response to successful delete should have empty body

# Javascript
* Don't use `var`, use `let` and `const` instead
  * `const` should be used for variables which will not be reassigned (you can freely manipulate a const variable with different methods though)
  * `let` should be use for variables which will be reassigned at some point, it is usually used in loops
* Use `let` in for loops, e.g. use `for(let lbgs of lbgs)` instead of `for(lbg of lbgs)`

# Codebase structure

