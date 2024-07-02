# Welcome to the Simple_Database wiki!

## Collection of Classes and Functions
<details>
<summary><h3>Class: establish_db()</h3></summary>  

Parameters:  
`db_name: str`  

To initialize a Database you have to give it a name or, if a database already exists, provide a name.  
🛑 Nomally not used standalone, it inherits to the other classes! 🛑

_Excample:_  
> db = establish_db("expml")  

### Functions:  

* ### `close()`  

Just use the "close" tag on the database clase to close this connection  

_Excample:_  
> db = establish_db("expml")  
> #some code  
> db.close()  
</details>

<details>
<summary><h3>Class: generate_db()</h3></summary>  

Parameters:  
`db_name: str`

This class is used to build up a database. Fill it with tables or delete tables.
It inherits from "establish_db" so it also needs the database name to generate a database or open a connection.

_Excample:_
> db = generate_db("expml") <br>

### Functions:  

* ### `add_table(tbl_name: str, col: dict) -> bool`  
Parameters:  
`tbl_name: str`  
`col: dict`  

Return:  
`bool`   

_Excample:_



* ### `remove_table(tbl_name: str) -> bool`

_Excample:_



</details>

<details>
<summary><h3>Class: operate_db()</h3></summary>

</details>