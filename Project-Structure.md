The project follows the structure nicely described in [this link](https://www.coreycleary.me/project-structure-for-an-express-rest-api-when-there-is-no-standard-way/). The five main directories of the repository are:
  * routes
  * controllers
  * services
  * models
  * tests

### routes
This where all the routers go. The routers' **ONLY** job is to route the request to the correct controller. That means the routers **NEVER** contain any form of logic. All `api/` routes are sent to the router in `routes/index.js` file. There they are further routed to the needed service. Each service has its own directory with a router. Each router file needs to be called `index.js`. That way you can do `require('example')` instead of `require('example/filename.js')` because `index.js` is the default filename express looks for.

### controllers
Controllers perform the parameter verification and calls the necessary service. Controllers do have some logic, but the __real__ logic should be in the services. The controllers merely decide which actions need to be called exactly and run some validation of the received input.  
**IMPORTANT:** The HTTP context should end at the controllers layer. That means that the `request` and `response` variables should not be passed further to the services. The needed data need to be extracted by controller and then passed to the required service. Each controller file should be called index.js

### services
Services are where 'real' work happens. All the algorithmic logic happens here. They are also the ones which call the specific functions/queries from models/database layer. For more detailed explanation of the difference between controllers and services, check [this link](https://www.coreycleary.me/what-is-the-difference-between-controllers-and-services-in-node-rest-apis/). Each service file should be called service.js

### models
Models are the representation of our database in javascript form (it's called ORM, you can google it ;). Each table is described in a model file which allows us to run functions like `Team.findAll()` after importing Team object with `request(rootPath+'models/').general_Team_`.  
[Here](https://www.youtube.com/watch?v=VDgXAw7VynQ&t=1122s) is a nice tutorial explaining the most important concepts of Sequelize. 

### tests
This is the directories where all tests go. It should resemble the structure of the routes directory (e.g., there are also controllers, services, etc directories inside it). If needed multiple test files can be made for the same route.