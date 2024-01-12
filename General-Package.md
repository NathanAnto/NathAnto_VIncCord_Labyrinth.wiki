This package is composed of 8 files
 - [Cell](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#cell)
 - [Direction](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#direction)
 - [Game](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#game)
 - [Maze](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#maze)
 - [MazeDrawer](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#mazedrawer)
 - [Mode](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#mode)
 - [Passage](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#passage)
 - [Resolution](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#resolution)

This package handles mostly everything for mazes. The different maze generation algorithms will use these classes to simplify their code.

## Cell

A cell is a position in a mazes grid

![image](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/assets/47625153/527df02d-1eb8-48b8-85ba-719b1eba2af1)
*[Geeks for geeks](https://www.geeksforgeeks.org/tutorial-on-path-problems-in-a-grid-maze-or-matrix)*

The cell is the most used class as it is needed for almost every operation in the game.

A cell posesses multiple attributes.
 - x, y:  position in maze (Constructor)
 - neighbours: a [Set]() of all cells surrounding this cell
 - g,h,f,parent: parameters for the A* pathfinding algorithm (more details in [Resolution](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#resolution)



```
class Cell(val x: Int, val y: Int) {
  var neighbours: Set[Cell] = Set()

  // A* parameters
  var g: Int = 0
  var h: Int = 0
  var f: Int = 0
  var parent: Cell = _
  ...
```

### findNeighbours function

This function is used to find all adjacent cells to this cell. It used a random sequence from 0 to 3 to add the neighbours in a set in a random order, this is for the maze algorithms to have some randomness in there generation. If the cell is null (Out of bounds), it is ignored.

```
  def findNeighbours(maze: Maze): Unit = {
    // Random neighbour order
    val directions: Array[Cell] = new Array(4)
    val indices = generateSequence(directions.length)

    directions(indices(0)) = maze.getCell(x, y - 1) // TOP CELL
    directions(indices(1)) = maze.getCell(x - 1, y) // LEFT CELL
    directions(indices(2)) = maze.getCell(x, y + 1) // BOTTOM CELL
    directions(indices(3)) = maze.getCell(x + 1, y) // RIGHT CELL
    for(d <- directions) {
      if(d != null) neighbours += d
    }
  }
```

### generateSequence function

This is the function that generates a random sequence from 0 to 3.

Examples: (1,3,0,2), (3,0,1,2), ...

```
  private def generateSequence(length: Int): Array[Int] = {
    val res: Array[Int] = Array.fill(length)(-1)
    var num = 0
    for((i,index) <- res.zipWithIndex) {
      do {
        num = Random.nextInt(length);
      } while (res.contains(num))
      res(index) = num;
    }
    res
  }
```

## Direction

Direction is an object that defines the 4 possible directions a cell can go to. These are used to avoid typos in string parameters. It is used in the [MazeDrawer](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#mazedrawer)


```
object Direction {
  val LEFT = "LEFT"
  val RIGHT = "RIGHT"
  val UP = "UP"
  val DOWN = "DOWN"
}
```

## Game

The game class is used to handle the maze game. When instantiated it sets up the game parameters. Since this class is instantiated in the different maze algorithm classes, we can pass their maze and mazeDrawer in the constructor, because we'll need them for the game.

```
class Game(maze: Maze, mazeDrawer: MazeDrawer) {
  val fg: FunGraphics = mazeDrawer.fg

  val startCell: Cell = maze.getCell(0,0)
  val endCell: Cell = maze.getCell(maze.dimensions-1, maze.dimensions-1)

  val res = new Resolution(maze, mazeDrawer)

  private var playerX: Int = startCell.x
  private var playerY: Int = startCell.y

  mazeDrawer.drawPlayer(maze.getCell(playerX, playerY))
  mazeDrawer.drawCell(endCell, Color.red)
  ...
```

We then use a FunGraphics KeyManager to handle keyboard events. For example, if the 'w' key is pressed, the maze checks if the desired movement is possible or not. We check this thanks to a Set of [Passages](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#passage) created while generating the maze. If the movement is possible we move the players position in that direction and redraw the player.

```
fg.setKeyManager(new KeyAdapter() { // Will be called when a key has been pressed
    override def keyPressed(e: KeyEvent): Unit = {
      if (e.getKeyCode == KeyEvent.VK_W) {
        if(maze.usablePassages.contains(Passage(Set(
          maze.getCell(playerX, playerY),
          maze.getCell(playerX, playerY-1)
        )))) {
          playerY -= 1
          mazeDrawer.drawPlayer(maze.getCell(playerX, playerY), Direction.UP)
        }
      }
      ...
```

We repeat this method for the 'a','s' and 'd' keys

Another key event is the maze resolution, this calls the [A* resolution function]()

```   ...
      if (e.getKeyCode == KeyEvent.VK_R) {
        res.aStar(startCell, endCell)
      }
      ...
```


## Maze

The maze classes handles all the cells and passages. The cells variable is a Set of all cells in the maze, the usablePassages variable is a Set of all [Passages](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#passage) of 2 cells that are connected directly (Not seperated by a wall).

```
class Maze(val dimensions: Int = 5) {

  protected var cells: Set[Cell] = Set()
  var usablePassages: Set[Passage] = Set()
  ...
```

Multiple utility functions were created to interact with the maze and its properties.

### create function

The mazes setup function.
```
  def create(): Unit = {
    createCells()
  }
```

### createCells function

Creates all the cells in the maze with the createCells function. Once all cells are created, then each cells neigbours are generated in the [findNeighbours function]()
```
  protected def createCells(): Unit = {
    // Get all cells
    for (y <- 0 until dimensions; x <- 0 until dimensions) {
      val c = new Cell(x, y)
      cells += c
    }
    for(c <- cells) c.findNeighbours(this)
  }
```




## MazeDrawer


## Mode


## Passage


## Resolution


