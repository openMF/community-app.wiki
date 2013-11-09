For example consider use cases around the application user.

Requirements are 
* Able to list down all the user and able to search.
* View complete profile of user
* Create new user.
* Modify or delete user.

Now need to come with data structure for user with built-in methods to fit above use cases.

For example user model for edit purpose looks like below
```
{
 "username":"patrix",
 "officeName":"Newyork",
 "officeId":36,
 "firstname":"Patrick New",
 "lastname":"Asare-Frimpong",
 "email":"patasafri@yahoo.com",
 "roles":[{"Rolename":"Admin","RoleId":1},
          {"Rolename":"SuperUser","RoleId":6},
          {"Rolename":"LoanOfficer","RoleId":3}
}
```
but while submitting the same data to server, need to strip unwanted data. 
For example
```
{
 "username":"patrix",
 "officeId":36,
 "firstname":"Patrick New",
 "lastname":"Asare-Frimpong",
 "email":"patasafri@yahoo.com",
 "roles":[1,6,3]
}

```
![For View](https://lh3.googleusercontent.com/-CBbdQZDreHw/Un4WsC5cfaI/AAAAAAAAGe0/pZNBnzJowwE/w759-h569-no/Slide1.JPG)

![For edit](https://lh3.googleusercontent.com/-oU0IhXuU9cI/Un4WsITQtgI/AAAAAAAAGe4/Ub14-_1mcyM/w759-h569-no/Slide2.JPG)

![For submit](https://lh3.googleusercontent.com/-edGfsJdCJMA/Un4WsNCEenI/AAAAAAAAGew/CXM3qQi9VmQ/w759-h569-no/Slide3.JPG)