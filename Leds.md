## Description:
This object will sync the pixels matrix from the Matrix-object to the actual LED-matrix.  
It will "parse" the pixels matrix and write each value into its according LED adress on the LED matrix.  

### Constructor(mat, pin, brightness, order):
_Arguments:_ **mat** -> the pixels matrix of the Matrix-object, **pin** -> _(optional)_ the GPIO-Pin on the Raspberry pi to which the datalines are connected (standard is _board.D18_, which stands for the GPIO18 not pin18), **brightness** -> _(optional)_ the brightness of the LEDs (a value between 0 and 1, where 1 is the brightest, this value cant be changed while running), **order** -> _(optional)_ order of the r, g and b channels of the LEDs (standard is neopixel.RGB).  
The constructor will instantiate the object variable which represents the LED strip and will light all LEDs with white color for 0.5s at the beginning.

***

### setAll(color):  
_Arguments:_ **color** -> three-value tuple, represents r, g and b-channel of the color.
This method will set all pixel of the Matrix to the given color.  
_raises Exception:_ ValueError: when r, g or b-channel is out of its range (between 0 and 255)  

***

### setPixel(x, y, color):  
_Arguments:_ **x** -> x-position of pixel, **y** -> y-Position of pixel, **color** -> three-value-tuple, represents r, g and b-channel of the color.  
This method will set the pixel at (x, y) to the given color.  
_raises Exception:_ ValueError: when r, g or b-channel is out of its range (between 0 and 255).#   

***

### all_off():
This Method will turn all LEDs off.  

***

### update():  
This method will "parse" the pixels-Array and display each LED in the corresponding color from the pixels-Array.  

***

### show():
This method will update the LEDs, if not called the LEDS will not change.  