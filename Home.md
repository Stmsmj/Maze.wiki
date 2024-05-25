Welcome to the Maze wiki!
# Architecture
our program has 12 classes that each class is responsible for some task and also related to other classes.

you can see more details in this diagram :

![Game Code Architecture](https://github.com/Stmsmj/Maze/blob/master/architecture.png)

let's look deeper into classes

## Main
this the entry point of our program , when this class runs

it creates an instance of ```primeFrame``` class and this frame appears.

## PrimeFrame

I call this class the highway of the program

the main part of this class are three buttons

1. Create Profile
2. Select Profile
3. Start 

these are three classes that by clicking on each of them an instance of each class will create.  

let's explore them

### Create Profile

this class simply takes an input as username and checks some conditions for valid input.

for example it checks if there is other username with the same name as new username?!

then it passes the username to the ```Username.txt``` file and save usernames there.

### Select Profile 

it is the simple one!

this class first reads the ```Username.txt``` file and then lists usernames into a combo box

then user can select his/her profile

### myFrame

by clicking Start button an instance of the myFrame class will be created and then we go to the second world of the program!

the main responsibility of this class is creating an instance of ```myPanel``` class , which is the main class of the game

also this class has some ActionListener for keys like ```keyPressed``` ,```keyRealesed``` , ...

and also has a getter named ```getAsciiCode``` that we will use it in ```myMaze``` class later!

let's dive into the backend of code in the next page. 
