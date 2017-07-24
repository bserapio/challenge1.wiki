# TODO

## Server Side
- [x]  Add Sorting by default, to avoid xtrange behaviour.

- [x] Create ACL to allow or disallow access or modifications.Reading ACL, the ACL must follow the follow table

```
Level 0 : Guest 
Level 1 : User 
Level 2 : Finance 
Level 2 : Manager
Level 3 : Sales
Level 4 : Admin
Level 5 : SuperAdmin
```
- [x] Before update Check the resources to allow or not update some fields.

- [x] I copy twice the config folder , I put it outside server but the client can't access outside SRC, then at the end I copy the config folder to SRC to.

- [x] Each Route have a middleware to check if is authenticated or not, for sure there are a solution to fix by default all routes must be authenticate and exclude which ones can be access by guest users too

- [X] We need to put constraints a Database Level (for example  username must be unique) 

- [X] Add a Foreing key in client_meta will make the data more consistent.

- [ ] Inprove error messages on validators and sequelize errors.( at the moment I pass the error to Json to the client)

- [ ] Make errors 4xx more standard ( define best use of  403, 400,405,404,401)