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
 - neighbours: a [Set](https://www.tutorialspoint.com/scala/scala_sets.htm) of all cells surrounding this cell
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

This function is used to find all adjacent cells to this cell. It uses a random sequence from 0 to 3 to add the neighbours in a set in a random order, this is for the maze algorithms to have some randomness in there generation. If the cell is null (Out of bounds), it is ignored.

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
  val res = new Resolution(maze, mazeDrawer)
  val startCell: Cell = maze.getCell(0,0)
  val endCell: Cell = maze.getCell(maze.dimensions-1, maze.dimensions-1)

  // launch song
  private val music: AudioPlayer = new AudioPlayer("general/buckshotost.wav")
  private val winSound: AudioPlayer = new AudioPlayer("general/win.wav")
  music.play()

  private var playSound = false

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
        if(maze.getUsablePassages.contains(maze.getUsablePassage(
          maze.getCell(playerX, playerY),
          maze.getCell(playerX, playerY-1)
        ))) {
          playerY -= 1
          mazeDrawer.drawPlayer(maze.getCell(playerX, playerY), Direction.UP)
        }
      }
      ...
```

We repeat this method for the 'a','s' and 'd' keys

Another key event is the maze resolution, this calls the [A* resolution function](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#astar-function)

```   ...
      if (e.getKeyCode == KeyEvent.VK_R) {
        res.aStar(startCell, endCell)
      }
      ...
```

Then, when the player reaches the end cell, a win image appears and plays a congratulating sound.
```
      if(playerX == endCell.x && playerY == endCell.y && !playSound){
        music.stop()

        println("YOU WIN!!")
        playSound = true

        val relativeBatchFilePath = "src/main/scala/general/volume.bat"
        val batchFilePath = new File(relativeBatchFilePath).getAbsolutePath

        val processBuilder = Process(Seq("cmd", "/c", batchFilePath))

        val process = processBuilder.run()
        val exitCode = process.exitValue()
        mazeDrawer.winImage()

        winSound.play()
      }
```

Find the [winImage function](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#winimage-function) in [MazeDrawer](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#mazedrawer)


## Maze

The maze classes handles all the cells and passages. The cells variable is a Set of all cells in the maze, the usablePassages variable is a Set of all [Passages](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#passage) of 2 cells that are connected directly (Not seperated by a wall).

```
class Maze(val dimensions: Int = 5) {

