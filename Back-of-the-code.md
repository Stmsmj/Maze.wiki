# myPanel

this class and ```myMaze``` class are the main classes of program.

this class creates a panel and the game and other objects such as buttons , speed bar , difficulty and language combo boxes , ... are lunched on this panel.

also it gets the cell sizes and positions and visualizes them.

if you need more details you can checkout the comments inside the code.

# myMaze

this class is the ***brain*** of our program!

all the algorithms and calculations are implemented in this class.

it has this important methods :

### 1. init
    
creates the prime grid contains n*n cells

### 2. mazeAlgorithm

this method breaks the walls between cells to create our maze using ```update``` method

### 3. mazeFinderBFS

uses [BFS](https://en.wikipedia.org/wiki/Breadth-first_search) algorithm to find the path
for more information click the link above or search BFS  

### 4. mazeFinderDFS

uses [DFS](https://en.wikipedia.org/wiki/Depth-first_search) algorithm to find the path
for more information click the link above or search DFS

### 5. play

this method is for paly mode that allows user to play and find the path.
it gets the ascii code of the key pressed and then moves based on that key.


>[!NOTE] 
> there is still many other methods that explained with details in code comments.
> if you need more details check them out.


