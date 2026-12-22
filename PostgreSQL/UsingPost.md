# Creating database
- `CREATE DATABASE top_users;`

- connect to database
- `\c top_users`
- `top_users=#`
- create a table
-  
```
CREATE TABLE usernames (
   id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
   username VARCHAR ( 255 ) 
);
```
- In the above code there's a keyword "Generated always as identity", this simple means next id will be generated as +1, for exame id is 1, next id is 2 and next id is 3 and so on..

- verify it using `\d`

# Using PostgreSQL with express
- First you have to install postgreSQL using `npm install pg`.
- We can then initialize it in our application with the necessary connection information. 
- Create a `db` folder, and a new file `db/pool.js` with:
-  
```
const { Pool } = require("pg"); 

// Again, this should be read from an environment variable
module.exports = new Pool({
  connectionString: "postgresql://<role_name>:<role_password>@localhost:5432/top_users"
});
```
- In above code, we are connecting our database with express to use it.
-  
```
const pool = require("./pool");

async function getAllUsernames() {
  const { rows } = await pool.query("SELECT * FROM usernames");
  return rows;
}

async function insertUsername(username) {
  await pool.query("INSERT INTO usernames (username) VALUES ($1)", [username]);
}

module.exports = {
  getAllUsernames,
  insertUsername
};
```
- Now in above code, we are defining SQL queries and making a function to use these said queries
- Here. Pool is a connection pool class exported by the `pg (node-postgres)` package. Instead of opening and closing a brand-new TCP connection to PostgreSQL every single time your Express server handles a request, Pool maintains a reusable group of open connections and hands them out on demand.
- In above code, why did we use `$1` instead of `${username}`? there are 4 main reason:
  - 1) $1 is a placeholder of sorts
  - 2) pg/postgre knows that $1 can be substituted
  - 3) whatever we write into $1 is treated as a literal value
  - 4) since $1 is not a SQL query/command, attacker can't use SQL injection.

- Here's the finished stuff
-  
```
const {Router}=require('express');
const router=Router();
const control=require("../controller/controller.js")
//Router.js
router.get('/', control.getUsername)
router.get('/new',(req,res)=>{
    res.send(
        `
        <html>
        <form action="/new" method="POST">
            <label for="UN">Enter Username</label>
            <input name="username" type="text"/>
            <button type="submit"> Submit</button>
        </form>
        </html>
    `)
})
router.post('/new',control.createUser)

module.exports=router
```
-  
```
const db= require('../db/query.js')
//controller.js
async function getUsername(req,res){
    const userN= await db.getAllUsernames();
    console.log("Usernames: ",userN.map(user=>user.username).join(", "));

    res.send("Usernames: "+ userN.map(user=>user.username).join(", "));
}
async function createUser(req,res){
    const {username}= req.body;
    await db.insertUsername(username);
    res.redirect("/");
}
module.exports={
    getUsername,
    createUser
}
```
-  
```
const express = require("express");
const app = express();
const mainRouter=require("./routes/Router.js")

app.use(express.urlencoded({ extended: true }))//use this for ejs files, and for react use `express.json  `
app.use('/',mainRouter) 
/* app.js */
const PORT=3000;
app.listen(PORT,(error) => {
  // This is important!
  // Without this, any startup errors will silently fail
  // instead of giving you a helpful error message.
  if (error) {
    throw error;
  }
});
```