  protected var cells: Set[Cell] = Set()
  private var usablePassages: Set[Passage] = Set()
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

Creates all the cells in the maze with the createCells function. Once all cells are created, then each cells neigbours are generated in the [findNeighbours function](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#findneighbours-function)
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

### isInDimensions function

Checks if the coordinates are in the mazes dimensions. Used in the [getCell function](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#getcell-function)
```
  private def isInDimensions(x:Int, y:Int): Boolean =
    x < dimensions && x >= 0 &&
    y < dimensions && y >= 0
```

### getCell function

Gets a cell by its x and y coordinates
```
  def getCell(x: Int, y: Int): Cell = {
    if (isInDimensions(x, y)) {
      return cells.find(c => c.x == x && c.y == y).get
    }
    null
  }
```

### addUsablePassage function

Adds a usable Passage to a Set if it isn't created yet
```
  def addUsablePassage(startCell: Cell, endCell: Cell): Unit = {
    if(getUsablePassage(startCell, endCell) == null)
      usablePassages += new Passage(startCell, endCell)
  }
```

### getUsablePassage function

Returns a usable passage based on 2 cells
```
  def getUsablePassage(startCell: Cell, endCell: Cell): Passage = {
    usablePassages.foreach(p => {
      if(p.cells.contains(startCell) && p.cells.contains(endCell))
        return p
    })
    null
  }
```


## MazeDrawer

The MazeDrawer class handles the FunGraphics window for the maze and draws the maze during it's generation. Its constructor takes the window size, the windows name and the maze it will draw.

Then creates the window and defines some attributes
 - ratio: The ratio will be used draw a cell based on it's cell position in the maze
 - WALLSIZE: The size of the walls between cells

```
class MazeDrawer(size: Int, name: String, val maze: Maze) {

  val fg = new FunGraphics(size, size, name)
  private val RATIO = size/maze.dimensions
  private val WALLSIZE = math.max(1, math.min(ratio/2, ratio - 1))
  ...
```

### getRealValue function

Returns the position in the window based on the value 'v'
`private def getRealValue(v: Int): Int = v * RATIO + WALLSIZE/2`
 
### drawCell function

These methods just draw a given cell. By default the color is white

```
  def drawCell(cell: Cell, color: Color = Color.white): Unit = {
    val x = getRealValue(cell.x)
    val y = getRealValue(cell.y)
    fg.setColor(color)
    fg.drawFillRect(x, y, RATIO-WALLSIZE, RATIO-WALLSIZE)
  }
```

### drawCells function

This is an overloaded function ([Method overloading](https://www.geeksforgeeks.org/method-overloading-in-scala/)). This function is used to draw passages to create the paths in the maze.

The first version is the function used by mazes. It takes a passage as a parameter and based on the position of the destination cell, it calls the other overloaded method drawCells, but this time says what [Direction](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#direction) to draw.

```
  def drawCells(cells: Array[Cell], color: Color = Color.white): Unit = {
    val startCell = cells(0)
    val endCell = cells(1)

    if (startCell.x < endCell.x) {
      maze.addUsablePassage(startCell, endCell)
      drawCells(startCell, Direction.LEFT, color)
    } else if (startCell.x > endCell.x) {
      maze.addUsablePassage(startCell, endCell)
      drawCells(endCell, Direction.RIGHT, color)
    } else if (startCell.y < endCell.y) {
      maze.addUsablePassage(startCell, endCell)
      drawCells(startCell, Direction.UP, color)
    } else if (startCell.y > endCell.y) {
      maze.addUsablePassage(startCell, endCell)
      drawCells(endCell, Direction.DOWN, color)
    }
  }
```

With the direction, the function calculates the "rectangle" to draw the passage.
```
  private def drawCells(startCell: Cell, direction: String, color: Color): Unit = {
    fg.setColor(color)

    val x: Int = getRealValue(startCell.x)
    val y: Int = getRealValue(startCell.y)

    direction match {
      case Direction.LEFT =>  fg.drawFillRect(x, y, RATIO * 2 - WALLSIZE, RATIO - WALLSIZE)
      case Direction.RIGHT => fg.drawFillRect(x, y, RATIO * 2 - WALLSIZE, RATIO - WALLSIZE)
      case Direction.UP =>    fg.drawFillRect(x, y, RATIO - WALLSIZE, RATIO * 2 - WALLSIZE)
      case Direction.DOWN =>  fg.drawFillRect(x, y, RATIO - WALLSIZE, RATIO * 2 - WALLSIZE)
      case _ => println(s"NOT A VALID DIRECTION! '$direction'")
    }
  }
```

### winImage function

Draws an image to maze window to congratulate the player
```
  def winImage(): Unit = {
    // Image should be in /src/res/ directory for this example to work
    val bm = new GraphicsBitmap("/res/img/mandrill.jpg")
    val scale = 1
    var angle = 0
    var offset = 0.01
    fg.frontBuffer.synchronized {
      fg.clear(Color.white)
      val x = fg.getFrameWidth / 2
      val y = fg.getFrameHeight / 2 - 25
      // Coordinates X and Y are where to draw the center of the image
      fg.drawTransformedPicture(x, y, angle, scale, bm)
    }
  }
```

### drawPlayer function

Draws the over the players old position if a direction is passed, otherwise draws the players current position
```
  def drawPlayer(cell: Cell, direction: String = "None"): Unit = {
    direction match {
      case Direction.LEFT => drawCell(maze.getCell(cell.x+1,cell.y), Color.white)
      case Direction.RIGHT => drawCell(maze.getCell(cell.x-1,cell.y), Color.white)
      case Direction.UP => drawCell(maze.getCell(cell.x,cell.y+1), Color.white)
      case Direction.DOWN => drawCell(maze.getCell(cell.x,cell.y-1), Color.white)
      case _ => drawCell(cell, Color.blue)
    }
  }
```



## Mode

This object is very similar to [Direction](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#direction) as it's an onbject with strings to avoid typos. 

```
object Mode {
  val GENERATION = "GENERATION"
  val GAME = "GAME"
}
```

This object is used to say what in what mode the maze should be handled
### Generation
Demonstrates how the algorithm works by slowly showing every step of the generation.

### Game
Maze doesn't slowly generate and can be played by the player. If the player can't find the end, they can ask for the [Resolution](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#resolution) which will show the path from start to finish

## Passage

The Passage class is used to define a passage bwtween two neighbouring cells. It is useful for the [Kruskal](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/Algorithms#kruskal) Algorithm and also reused for the [Game](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#game) and the [Resolution](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/General-Package#resolution)

```
class Passage(startCell: Cell, endCell: Cell) {
  val cells: Array[Cell] = Array(startCell, endCell)
}
```


## Resolution

This class is what uses the [A* pathfinding algorithm](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/wiki/Algorithms#a) to find the shortest path from the starting cell to the ending cell. It has 2 main functions:

### aStar function

I'd rather not explain the algorithm myself, so you can watch the video linked ^

### reconstructPath function

This function starts from the endCell and ends at the startCell, then draws the shortest path with the pre-calculated cells.

To understand why the function is like this, you must first understand the algorithm.

```
  private def reconstructPath(startCell: Cell, endCell: Cell): Unit = {
    var cellsToEnd: IndexedSeq[Cell] = IndexedSeq()
    var nextParent: Cell = endCell

    while(true) {
      // add to start of list
      cellsToEnd = nextParent +: cellsToEnd

      nextParent = nextParent.parent

      if(nextParent == startCell) {
        for(c <- cellsToEnd) {
          Thread.sleep(50)
          mazeDrawer.drawCells(Array(c.parent, c), Color.magenta)
        }
        return
      }
    }
  }
```

