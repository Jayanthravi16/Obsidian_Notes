
```
const max = prompt("Enter the max no");

const random=Math.floor(Math.random()*max)+1;

  

let guess = prompt("Guess the number");

  

while(true){

if(guess=="quit"){

console.log("Exitted")

break;

}

if(guess==random){

console.log("Yayyy, You got it!!!", random);

break;

}

else if(guess < random){

guess=prompt("your was small. please try again")

}

else{

guess=prompt("your was large. please try again")

}

}
```