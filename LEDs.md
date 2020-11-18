## Description:
This object will sync the pixels matrix from the Matrix-object to the actual LED-matrix.  
It will "parse" the pixels matrix and write each value into its according LED adress on the LED matrix.  

### Constructor(mat, pin, brightness, order):
_Arguments:_ **mat** -> the pixels matrix of the Matrix-object, **pin** -> _(optional)_ the GPIO-Pin on the Raspberry pi to which the datalines are connected (standard is _board.D18_, which stands for the GPIO18 not pin18), **brightness** -> _(optional)_ the brightness of the LEDs (a value between 0 and 1, where 1 is the brightest, this value cant be changed while running), **order** -> _(optional)_ order of the r, g and b channels of the LEDs (standard is neopixel.RGB).  
The constructor will instantiate the object variable which represents the LED strip and will light all LEDs with white color for 0.5s at the beginning.

***

### all_off():
This Method will turn all LEDs off.  

***

### wait(duration):
_Arguments_ **duration** -> time in seconds the script should wait (pauses entire thread, so program wont work in the meantime, but LEDs will stay lit).  
This method will force the thread to wait duration seconds (script can still be killed by typing Ctrl+C).  