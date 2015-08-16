There are several tables use in thermopolis:


 name        | permission | purpose 
-------------|------------|---------
etc/audit    | C---       | Logging all activity 
etc/users    | -R--       | Hashed passwords 
etc/classes  | -R--       | Notes about each class
users/{uid}  | CRU-       | All user data
feedback/{uid} | CRUD     | Users only have -R--

This would imply we need:

 * Logging table (create only)
 * ReadOnly table (read only)
 * No delete table (create/read/update)
 * Full table (all)




