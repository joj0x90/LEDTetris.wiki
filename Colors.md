# Description:

This class provides some basic methods for coloring text and Background of your text.

## rgbBackground(color, text):
_Arguments:_ **colors** -> three-value tuple, with rgb values (r, g, b), **text** -> (optional) text whose Background should be colored.  
This method will set the provided texts Backgoundcolor to the provided color.  
If there was no text provided, it just returns two colored spaces, which can be useful to simulate one pixel of the matrix on the console.  
_throws Exception_ ValueError: when r, g or b channel of color are out of range (between 0 and 255).  
_returns_ an escaped string, which when printed on the console will appear with the Backgroundcolor provided by color.  

### example 00:  
`from lib import colors`  
`color = colors.colors()`  
`msg = color.rgbBackground((255, 0, 255))`  
`print(msg)`  
this will output two purple spaces.  

***

## rgbText(color, text):
_Arguments:_ **colors** -> three-value tuple, with rgb values (r, g, b), **text** -> text whose text should be colored.  
This method will set the provided texts color to the provided color.  
_throws Exception_ ValueError: when r, g or b channel of color are out of range (between 0 and 255) and when no text was provided.  
_returns_ an escaped string, which when printed on the console will appear with the Textcolor provided by color.  

### example 00:  
`from lib import colors`  
`color = colors.colors()`  
`msg = color.rgbText((0, 255, 0), "This is some green text")`  
`print(msg)`  
this will output "This is some green text" with green letters.  