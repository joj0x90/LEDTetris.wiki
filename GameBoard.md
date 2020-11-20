## Description:
The GameBoard-object will instantiate a gameboard, on which the game will be played, it uses the matrix-class and its methods to manipulate the two-dimensional array which is the fundament of our gameboard.  
This object also uses the colors-class for displaying colored text and text-background in the command line for playing Tetris on the console.  
It will also provide some basic functionality for manipulating the matrix and displaying the blocks, which will mostly depend on the other classes.  

***

## Constructor(x, y, mode):  
_Arguments:_ **x** -> number of columns, **y** -> number of rows, **mode** (optional) -> sets the way the datalines are connected to each other (see Matrix.py for reference).  
The constructor will just set some variables and call the leds-constructor.  

***

### getMatrix():
This method will just return Matrix-object we created in the constructor, so we can manipulate its contents later on in other classes.  
_returns_ the Matrix-object.  

*** 

### setPixel(x, y, color):  
_Arguments:_ **x** -> X-position of pixel which should be colored. **y** -> Y-Position of pixel which should be colored. **color** three-dimensional tupel, with r, g and b channel, which describes the color.  
This Method will set the pixel at (x, y) to the specified color.  
_raises Exception_ ValueError: when r, g or b channel is out of its range (between 0 and 255).  

***

## setBlock(x, y, block):
_Arguments:_ **x** -> x-coordinate of start-pixel of the block, **y** -> y-Position of start-pixel of the block, **block** -> desired block type.  
This method will display the desired block with the hardcoded color starting from the given start-position.  
_raises Exception_ ValueError: when block is a value, which does not exist (see Blocks for reference) or x or y-coordinates are out of its range (between 0 and the matrices max position).  

***

## updateLEDS():  
This Method will update the LEDS, the LEDs wont change unless this method is called.

***

## wait(duration):  
_Arguments:_ **duration** (optional) -> duration in seconds.  
This method will force the whole thread to wait for the given time, the thread will be paused until the time is up (but yu can always exit your program and though kill the thread by pressing Ctrl+C)

***

## setAllLeds(color):  
_Arguments:_ **colors** -> three-value tuple, represents the r, g and b-channels of the color.  
This metod will set all LEDs to the given color.  
_raises Exception:_ ValueError: when the r, g or b channels of color are out of range (between 0 and 255).  

***

## removeLine(y):
_Argumets:_ **y** -> y-Position of the line that should be removed.  
This method will set all pixels at the given y-Position to black.  