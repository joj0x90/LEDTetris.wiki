# Matrix.py

## Descrption:
This class will create a Matrix to controll the LEDs using two-dimensional cartesian coordiantes (x, y).  
It will create two matrices, one with the adresses of the LEDs corresponding to their x and y coordinates, and one for the pixels of the matrix, so the user can see everything thats displayed on the LED matrix in the console.  
Furthermore it will implement some functions to manipulate these matrices, such as inverting them and printog them to console.  
You can also get the adress of a LED at given coordinates.  

***

## Constructor:
The constructor will create an array of adresses, it takes 3 arguments:  
X -> number of columns of the Matrix  
Y -> number of rows of the Matrix  
mode -> describes how the dataline of the LEDs is arranged:  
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

***

## printMatrix(matrix):
Calling this method from the Matrix-object will print the adress-Matrix on the console.  
Default is the pixel-Matrix.
If it prints the pixel Matrix it will only print the colors each pixel has at his attribute

***

## invert_horizontally(y):
Calling this method from the Matrix-object with the argument 0 <= y < Ymax will invert the corresponding row of the adresses-Matrix, it can be used to change the rows of the Matrix, so that they will correspond to your real datalines.

***

## invert_vertical():
To invert the whole Matrix vertical, call invert_vertical from the Matrix-object.

***

## getAdr(x, y):
This Method returns the adress of the LED at the corresponding coordinates according to the adresses-Array.  
The Arguments have to meet the following specs:  
0 <= x < Xmax  
0 <= y < Ymax