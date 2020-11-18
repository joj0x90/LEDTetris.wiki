## Description:  
This Object contains some methods to wrap the differnet kind of Tetris blocks onto a two-dimensional array, given a start coordinate.
The colors for each block are hardcoded.
Here will also be pictures added later, to show which block is which and where its specific start-pixel is, it will also show its standard rotation.

***

### i_block(x, y):
_Arguments:_ **x** -> X-Position of start-pixel, **y** -> Y-Position of start-pixel.  
This rethod will calculate the form for the desired block and return it together with its color.  
_returns_ a tuple consisting of an array of positions, which describe the blocks pixels in relation to given (x, y)-position and a predefined color.  

***

### o_block(x, y):
_Arguments:_ **x** -> X-Position of start-pixel, **y** -> Y-Position of start-pixel.  
This rethod will calculate the form for the desired block and return it together with its color.  
_returns_ a tuple consisting of an array of positions, which describe the blocks pixels in relation to given (x, y)-position and a predefined color.  

***

### l_block(x, y):
_Arguments:_ **x** -> X-Position of start-pixel, **y** -> Y-Position of start-pixel.  
This rethod will calculate the form for the desired block and return it together with its color.  
_returns_ a tuple consisting of an array of positions, which describe the blocks pixels in relation to given (x, y)-position and a predefined color.  

***

### z_blocks(x, y):
_Arguments:_ **x** -> X-Position of start-pixel, **y** -> Y-Position of start-pixel.  
This rethod will calculate the form for the desired block and return it together with its color.  
_returns_ a tuple consisting of an array of positions, which describe the blocks pixels in relation to given (x, y)-position and a predefined color.  

***

### t_block(x, y):
_Arguments:_ **x** -> X-Position of start-pixel, **y** -> Y-Position of start-pixel.  
This rethod will calculate the form for the desired block and return it together with its color.  
_returns_ a tuple consisting of an array of positions, which describe the blocks pixels in relation to given (x, y)-position and a predefined color. 

***

### turn():
There will also be a turn-method for turning the blocks.   