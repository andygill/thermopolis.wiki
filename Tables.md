There are several tables use in thermopolis, via mongodb:

 name        | permission | purpose 
-------------|------------|---------
etc/audit    | C---       | Logging all activity 
etc/users    | -R--       | Who is in what class
etc/classes  | -R--       | Notes about each class
users/{uid}  | CRU-       | All user data
feedback/{uid} | CRUD     | Users only have -R--

# etc/users

 * Username
 * Real Name
 * Classes in

````
{ userid="andygill", first="Andy", last "Gill", classes=["EECS776","EECS991"] }
````






