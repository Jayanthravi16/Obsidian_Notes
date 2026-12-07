
A todo list using javascript only with list, delete, add and quit operations.

```
let todo=[];

let req = prompt("Please enter your Request");

  

while(true){

if(req=="quit"){

console.log("Quitted");

break;

}

else if(req=="list"){

console.log("-------------------");

for(task of todo){

console.log(task);

}

console.log("-------------------");

}

else if(req=="add"){

let task=prompt("Enter the task you want to add");

todo.push(task);

console.log("Task Added");

}

else if(req=="delete"){

let idx=prompt("Enter the task index you want to delete");

todo.splice(idx, 1);

console.log("Task Deleted");

}

else{

req=prompt("Wrong Request, Enter the valid one");

}

req = prompt("Please enter your Request");

}
```