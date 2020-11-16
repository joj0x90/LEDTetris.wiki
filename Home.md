Welcome to the **LEDTetris** wiki!

This project is about controlling a LED Matrix (made out of adressable WS2812b LED-Strips) and implementing some basic Tetris fundamentals (the actual Tetris logic will be done by some other person), like displaying the standard tetris-Blocks, implementng a falling-animation of the block, the possibility to remove a whole row of pixels. The Game will be controlled by some game controllers (I don't know which ones at the moment).
The whole development is done on a Raspberry Pi 3 B2 and written in python.  
The LEDs will be controlled using Adafruits Neopixel library, the installation instruction of this library can be found [here](https://thepihut.com/blogs/raspberry-pi-tutorials/using-neopixels-with-the-raspberry-pi):

At first I want to implement the following classes:
* Matrix.py -> creates a Matrix of the LED-adresses and gives the programmer the possibility to manipulate the matrix, so it will fit the actual order of the data line of the LEDs.
* Blocks.py -> creates the standard Tetris-Blocks and returns them as an object. 
* controller.py -> interacts with the controller  
* Board.py -> creates the game board and manipulates the Matrix-object
* colors.py -> provides methods to ouut colored text to the terminal

The project structure is intended to be used the following way:
first create a game board by calling the Board-constructor, the board then creates a new matrix as fundament for the game board and manipulates the matrix according to the game logic, so the programmer of the game logic should only use the Board class.