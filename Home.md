### # MAP
### # The Array.map() method creates a new array from the results of calling a function for every element.
### # The .map() method allows you to run a function on each item in the array, returning a new array as the result.
### # In React, map() can be used to generate lists.
### # MAP() creates a new array from calling a function for every array element.
### # MAP() does not execute the function for empty elements.
### # MAP() does not change the original array.

### # //using with arrow function
### # let users = [
### #   {firstName : "Susan", lastName: "Steward"},
### #   {firstName : "Daniel", lastName: "Longbottom"},
### #   {firstName : "Jacob", lastName: "Black"}
### # ];
### # let userFullnames = users.map((element) => element.firstName +" "+ element.lastName)
### # console.log(userFullnames);

### # //using with normal function
### # let users = [
### #   {firstName : "Susan", lastName: "Steward"},
### #   {firstName : "Daniel", lastName: "Longbottom"},
### #   {firstName : "Jacob", lastName: "Black"}
### # ];
### # let userFullnames = users.map(function(element){
### #     return `${element.firstName} ${element.lastName}`;
### # })
### # console.log(userFullnames);

### # #filter



