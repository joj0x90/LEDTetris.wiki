# Description:
This class will create a Matrix to controll the LEDs using two-dimensional cartesian coordiantes (x, y).  
It will create two matrices, one with the adresses of the LEDs corresponding to their x and y coordinates, and one for the pixels of the matrix, so the user can see everything thats displayed on the LED matrix in the console.  
Furthermore it will implement some functions to manipulate these matrices, such as inverting them and printog them to console.  
You can also get the adress of a LED at given coordinates.  

***

## Constructor - Matrix(X, Y, mode):
The constructor will create an array of adresses.  
_Arguments:_ **X** -> number of columns of the matrix, **Y** -> number of rows of the matrix, **mode** -> describes how the datalines of the LED Strips are arranged.  
mode = 0:
datalines are arranged like a snake:  
        0 &nbsp; ->  1 &nbsp; ->  2 &nbsp; ->  3 &nbsp; ->  4  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; |  
	9 &nbsp; <-  8 &nbsp; <-  7 &nbsp; <-  6 &nbsp; <-  5  
|  
	10 ->  11 ->  12 ->  13 ->  14  

mode = 1:  
datalines are arranged beginning each row at the same x-index:  
        0 &nbsp; ->  1 &nbsp; ->  2 &nbsp; ->  3 &nbsp; ->  4  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; |  
	<--------------------------  
|  
        5 &nbsp; ->  6 &nbsp; ->  7 &nbsp; ->  8 &nbsp;->  9  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; |  
	<--------------------------  
	|  
        10 -> 11 -> 12 ->  13 -> 14  

mode is set to 0 by default  

#### example 00:  
&nbsp; `from lib import Matrix`  
&nbsp; `X=8`  
&nbsp; `Y=15`  
&nbsp; `mat = Matrix(X, Y)`  
creates a Matrix-Object _mat_ with a 8x15 mutidimensional adress-array and a snake-like Arrangement of the datalines.  

#### example 02:
&nbsp; `from lib import Matrix`  
&nbsp; `X=8`  
&nbsp; `Y=15`  
&nbsp; `mat = Matrix(X, Y, 1)`  
creates a Matrix-Object _mat_ with a 8x15 mutidimensional adress-array and a row-like Arrangement of the datalines.  

_raises Exception_ ValueError: when X or Y value is smaler than 0 or mode is not 0 or 1.  

***

## toString(matrix):
_Arguments:_ **matrix** -> two-dimensional array, that should be printed on the console.  
Calling this method from the Matrix-object will return the given Matrix as a String.  
Default is the pixel-Matrix.
If it returns the pixel Matrix it will only write the escaping strings for the colors each pixel has at his attribute, so that the returned String printed on the console will be colored.  
_returns_ A string, which is formatted, to display the matrix properly.  

***

## initArray():  
This method will initialize both the pixels- and the adresses-Arrays, it will be automatically called by the constructor.  

***

## invert_horizontally(y):
_Arguments:_ **y** -> y-value of the row that should be inverted.   
Calling this method from the Matrix-object with the argument 0 <= y < Ymax will invert the corresponding row of the adresses-Matrix, it can be used to change the rows of the Matrix, so that they will correspond to your real datalines.  
_raises Exception:_ ValueError: when y is smaller than 0 or bigger than maximum Y of the matrix. 

***

## invert_vertical():
To invert the whole Matrix vertical, call invert_vertical from the Matrix-object.

***

## getAdr(x, y):
_Arguments:_ **x** -> x-value, **y** -> y-value  
This Method returns the adress of the LED at the corresponding coordinates according to the adresses-Array.  
The Arguments have to meet the following specs:  
0 <= x < Xmax  
0 <= y < Ymax  
_raises Exception:_ ValueError: when x or y are smaller tha 0 or bigger than maximum value in their specific direction in the matrix.   
_returns_ adress of the corresponding LED.  

***

## getPixels():
_returns_ the pixel-matrix for the use in other classes.  

***

## setPixel(x, y, color):
_Arguments:_ **x** -> x-value, **y** -> y-value, **color** -> rgb value.  
This Method sets the pixel at (x, y) to the given color in the pixel-array.  
_raises Exception_ ValueError: when x or y are out of range (between 0 and Xmax or Ymax) or when one of the three color channels is out of range (between 0 and 256).  