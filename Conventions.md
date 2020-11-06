This is an overview of the conventions used in the whole project

# Database
* Import db query function with `const dbUtils = require(rootPath + 'utils/').db;` and use it with `dbUtils.runQuery(query_string).`
* In case you are using user provided parameters in a query (e.g., username, password, etc.), **ALWAYS** provide them using values array in runQuery function.  
    Example:
    ```javascript
    const name = req.body.name;
    const desc = req.body.desc;
    const handBookLink = req.body.handBookLink;
    const q = "INSERT INTO best_internal_eec_competition_Category_ (`name_`, `description_`, `handBookLink_`) VALUES (?, ?, ?)";
    const vals = [name, desc, handBookLink];
    dbUtils.runQuery(q,vals).then( result => { ... }
    ```
* don't specify database name in the query - use `SELECT * FROM general_Team_` instead of `SELECT * FROM api_project.general_Team_`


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

