# Matrix.py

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
example 01:  
    from lib import Matrix  
    X = 8  
    Y = 15  
    mat = Matrix(X, Y)  
