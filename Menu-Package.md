# Menu package

This package is composed of 3 classes
 - Menu
 - MenuDrawer
 - Button

These classes handle the Main menu of the game, text and buttons events

## [Menu](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/blob/master/src/main/scala/menu/Menu.scala)

The menu class is what creates the main menu window. It is where we add information to the window thanks to the other classes. The click events are handled with the FunGraphics library.

## [MenuDrawer](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/blob/master/src/main/scala/menu/MenuDrawer.scala)

The MenuDrawer class is what actually draws/creates the text and buttons for the Menu

### drawTitle function

This function takes x and y coordinates and a string, then draws it with a bigger size
```
  def drawTitle(x: Int, y: Int, text: String): Unit = {
    fg.drawString(x, y, text,Color.BLACK, 20)
  }
```

### drawText function

This function takes x and y coordinates and a string, then draws it with the default FunGraphics size
```
  def drawText(x: Int, y: Int, text: String): Unit = {
    fg.setColor(Color.BLACK)
    fg.drawString(x, y, text)
  }
```

### drawButton function

This function takes a [Button](), and draws it with its position and text into a grey rectangle.
```
  def drawButton(btn: Button): Unit = {
    fg.setColor(Color.LIGHT_GRAY)
    fg.drawFillRect(btn.x, btn.y, 75, 20)
    fg.setColor(Color.BLACK)
    fg.drawString(btn.x+10, btn.y+15, btn.text)
  }
```

## [Button](https://github.com/NathanAnto/NathAnto_VIncCord_Labyrinth/blob/master/src/main/scala/menu/Button.scala)

The button class is used to start the different features of the app. It launches the different maze modes when clicked depending on the runner passed.
This is the most complex class of the package, but isn't to difficult once you understand it.

The width and height atributes are for the size of the button.

When creating a button you must give certain values as: `class Button(var x: Int, var y: Int, var text: String, runner: Runnable) ...`
The first 3 are straightforward, but the 'runner: Runnable' is what may be a little confusing. The Runnable is a class that will be executed by a thread. But all you need to know is that when the button is clicked the 'launch' function will be executed and will start a new Thread with the giver Runnable:

### launch funtion
```
  def launch(): Unit = {
    val th = new Thread(runner)
    th.setName(runner.toString)
    th.start()
  }
```

### clicked function
This function takes in x and y positions and checks if the click was on the button if yes, it returns true
`def clicked(posX: Int, posY: Int): Boolean = posX > x && posX < x + width && posY > y && posY < y + height`

Another special thing about this class is it's companion object. The companion is used as a factory to create and keep track of all buttons

### createButton function
This function creates a button and adds it to a list. The list is used in the menu when there is a click event.
```
 def createButton(x: Int, y: Int, text: String, runner: Runnable): Button = {
    val btn = new Button(x,y,text,runner)
    buttons = buttons :+ btn
    btn
  }
```





