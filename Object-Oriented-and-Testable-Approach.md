Consider use cases around the application user.

## Requirements:
* List all users
* Search users
* View complete profile of a user
* Create a new user
* Modify or delete a user

Now, we need to come up with a data structure for users with built-in methods to fit the above use cases.

## Editing User Model:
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
## Submitting User Model (Strips Unwanted Data):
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

## For View:
![For View](https://lh3.googleusercontent.com/-CBbdQZDreHw/Un4WsC5cfaI/AAAAAAAAGe0/pZNBnzJowwE/w759-h569-no/Slide1.JPG)

## For Edit:
![For Edit](https://lh3.googleusercontent.com/-oU0IhXuU9cI/Un4WsITQtgI/AAAAAAAAGe4/Ub14-_1mcyM/w759-h569-no/Slide2.JPG)

## For Submit:
![For Submit](https://lh3.googleusercontent.com/-edGfsJdCJMA/Un4WsNCEenI/AAAAAAAAGew/CXM3qQi9VmQ/w759-h569-no/Slide3.JPG)