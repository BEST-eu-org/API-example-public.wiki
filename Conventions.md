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