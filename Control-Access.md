In home cgi, we go through various checks

 * Is authentication turned on? For testing, we use "Basic", for deployment we use "Kerberos".
   * No: abort with message

 * Do we know the username?
   * No: abort with message

 * Is the user on the whitelist?
   * No: abort with message

 * Next, we look at the students' class membership.
   * If a student is not a member of any classes, abort

 * Next, we look at the path, defaulting with a path of /. There are three types

path | purpose
-----|--------
/           | The home
/EECSXXX    | the class page
/EECSXXX/HWX | the assignment page

 * Call (home/class/assignment)Page


   


