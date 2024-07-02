# Welcome to the Simple_Database wiki!

## Collection of Classes and Functions

### Class: establish_db
Parameters:
`db_name: str`

To initialize a Database you have to give it a name or, if a database already exists, provide a name.

_Excample:_
> db = establish_db("expml") <br>

### Functions:

`close()`

Just use the "close" tag on the database clase to close this connection

_Excample:_
> db = establish_db("expml") <br>
> #some code <br>
> db.close() <br>

### Class: generate_db

### Class: operate_db