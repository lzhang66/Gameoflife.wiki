Welcome to the Gameoflife wiki!
## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
Make the starting pattern and watch it evolve. 

#### Gameplay Mechanics
The game starts with a grid, a 2-d array, where every cell has property "dead". The player can tap on cells in the grid to change the state of cells tapped to alive. After start button is tapped, the computer take the information about states of all cells and update it every a fixed time interval according to the following rule: 
-If a cell has less than two live neighbors, it dies
-If it has more than three neighbors, it dies
-If a live cell has exactly two or three neighbors, it stays alive
-If a dead cell has exactly three neighbors, it comes to life
If the microscope button is tapped, the grid is updated only once. 
The player can pause the process and change the property of cells any time. 

#### Level Design
No level.
[Back to top ^](#)

---

### Technical

#### Scenes
* There is only one scene, which is the main game scene, composed of a background, a grid, the start, pause and microscope buttons. 

#### Controls/Input
The only control is tap. The player can tap on cells in the grid to change the state of the cell to "alive" and can also tap on the buttons to start or pause the evolution, or to update once. 

#### Classes/SKS
* Classes
  * class Creature:
The Creature class contains a boolean variable isAlive, initially set to false, to track the state of the cell, and an int variable neighborCount, initially set to 0, to record the number of its neighbors. A didset is applied to isAlive so that the object's hidden value is always opposite to the isAlive value. 
  * class Grid: 
The Grid class contains and initializes a 8X10 array of Creature objects with isAlive value being false. It override the touchBegin function so that once the player touch a cell in the grid, the isAlive value of the Creature object in the cell is changed to true.
* SKS
  * GameScene

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* [goals for the week]

#### Week 2
_finishing a playable build_
* [goals for the week, should be finishing a playable game]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core gameplay]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)