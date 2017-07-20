# TODO

## Server Side

* Create ACL to allow or disallow access or modifications.Reading ACL, the ACL must follow the follow table

```
Level 0 : Guest 
Level 1 : User 
Level 2 : Finance 
Level 2 : Manager
Level 3 : Sales
Level 4 : Admin
Level 5 : SuperAdmin
```
* Before update Check the resources to allow or not update some fields.

* I copy twice the config folder , I put it outside server but the client can't access outside SRC, then at the end I copy the config folder to SRC to.

* Each Route have a middleware to check if is authenticated or not, for sure there are a solution to fix by default all routes must be authenticate and exclude which ones can be access by guest users too

* We need to put constraints a Database Level (for example  username must be unique) 

* Add a Foreing key in client_meta will make the data more consistent.

