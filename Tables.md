There are several tables use in thermopolis:


 name        | permission | purpose 
-------------|------------|---------
etc/audit    | C---       | Logging all activity 
etc/users    | -R--       | Hashed passwords 
etc/classes  | -R--       | 
users/{uid}  | CRU-       | All user data
feedback/{uid} | CRUD     | Users only have -R--






